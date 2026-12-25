## Name the Attacker Before the Algorithm

### Advance Organizer

This course is about protecting data and proving who sent it. Before choosing any tool, you need to say **what you are protecting against**. A lock chosen without knowing the threat may guard the window while the door stands open.

From ch00.it06 you know that a **webhook** is a request another company's server sends to your URL when something happens, and that HTTPS is an encrypted pipe (scrambled in transit, still a black box for now).

This unit gives you four ideas:

| Idea | The question it answers |
| --- | --- |
| Attacker capabilities | What can a hostile party *do* to this data? |
| Confidentiality | Who can *learn* it? |
| Integrity | Was it *changed*? |
| Authenticity | Who *made* it? |

### Entry Prediction

An online shop runs this function when its payment company reports a payment. The team says, "It's secure. We only accept HTTPS."

```python
def handle_payment(request):
    if request.scheme != "https":            # refuse unencrypted requests
        raise PermissionError("not HTTPS")
    event = json.loads(request.raw_body)     # turn body bytes into data
    if event["status"] == "paid":
        ship_order(event["order_id"])
```

> [!question] Commit before reading on  
> A stranger learns the URL. Using their own computer, they send an HTTPS request whose body says order `A-1001` is `paid`. Nobody paid. Does the shop ship? Why?

> [!check]- Answer & Why  
> **Yes, it ships.** The request arrived over HTTPS, so the only check passes. HTTPS protected the stranger's false message on its way to the shop.
>
> In an ordinary HTTPS connection, the caller gets assurance that it reached the server for that domain name. The server gets **no** assurance about who the caller is. The code asks "was the pipe encrypted?" when it needed to ask "did the payment company write this?"

### Intuition to Formalism (Concreteness Fading)

#### Concrete: where can an attacker stand?

An **attacker** is anyone trying to make the system do what its owners did not intend. What they can do depends on where they can get access.

In this shop, a **front-door server** receives HTTPS from outside, opens the pipe, and passes the request to the order service over the company's own network using plain, unencrypted HTTP.

```mermaid
flowchart LR
    P["Payment company"] -->|"HTTPS pipe"| F["Front-door server<br/>the pipe ends here"]
    X["Stranger who knows the URL"] -->|"own HTTPS pipe"| F
    F -->|"plain HTTP"| N["Internal network link"]
    N --> S["Order service<br/>ships goods"]
    I["Hijacked machine inside the company"] -.->|"read, change, resend, forge"| N
```

#### Representational: four verbs

**Attacker capabilities** are the specific actions available from a given position:

- **Read:** see the contents.
- **Change:** alter a message on its way.
- **Resend:** deliver a copy of a real message again.
- **Forge:** create a new message that appears to come from someone else.

Each harmful action points to a goal your protection must deliver:

| Goal | Plain meaning | Capability it answers |
| --- | --- | --- |
| **Confidentiality** | Only intended parties can learn the contents | Read |
| **Integrity** | The receiver can detect any change made after the message was created | Change |
| **Authenticity** | The receiver can verify who created the message | Forge |
| *(extra rule: act only once)* | A real message cannot trigger its effect twice | Resend |

Look at the last row. A resent copy is unchanged and really was created by the sender. It passes both the integrity and authenticity checks, so you must handle it separately.

#### Worked Example: analyze the payment flow

**Step 1. List the message and its effect.** The body holds an event ID, order ID, amount and status. It causes goods to ship.  
*Why:* the effect tells you what an attacker gains.

**Step 2. Walk each position with the four verbs.**

| Position | Read | Change | Resend | Forge |
| --- | --- | --- | --- | --- |
| Watching the internet path | No, HTTPS | No, HTTPS | No, HTTPS | Not by watching |
| Anyone who can reach the URL | No | No | Only copies they somehow obtained | **Yes** |
| Hijacked machine that controls traffic on the internal link | **Yes** | **Yes** | **Yes** | **Yes** |

*Why:* HTTPS covers one stretch of the journey. Its protection stops where the pipe ends.

**Step 3. Turn each "yes" into a harm and a goal.**

- Forge a `paid` event → free goods → **authenticity**.
- Change the order ID → the wrong order ships → **integrity**.
- Read customer details → private data leaks → **confidentiality**.
- Resend a real event → goods ship twice → **act only once**.

**Step 4. Place each protection where it works.**

