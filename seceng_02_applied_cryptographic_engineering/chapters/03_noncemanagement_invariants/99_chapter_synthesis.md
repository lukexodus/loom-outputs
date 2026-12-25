## Chapter 3 Synthesis: Nonce-Management Invariants

The chapter comes down to one rule: **under one key, two different encryption inputs must never share a nonce.** Operationally, give every seal call its own nonce, for the whole life of the key.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    INV["Invariant: one key, one nonce, one encryption"]

    subgraph CAUSES["Ways to break it"]
        A["Constant or ID-derived nonce"]
        B["Counter rewinds: restart, restore, clone"]
        C["Writers share an ID or counter"]
        D["Random nonces exceed the birthday budget"]
        E["Truncated or zero-padded randomness"]
    end

    subgraph EFFECTS["What a GCM repeat does"]
        F["Same keystream: XOR of plaintexts leaks"]
        G["Same tag mask: candidates for H"]
        H["Forgery becomes possible"]
    end

    subgraph DEFENSES["Ways to keep it"]
        I["Durably reserve counters before use"]
        J["Unique writer field per writer"]
        K["Seal budget and key rotation"]
        L["Longer nonce or SIV reduces risk"]
    end

    A --> INV
    B --> INV
    C --> INV
    D --> INV
    E --> INV
    INV -->|violated| F
    INV -->|violated| G
    G --> H
    I --> B
    J --> C
    K --> D
    L --> INV
    INV -->|upheld, with correct tag handling| M["AEAD promise: IND-CCA"]
    F --> N["Fix the code AND replace the key"]
    H --> N
```

### Side-by-Side Discrimination Table

**Nonce strategies**

| Design | Use when | Uniqueness depends on | How it fails | If a nonce repeats |
| --- | --- | --- | --- | --- |
| Counter (GCM) | One writer with reliable durable state | Never rewinding | Restart, rollback, clone | Plaintext XOR leaks; forgery possible |
| Writer ID + counter | Several writers that can each get a unique ID | The allocator and each counter | Reissued ID, wrap, lost state | Same as above |
| Random 96-bit (GCM) | Coordination is hard and volume is bounded | A good random source and a seal budget | Too many seals, short or broken randomness | Same as above |
| XChaCha20-Poly1305 | Random nonces at high volume | A good random source across 192 bits | Derived, fixed or replayed random values | Plaintext XOR leaks; forgery possible |
| AES-GCM-SIV | Nonce state or randomness might fail | Still aim for unique nonces | Treating it as permission to fix the nonce | Reveals whether key, nonce, AAD and plaintext all match |

**Ideas that are easy to confuse**

| A | B | The difference |
| --- | --- | --- |
| Unique | Secret | A nonce must be unique under the key; it can be public |
| Unique per record | Unique per seal | Updating one record is a new seal and needs a new nonce |
| IND-CPA | IND-CCA | CCA also gives the attacker a decryption oracle |
| Forgery | Replay | A forgery is new; a replay is an old valid message sent again |
| Long nonce | Misuse resistance | One makes collisions rarer; the other limits the damage of a collision |
| Fixing the bug | Recovering from it | New code stops new repeats; exposed data and keys remain exposed |

### Interleaved Practice Set

> [!question] Problem 1: The quiet autoscaler  
> A service runs 20 replicas sharing one AES-256-GCM key. Each replica performs 250 seals per second, including updates and retries, with a fresh random 12-byte nonce. The key rotates every 30 days. The team's accepted collision ceiling is $2^{-32}$.
>
> A reviewer says: "Each replica stays under $2^{32}$ seals a month, and it's AES-256, so this is fine." Is it?

> [!check]- Answer & Why  
> **No.** The budget belongs to the key, so add all replicas together.
>
> - Total rate: $20 \times 250 = 5{,}000$ seals per second.
> - Seals in 30 days: $5{,}000 \times 2{,}592{,}000 \approx 1.3 \times 10^{10}$.
> - Time to use $2^{32}$ seals: $2^{32} / 5{,}000 \approx 859{,}000$ seconds, about **9.9 days**.
> - Risk at 30 days: $q^2/2^{97} \approx 1.1 \times 10^{-9}$, about 4.5 times the ceiling of $2^{-32} \approx 2.3 \times 10^{-10}$.
>
> Rotate well inside 9.9 days, for example every 7 days (about $3.0 \times 10^9$ seals). Base this on **peak** replica count, or enforce a seal count, because autoscaling changes the rate. AES-256 does not help since the nonce is still 96 bits.

> [!question] Problem 2: Audit this sealer  
> Every replica in every region loads the same `key`. `writer_id` is the replica's index within its region (0, 1, 2, ...). Find every route to a repeated nonce.
>
> 
>
```python
class Sealer:
    def __init__(self, key, writer_id):
        self.aead = AESGCM(key)
        self.writer = writer_id.to_bytes(4, "big")
        try:
            self.counter = int(open("/tmp/counter").read())
        except FileNotFoundError:
            self.counter = 0

    def seal(self, plaintext, record_id):   # called from many threads
        nonce = self.writer + self.counter.to_bytes(8, "big")
        ct = self.aead.encrypt(nonce, plaintext, record_id)
        self.counter += 1
        open("/tmp/counter", "w").write(str(self.counter))
        return nonce + ct
