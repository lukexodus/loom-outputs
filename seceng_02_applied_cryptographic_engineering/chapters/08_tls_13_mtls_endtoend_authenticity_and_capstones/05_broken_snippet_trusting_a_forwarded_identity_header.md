## Broken Snippet: Trusting a Forwarded Identity Header

### Advance Organizer

**Where you are.** You can validate a certificate chain, follow a TLS 1.3 handshake and set up mutual TLS (mTLS). This unit asks what those checks still tell you after a request has passed through other machines.

**Two refreshers:**

- **Requests and HTTPS:** a client sends a server a request made of *headers* (name and value lines) and a *body* (the content), and HTTPS carries it inside TLS.
- **Mutual TLS:** both sides prove possession of a certificate's private key, which establishes *identity*, and the receiver must still decide what that identity is *permitted* to do.

**The problem.** Real requests rarely travel straight from the caller to the code that acts on them. They pass through:

- a **proxy**, a program that receives requests and passes them on to another server
- a **load balancer**, a proxy that also shares requests among several copies of a server
- a **message queue**, a waiting line for tasks, run by a server called a **broker**, where one program leaves a message and another picks it up later

The code at the end still needs to know who asked.

> [!question] Entry Prediction  
> A shop's API lets one partner, `billing.partner.example`, order refunds. The partner connects using mTLS. Ordinary customers use the same address with no client certificate. The code below is *pseudocode* (simplified code, not a real library).
>
> 
>
```python
# Load balancer: the only machine meant to face the internet
def forward(request, tls):
    if tls.client_cert_is_valid:
        request.headers["X-Client-Name"] = tls.client_cert_name   # set or replace
    send_plain_http("app:8080", request)      # across the private company network

# App: accepts connections on port 8080 (a numbered "door" on the machine)
def create_refund(request):
    caller = request.headers.get("X-Client-Name")
    if caller != "billing.partner.example":
        raise Forbidden()
    queue.publish({"order": request.body["order"],       # this link uses TLS
                   "amount": request.body["amount"],
                   "requested_by": caller})

# Worker: takes messages from the queue, also over TLS
def handle(message):
    if message["requested_by"] != "billing.partner.example":
        raise Forbidden()
    pay_refund(message["order"], message["amount"])
```
>
> An outsider with **no certificate** connects over correctly verified HTTPS and adds the header `X-Client-Name: billing.partner.example`. What happens?
>
> **A.** The TLS handshake fails.  
> **B.** The load balancer discards the outsider's header.  
> **C.** The refund is paid.

> [!check]- Answer & Why  
> **C. The refund is paid.**
>
> - **Not A:** the load balancer must admit ordinary customers, so a client certificate is optional. The outsider's handshake is as valid as any customer's.
> - **Not B:** the load balancer writes the header only *when there is a certificate*. With none, it never touches the header, so the outsider's own text goes through.
> - The app cannot tell who typed the header. The worker then receives the same name, copied into a message.
>
> No cipher was broken and no certificate check was switched off.

### Concrete-to-Abstract Model

#### Concrete: follow one forged request

1. The outsider and the load balancer complete a TLS handshake. The outsider has verified the *server*. The server has verified nothing about the outsider.
2. The load balancer decrypts the request. It is now ordinary readable bytes in that machine's memory.
3. The load balancer opens a **separate connection** to the app and sends those bytes, forged header included.
4. The app reads a name and believes it.

#### Three names for what happened

- **TLS termination at a proxy:** the proxy is the endpoint of the caller's TLS connection. It holds the server's private key, decrypts, and can read, change or add anything before sending the request onward.
- **Hop-by-hop protection:** a **hop** is one connection between two neighbors. Each TLS connection protects only its own hop. A second TLS connection after the proxy is a new protection with new keys and a new pair of verified parties.
- **Identity-header spoofing:** to *spoof* is to fake an identity. Here, someone writes the header that a backend (the server behind the proxy) treats as proof of who is calling.

#### Representational: the map

Solid arrows show the intended route. Dotted arrows show the two ways to forge.

```mermaid
flowchart LR
    P["Partner"] -->|"Hop 1: mTLS"| LB["Load balancer<br/>Hop 1 TLS ENDS here<br/>writes the name header"]
    X["Internet outsider"] -.->|"Hop 1: TLS<br/>forged header"| LB
    LB -->|"Hop 2: plain HTTP<br/>no TLS"| APP["App<br/>believes the header"]
    Y["Other internal program"] -.->|"direct to port 8080<br/>forged header"| APP
    APP -->|"Hop 3: TLS"| Q["Queue broker<br/>Hop 3 TLS ENDS here<br/>holds a readable message"]
    Q -->|"Hop 4: TLS"| W["Worker<br/>pays the refund"]
```

#### Abstract: the invariant