```python
def handle_payment(request):
    body = request.raw_body
    # Black box for now: confirms the payment company created these exact bytes
    if not proof_is_valid(body, request.headers):
        raise PermissionError("unknown sender or altered body")   # fail closed
    event = json.loads(body)
    if event["status"] != "paid":
        return
    # Saves the ID and returns False if it was already saved
    if not record_if_new(event["event_id"]):
        return
    ship_order(event["order_id"])
```

*Why each line:*

- The proof check gives **authenticity** and **integrity**, and it runs in the service that acts.
- The event ID stops repeats. It sits inside the proven body, so an attacker cannot swap in a fresh ID without failing the check.
- The proof does **not** hide anything. **Confidentiality** still needs encryption on both stretches, so the internal link should use HTTPS too.

How such a proof works comes later in the course. For now, your job is to know that it is required and what it must promise.

#### Faded Example: your turn

A company's HR service tells its payroll service, "Change employee 204's bank account to X." It uses plain HTTP on the company network. The team says, "Outsiders can't reach it."

Step 1 is done: the message holds an employee number and an account number, and it redirects salary. Assume an attacker controls a machine that sits on the traffic path.

> [!question] Complete steps 2 to 4  
> Which of the four verbs can the attacker use? Give one concrete harm for each, name the goal, and say where the check belongs.

> [!check]- Answer & Why
>
| Verb | Harm | Goal |
| --- | --- | --- |
| Read | Learns employees' bank details | Confidentiality |
| Change | Replaces X with the attacker's account | Integrity |
| Forge | Invents a change request for any employee | Authenticity |
| Resend | Re-applies an old account after the employee has updated it | Act only once |
>
> **Where:** payroll, the service that acts, must verify the sender and the exact contents, and reject repeats. The link must also be encrypted. "Outsiders can't reach it" says nothing about an attacker who is already inside.

#### Abstract: the invariant rule

> **For every message and every position an attacker can occupy, ask: read, change, resend, forge? For every harmful "yes," name the goal and the exact place that enforces it.**

A security claim is complete only when it states **message, attacker position, capability, goal, and enforcement point**.

### First-Principles Mechanism & Misconceptions

#### Why these are separate goals

- **Confidentiality** limits what an attacker learns. The receiver usually cannot tell that someone read a copy, so you must prevent reading *in advance*.
- **Integrity** and **authenticity** limit what the receiver accepts. The receiver must check, and must reject on failure (fail closed).

Scrambling data and checking data are different jobs. Doing one does not automatically do the other.

Integrity and authenticity are closely linked against a deliberate attacker. Suppose a message carries a check number that **anyone** can calculate. It catches accidental damage, but an attacker can change the message and calculate a new check number.

#### Misconception 1: "Encryption makes it secure"

Take a toy scrambler (not a safe design). It XORs the character `1` (byte `0x31`), the amount in a transfer, with a hidden byte that the attacker never sees.

> [!question] Predict  
> The attacker cannot read the hidden byte. They do know this position holds the digit `1`. Can they make the receiver see `9` (byte `0x39`)?

> [!check]- Answer & Why  
> **Yes.** The difference between the digits is `0x31 XOR 0x39 = 0x08`. The attacker XORs `0x08` into the scrambled byte.
>
> Here is one run, choosing `0x5C` as the hidden byte so you can check it:
>
| Stage | Calculation | Result |
| --- | --- | --- |
| Sender scrambles | `0x31 XOR 0x5C` | `0x6D` |
| Attacker alters | `0x6D XOR 0x08` | `0x65` |
| Receiver unscrambles | `0x65 XOR 0x5C` | `0x39`, which is `9` |
>
> The hidden byte cancels itself out as usual, and the attacker's `0x08` survives.

**Refute:** the attacker changed the meaning without ever seeing the hidden value.

A much larger hidden value does not help here. Even with $2^{256}$ possibilities, a scrambler built this way allows the same edit, because the attacker is not guessing anything. A huge search space measures resistance to guessing, not to tampering.

**Repair:** say "encryption aims at confidentiality." Ask separately, "What makes the receiver reject a changed or forged message?" Some well-designed tools do both jobs, but you must confirm that the tool promises both.

#### Misconception 2: "Internal traffic needs no threat model"

A **threat model** is your written answer to "who can stand where, and do what?"

> [!question] Predict  
> Two buildings are connected by a private cable that only your company uses. Is "nobody else can read it" a fact or an assumption?

> [!check]- Answer & Why  
> **An assumption.** Private ownership does not stop someone tapping the cable or taking over a machine at either end.
>
> This has happened at large scale. In October 2013, the Washington Post reported that US and British intelligence agencies had tapped private links between Google's and Yahoo's data centres.