```

> [!check]- Answer & Why
>
> 1. **Shared writer IDs across regions.** Replica 0 in two regions produces the same nonce sequence under one key.
> 2. **Missing file means zero.** A redeploy or new container can wipe `/tmp`, and the counter restarts.
> 3. **Save after use.** A crash between `encrypt` and the write reissues a number. The write is also not forced to durable storage.
> 4. **Thread race.** Two threads can read the same `self.counter` before either increments it.
>
> `record_id` as AAD repairs none of these, because AAD does not change the keystream.
>
> **Repair:** get globally unique writer IDs from a durable allocator. Under a lock, durably reserve a range *before* using any number in it. Stop with an error if the state is missing or uncertain. Deploy with a **new key**, since the old one may already have repeated a nonce.

> [!question] Problem 3: "We switched to XChaCha, so we're done"
>
> 
>
```python
def save_profile(user_id, profile):
    nonce = sha256(user_id)[:24]
    return nonce, xchacha_seal(key, nonce, profile, aad=user_id)

def load_profile(user_id, ciphertext, tag):
    dec = xchacha_decryptor(key, sha256(user_id)[:24], tag, aad=user_id)
    for chunk in split(ciphertext):
        apply_settings(dec.update(chunk))
    try:
        dec.finalize()
    except TagError:
        log("bad tag")
    return "ok"
```
>
> (The API is pseudocode.) Which parts of the AEAD promise are broken?

> [!check]- Answer & Why
>
> - **Nonce uniqueness:** the nonce depends only on the user ID. Every profile update reuses it, so plaintext XOR leaks and forgery becomes possible. A 24-byte field does not add variation.
> - **Early plaintext use:** `apply_settings` acts on bytes before the tag is checked. An attacker can alter ciphertext and affect the application.
> - **Failure path:** `except TagError` logs and then falls through to `"ok"`. A rejected message is treated as accepted.
>
> **Repair:** use a fresh random 24-byte nonce per seal and store it with the ciphertext. Verify the whole message before using any of it, and fail on a bad tag. Replace the key.
>
> Changing the algorithm fixed none of the three, because each is a mistake in how it was used.

> [!question] Problem 4: Incident triage  
> Two AES-256-GCM blobs have the same key and nonce. Each is laid out as `nonce (12) || ciphertext || tag (16)`. Blob A is 68 bytes and Blob B is 92 bytes. They have different AAD. You know the first 24 bytes of A's plaintext.
>
> 1. How much of B's plaintext can you recover directly?
> 2. A teammate proposes: "Delete Blob B and patch the nonce code." What is missing?

> [!check]- Answer & Why
>
> 1. The ciphertexts are $68 - 28 = 40$ and $92 - 28 = 64$ bytes. XOR them, then XOR with the known plaintext. You get the **first 24 bytes** of B, limited by the shortest of the three lengths. Different AAD does not stop this.
> 2. Three things are missing:
>    - **Replace the key** and stop accepting the old one. The two tags may expose candidates for $H$, enabling forgeries.
>    - **Treat the data as exposed.** An attacker may already hold a copy of B.
>    - **Find other repeats** caused by the same bug, and review what was accepted under the old key.
>
> Re-encrypting legitimate data under the new key protects the new copies only.

### Novel Transfer Challenge

> [!question] The irrigation fleet  
> Battery-powered field controllers report soil moisture to a server, and the server sends valve commands back. One AES-GCM key is flashed into every controller and held by the server.
>
> - **Uplink nonce:** `device_serial (4) || boot_count (4) || msg_count (4)`
> - `boot_count` starts at 0 in flash. At each boot it is incremented and saved before anything is sent. `msg_count` lives in RAM and starts at 0.
> - **Downlink nonce:** `target_serial (4) || server_restart_count (4) || cmd_count (4)`, with the server's counters kept the same way.
> - A broken controller's replacement is given the **same serial**, so dashboards stay continuous.
> - A "factory reset" button erases flash, then restores the key and serial.
> - Controllers execute any command whose tag verifies.
>
> What is sound, what breaks, and how would you redesign it?

> [!check]- Answer & Why  
> **Sound:** saving `boot_count` before sending, and restarting `msg_count` under a new boot number, is correct for one device with intact flash. Require that the flash write is confirmed, and refuse to send if it fails.
>
> **Nonce repeats**
>
> - **The two directions collide.** The server is also a writer. Its 7th restart, command 3, for device 42 gives the same nonce as device 42's 7th boot, message 3. Both use one key.
> - **Factory reset** rewinds `boot_count` while keeping the key and serial.
> - **Replacement units** reissue a writer ID and start again at boot 1.
> - **Counters at their limit** must stop with an error and never wrap.
>
> **A separate gap: replay.** A captured "open valve" command still has a valid tag tomorrow. AEAD does not promise freshness.
>
> **Redesign**
>
> - Use separate keys for uplink and downlink, ideally per device. A single fleet key also means that extracting it from one controller compromises all of them.
> - Never reissue a writer ID under the same key. Give replacements a new ID and map it to the old dashboard name.
> - Make a reset require a new key before anything can be sent.
> - Have each receiver durably store the highest accepted `(restart or boot, message)` pair for its sender, and reject anything not greater. Do this only after the tag verifies, and before acting on the command.
> - Bind direction and target device in the AAD and check them. This prevents misdirected use but **does not** repair nonce reuse.
> - Replace the existing fleet key.
>
> **The transferable habit:** list every holder of a key, including the "other side" of the connection. Then ask how each one's nonce state could be copied, rewound or reissued.