> **A TLS guarantee covers one connection, between its two endpoints, and ends where that connection ends.**

It follows that a name in a header or a message field is only a **claim**. It deserves no more trust than everyone who could have written or changed it.

Compare this with `verify=False`. There, a needed check was turned off. Here, checks can all pass and the forgery still works, because **the check was about a different pair of parties**.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: trace, spoof, repair

**Step 1. Name the attackers and what they can do.**

- *Outsider:* can send any HTTPS request to the public address.
- *Insider position:* controls some other program on the private network and can open connections from it.

*Why first:* "Is this safe?" has no answer until you know who is trying to break it.

**Step 2. For each hop, record who verified whom.**

| Hop | What the receiver learns about the sender | Where the protection ends |
| --- | --- | --- |
| 1. Caller → load balancer | Partner: holds the key for a partner certificate. Customer: nothing from TLS. | At the load balancer |
| 2. Load balancer → app | **Nothing.** Plain HTTP can also be read or altered on the way. | There is none |
| 3. App → broker | TLS lets the app verify the broker. The broker identifies the app by a password. | At the broker |
| 4. Broker → worker | Left for you in the faded step | Left for you |

*Why:* writing each hop separately stops "we use TLS" from blurring into one guarantee.

**Step 3. Find where proof turns into a claim.** On Hop 1 the partner's identity is *proved* with a private key. At the load balancer it becomes a line of text. The private key does not travel onward, so the app cannot repeat the check.

**Step 4. List everyone who can write that text.** The load balancer, any certificate-less outsider (it passes their copy through), anyone able to alter Hop 2, and any program that can connect to port 8080.

**Step 5. Exploit it.** `curl` is a command-line program that sends requests. `-H` adds a header and `-d` adds body data.

```bash
# Outsider: ordinary, fully verified HTTPS
curl https://api.shop.example/refunds \
     -H "X-Client-Name: billing.partner.example" \
     -d "order=1001" -d "amount=500"

# Insider position: skips the load balancer completely
curl http://app:8080/refunds \
     -H "X-Client-Name: billing.partner.example" \
     -d "order=1001" -d "amount=500"
```

**Step 6. Repair Hops 1 and 2.**

```python
# Load balancer
def forward(request, tls):
    request.headers.delete_all("X-Client-Name")        # (1) every request, every route
    if tls.client_cert_is_valid:
        request.headers["X-Client-Name"] = tls.client_cert_name       # (2)
    send_over_mtls("app:8443", request,                # (3)
                   my_cert=LB_CERT, trusted_ca=INTERNAL_CA,
                   expected_name="app.internal")

# App: listens only on 8443 and REQUIRES a client certificate from INTERNAL_CA
def create_refund(request, connection):
    if connection.verified_client_name != "lb.internal":              # (4)
        raise Forbidden()
    caller = request.headers.get("X-Client-Name")      # (5) the load balancer's report
    if caller != "billing.partner.example":
        raise Forbidden()
    # ... publish as before
```

| Line | Why it is needed |
| --- | --- |
| (1) | Removes whatever the caller typed, including repeated copies and different capitalizations (header names ignore case). |
| (2) | Writes only a name that the load balancer itself verified. |
| (3) | Protects Hop 2, proves to the app who is connecting, and makes the load balancer check that it reached the real app. |
| (4) | Checks the **exact name**. "Has some internal certificate" would let every internal program forge the header. |
| (5) | Is believable only because of (1), (2) and (4). |

The app has still not verified the partner. It has verified the load balancer and *chosen to believe its report*. A compromised load balancer, or a stolen `lb.internal` private key, can still name anyone.

**Step 7. Test that the forgeries are rejected.**

| Attempt | Expected result |
| --- | --- |
| No certificate, forged header | `Forbidden` |
| A different partner's certificate, forged header | `Forbidden` |
| Another internal program connects to 8443 with its own certificate | `Forbidden` |
| Anyone connects to the old port 8080 | Connection refused |
| The real billing partner | Refund request accepted |

**A real-configuration trap.** The widely used proxy program nginx forwards the caller's headers by default. Its `proxy_set_header` setting replaces a named header, and an empty value removes it. However, if a `location` block (the settings for one group of web addresses) has *any* `proxy_set_header` line of its own, it stops inheriting all such lines from the level above. An identity header cleared globally can therefore reappear on one route. Test every route.

#### Faded step: finish the trace through the queue

> [!question] Your turn  
> Assume Hops 1 and 2 are repaired. Many internal programs have a broker password that lets them publish to any queue.
>
> 1. On Hop 4, what does TLS let the worker verify, and where does that protection end?
> 2. Who can write `requested_by`?
> 3. Describe the forgery.
> 4. The broker is changed so that **only the app** may publish to the refunds queue. What improves, and what must the worker still trust?