**Repair:** treat the internal network as another path. You may decide a risk is acceptable, but write down the position and the capability you are accepting.

#### Misconception 3: "HTTPS proves who sent the request to my application"

You tested this in the Entry Prediction. HTTPS protects a **connection** between two ends. Your application cares about who created the **message**. If a front-door server opens the pipe and passes the request on, the order service is no longer inside that pipe.

#### Boundaries of this method

- An attacker may also **drop or delay** messages. A validity check cannot force a message to arrive, so that needs other defences.
- If the attacker controls the sender or receiver itself, protecting the message in transit is not enough. A hijacked sender can create false messages that pass as its own.
- Authenticity tells you **who** created a message, not whether its contents are true or whether that sender is *allowed* to do this.

### Contrasting Cases

| Situation | Confidentiality | Integrity | Authenticity | Resend danger |
| --- | --- | --- | --- | --- |
| **A.** App downloads a public software update | Usually not needed for the file | Essential | Essential: from the real maker | An old, flawed version is offered again |
| **B.** Anonymous staff feedback form | Essential | Essential | Staff identity is deliberately hidden, though staff still need assurance they reached the real form | Duplicate entries skew results |
| **C.** Phone tells a door to unlock | Depends: it may reveal when you come home | Essential | Essential | Severe: a saved command opens the door later |

The same four verbs give different requirements. In case A, a file can be completely public and still be dangerous if altered. In case B, identifying the sender would defeat the purpose.

**Non-example:** "We use military-grade encryption, so the update system is secure."

This names no attacker, position, capability or goal. It does not say what happens if someone offers the app a different file.

### Exit Check (Unassisted Production)

Answer from memory, in your own words.

> [!question] 1. Mechanism recall  
> Why can a message be unreadable to an attacker and still be changed by them?

> [!check]- Answer & Why  
> Hiding contents and detecting changes are different jobs. Scrambling limits what can be learned. It does not by itself give the receiver a way to reject altered bytes. In the XOR toy, a chosen difference passed straight through unscrambling.

> [!question] 2. Discrimination  
> Name what each incident violates.
>
> - (a) A contractor opens a salary file.
> - (b) Someone alters one digit of a transfer in transit.
> - (c) Someone sends an invented order posing as the warehouse service.
> - (d) A real "refund 20" request is captured and delivered five more times.

> [!check]- Answer & Why
>
> - (a) **Confidentiality:** information was learned by the wrong party.
> - (b) **Integrity:** the message changed after creation.
> - (c) **Authenticity:** the claimed creator is false.
> - (d) **Act only once:** each copy is genuine and unaltered, so integrity and authenticity checks alone would accept it.

> [!question] 3. Novel transfer  
> A home electricity meter sends hourly readings over the utility's own radio network to a billing service. The team says the readings are "just numbers on our private network." Assume an attacker with radio equipment can receive, block and transmit. Write the threat analysis.

> [!check]- Answer & Why
>
| Verb | Harm | Requirement |
| --- | --- | --- |
| Read | Usage patterns may reveal when a home is empty | Confidentiality |
| Change | A bill is raised or lowered | Integrity, checked by billing |
| Forge | False readings are filed under someone's meter | Authenticity of each meter |
| Resend | An old reading is counted again | Act only once, for example with a reading number covered by the integrity and authenticity check |
>
> "Private network" is an assumption, since radio signals can be received by others. Blocking is a separate delivery problem. If the meter itself is tampered with, it may send false readings that pass every message check.

> [!question] 4. Spiral link to ch00.it06  
> A provider calls your webhook URL over ordinary HTTPS. Which side has its identity checked by HTTPS, and what must your function still establish?

> [!check]- Answer & Why  
> HTTPS checks **your server's** identity for the provider, which is the caller. It does not identify the provider to you. Your function must still establish that the provider created this exact body, and that the event has not already been acted on. Both checks must fail closed.

### Retention Anchors

**Primitives**

- Capabilities: **read, change, resend, forge**
- Confidentiality: who can learn it
- Integrity: whether it was changed
- Authenticity: who created it

**Causal edges**

- Attacker's position → available capabilities
- Read → need confidentiality
- Change → need integrity
- Forge → need authenticity
- Resend → need an act-only-once rule
- Pipe ends → its protection ends
- Failed check → reject

**Refuted misconceptions**

- "Secure" is not one property, and encryption alone does not promise integrity.
- A larger hidden value does not repair a design that allows tampering.
- An internal network still needs a threat model.
- HTTPS does not, by itself, tell your application who wrote a request.