> [!check]- Answer & Why
>
> 1. The worker verifies that it is talking to the **broker**. The protection ends at the worker. It says nothing about who created the message.
> 2. The app, every program allowed to publish to that queue, and whoever can change messages inside the broker.
> 3. A compromised internal program publishes `{"order": 1001, "amount": 500, "requested_by": "billing.partner.example"}` over its own valid TLS connection. The load balancer and app are never involved, so their repairs do not help.
> 4. The other programs can no longer publish there, which closes that path. The worker still trusts the **broker** to enforce the rule and leave messages unchanged, and trusts the **app** (and, through it, the load balancer) to write the name truthfully. The worker itself has not verified the partner.

#### Misconception repair

**"It is all HTTPS, so the app knows the request really came from the partner."**

This stretches a one-connection guarantee across the whole route. Even with TLS on all four hops, the load balancer and broker each remove the protection, handle readable data and start again. TLS on Hop 4 faithfully delivers a forged message that was already in the queue. A longer key or a stronger cipher changes nothing, because the attacker never needs to break one.

**"Only the load balancer can reach the app."**

This is a statement about network settings, and nothing in the original app code checks it. It can become false through a mistaken network rule, a test tool left running, a compromised neighboring program, or a bug that lets an outsider make an internal program send requests for them. Network rules that limit who can connect are worth having. The app should *also* require and check the load balancer's certificate, so that one mistaken rule does not hand out partner powers.

### Exit Check (Production & Transfer)

> [!question] A clinic's prescription pipeline  
> Staff laptops connect to a gateway (a proxy at the entrance) using mTLS, and a certificate is **required**. All links use TLS 1.3.
>
> 
>
```python
# Gateway
def forward(request, tls):
    request.headers.add("X-Staff-Id", tls.client_cert_name)   # adds; keeps existing copies
    send_over_mtls("orders:8443", request)

# Orders service: accepts ANY certificate from the clinic's internal CA
def prescribe(request, connection):
    staff = request.headers.get_first("X-Staff-Id")
    if role_of(staff) != "doctor":
        raise Forbidden()
    queue.publish({"drug": request.body["drug"], "prescriber": staff})
```
>
> A pharmacy worker dispenses any queued drug whose `prescriber` is a doctor. Many internal programs hold internal certificates and can publish to this queue.
>
> 1. Explain why "every link uses TLS 1.3" does not show the pharmacy that a doctor prescribed the drug.
> 2. How can a nurse with a valid laptop certificate prescribe?
> 3. Give two forgery routes that skip the gateway.
> 4. Repair all three problems and state what the pharmacy still trusts.

> [!check]- Answer & Why  
> **1. Cause.** Each TLS connection ends at the next machine. The gateway, orders service and broker each handle readable data. The pharmacy verifies only the broker, and `prescriber` is text written earlier by someone else.
>
> **2. Nurse.** The nurse sends `X-Staff-Id: <a doctor's name>`. The handshake succeeds with the nurse's real certificate. The gateway *adds* the nurse's name after the forged one, and `get_first` reads the forgery.
>
> **3. Skipping the gateway.**
>
> - Any program with an internal certificate connects to `orders:8443` and supplies the header. The certificate proves which program it is, but the service never checks whether that program may report staff identities.
> - Any program allowed to publish writes a doctor's name straight into a queue message.
>
> **4. Repairs.**
>
> - Gateway: delete every `X-Staff-Id`, then set exactly one from the verified certificate.
> - Orders service: require the verified client name to be the gateway's exact name before reading the header. Keep the role check, since identity is not permission.
> - Broker: allow only the orders service to publish to the prescription queue.
>
> The pharmacy still trusts the broker, the orders service and the gateway. These repairs limit **who can write the claim**. They do not let the pharmacy verify the doctor for itself.

### Retention Anchors

**Core ideas**

- **TLS termination:** the proxy is a true TLS endpoint and sees readable data.
- **Hop-by-hop protection:** each connection has its own keys, verified parties and end.
- **Identity-header spoofing:** a backend accepts a name that an attacker was able to write.

**Causal edges**

- Proxy ends TLS → caller's cryptographic proof stops there → identity continues as text.
- Caller's copy not deleted → outsider can supply the identity.
- Backend does not verify the sender → anyone who can reach it can supply the identity.
- Queue stores readable messages → a field such as `requested_by` is only as trustworthy as its possible writers and the broker.

**Boundary conditions**

- A forwarded header is usable when the proxy removes incoming copies, writes its own verified value, **and** the backend verifies that the connection comes from that proxy.
- Even then it is a report. A compromised proxy can lie.
- A load balancer that passes encrypted bytes straight through does not end TLS there. It also cannot read or add HTTP headers.
- **The question to ask at every arrow:** *Who verified whom, where does that stop, and who can write the data after it?*
