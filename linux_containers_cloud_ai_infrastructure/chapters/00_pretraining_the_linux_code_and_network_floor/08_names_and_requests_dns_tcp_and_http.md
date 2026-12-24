## Names and Requests: DNS, TCP, and HTTP

### Advance Organizer

**Where you are.** In *Addresses, Routes, and Listening Sockets* you saw that a packet (a small chunk of data labelled with where it came from and where it is going) travels to an IP address, and that the kernel hands it to whichever program is listening on the destination port.

**The problem now.** People type names such as `shop.test`, not addresses, and they want a particular document back. Three jobs have to happen in order:

| Step | Question it answers | Name of the mechanism |
| --- | --- | --- |
| 1 | Which address does this name mean? | **DNS** (Domain Name System) |
| 2 | Can I open a two-way channel to that address and port? | **TCP** (Transmission Control Protocol) |
| 3 | What am I asking for, and what was the answer? | **HTTP** (Hypertext Transfer Protocol) |

A **protocol** is an agreed set of message formats and turn-taking rules. The program that starts the conversation is the **client**, and the program that waits for it is the **server**.

**Why it matters.** Containers, clusters, and model-serving systems all depend on these three steps. When something breaks, your first job is to find *which step* broke.

> [!question] Entry Prediction  
> You request port 8001 on your own lab VM twice.
>
> - **Run A:** no program is listening on the port.
> - **Run B:** the kernel is told to silently throw away everything sent to that port.
>
> Will the two errors be the same? Which run fails sooner? Write down your answer and one reason.

> [!check]- Answer & Why  
> They differ. Run A fails almost at once with **connection refused**, because the machine sends back an explicit "no". Run B sits waiting and then **times out**, because nothing comes back at all. An answer of "no" and no answer are different evidence, so they point to different causes.

### Concrete-to-Abstract Model

#### The grounded case

Take a snapshot of your lab VM first. In **terminal 1**, make a file and serve it with a small ready-made web server that ships with Python. You do not need to know any Python for this.

```bash
mkdir -p ~/netlab && cd ~/netlab
echo 'hello from the lab' > hello.txt
python3 -m http.server 8000 --bind 127.0.0.1
```

In **terminal 2**, give the loopback address a practice name, then request the file. `curl` is a command-line client, and `-v` (verbose) makes it narrate each step.

```bash
echo '127.0.0.1 shop.test' | sudo tee -a /etc/hosts
curl -v http://shop.test:8000/hello.txt
```

The text you typed last is a **URL**, a full address for one thing:

| Part | Value | Used in |
| --- | --- | --- |
| `http://` | which protocol to speak | step 3 |
| `shop.test` | host name | step 1 |
| `:8000` | port (80 if omitted for `http`) | step 2 |
| `/hello.txt` | path: which item you want | step 3 |

#### The trace

The output below is trimmed and illustrative. Exact wording varies between `curl` versions.

```text
* IPv4: 127.0.0.1                      <- step 1: name became an address
*   Trying 127.0.0.1:8000...           <- step 2: opening TCP
* Connected to shop.test (127.0.0.1) port 8000
> GET /hello.txt HTTP/1.1              <- step 3: request
> Host: shop.test:8000
>
< HTTP/1.0 200 OK                      <- step 3: response
< Content-type: text/plain
< Content-Length: 19
<
hello from the lab
```

Lines starting `>` were sent by the client. Lines starting `<` came from the server. Lines starting `*` are `curl`'s own commentary.

```mermaid
sequenceDiagram
    participant C as curl (client)
    participant N as Name lookup
    participant S as Server side
    C->>N: What address is shop.test?
    N-->>C: 127.0.0.1
    C->>S: SYN to port 8000 (may we talk?)
    S-->>C: SYN-ACK (yes)
    C->>S: ACK (agreed, connection open)
    C->>S: GET /hello.txt
    S-->>C: 200 OK and the file contents
```

#### Step 1: DNS resolution and caching

**Resolution** means turning a name into an address. On a typical Linux system, a program's lookup first checks the local file `/etc/hosts`. That is where your `shop.test` line lives, so DNS was never needed here.

For public names, the machine asks a **resolver**, a server that finds answers on your behalf. If it has no saved copy, it works down the naming tree until it reaches the **authoritative server**, which holds the official entry. That entry is called a **record**. An **A record** maps a name to an IPv4 address.

```text
shop.example.   300   IN   A   203.0.113.10
    name        TTL        type   address
```

A **cache** is a saved copy kept for reuse. **TTL** (time to live) is the number of seconds a cache may reuse the record before asking again.

You can watch this with `dig`, a tool that sends DNS questions. Run `dig example.com` twice, a few seconds apart. In the answer section, a falling TTL (say 300, then 278) shows you are getting a saved copy that is ageing. Large public resolvers use many machines with separate caches, so the number can sometimes jump instead.

#### Step 2: TCP connections

A **TCP connection** is a two-way byte channel whose state is tracked by the kernels at both ends. Your program holds it as a file descriptor, just like 0, 1, and 2.

It begins with a three-message **handshake**: SYN, SYN-ACK, ACK. After that, TCP numbers the bytes, resends lost data, and delivers everything in order. It does not know or care what the bytes mean.

One connection is identified by four values: client address, client port, server address, server port. That is why one server port can hold many connections at once.

#### Step 3: HTTP requests and status codes

HTTP is text with meaning, sent over the connection.

- A **request** has a method (`GET` means "give me this"), a path, and **headers**, which are `Name: value` lines of extra information. A blank line ends the headers.
- A **response** has a **status code**, headers, a blank line, and usually a **body** (the content itself).

| Code | Meaning | First place to look |
| --- | --- | --- |
| `200` | Succeeded | Nothing is wrong at this level |
| `301` | Moved, see the new location | The `Location` header |
| `404` | Server has nothing at that path | The path you asked for |
| `500` | Server hit an internal error | The server program |
| `503` | Server cannot serve right now | The server, or what it relies on |

Codes starting with 4 report a problem with the request. Codes starting with 5 report a problem on the serving side.

#### The invariant

> **Each step needs the one before it.** The furthest step you have *evidence* of reaching tells you where to look next.

No address means no connection attempt. No connection means no HTTP request. A status code proves that something at the other end received your request and answered in HTTP.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: four failures, one method

Keep the server running. For each command, check the exit status with `echo $?` immediately afterwards.

**Case 1: the name fails.** Names ending `.invalid` are reserved so that they never resolve.

```bash
curl -v http://nosuch.invalid/
# curl: (6) Could not resolve host: nosuch.invalid
```

*Reasoning:* there is no `Trying ...` line, so no connection was attempted. Look at the spelling, `/etc/hosts`, and DNS. The server is not yet a suspect.

**Case 2: refused.** Nothing is listening on port 8001.

```bash
curl -v http://shop.test:8001/
# * connect to 127.0.0.1 port 8001 ... failed: Connection refused
# curl: (7) Failed to connect to shop.test port 8001 ...
```

*Reasoning:* the name resolved. The SYN reached the machine, and a reset ("no") came back. Check `ss -ltn` on the server: is anything listening on **this address and this port**?

**Case 3: timed out.** Now tell the kernel's packet filter (its **firewall**) to discard traffic to that same port.

```bash
sudo iptables -I INPUT -p tcp --dport 8001 -j DROP
curl -v --connect-timeout 3 http://shop.test:8001/
# curl: (28) ... timed out / Timeout was reached
sudo iptables -D INPUT -p tcp --dport 8001 -j DROP   # undo
```

*Reasoning:* the SYN got no reply of any kind. `--connect-timeout 3` tells `curl` to stop waiting after 3 seconds. Look for a filter that drops packets, a wrong or powered-off address, or a broken network path (including the path the reply must take back).

**Case 4: HTTP says no.**

```bash
curl -v http://shop.test:8000/missing.txt
# < HTTP/1.0 404 File not found
echo $?      # 0
```

*Reasoning:* all three steps worked mechanically. The server answered that it has no such file. `curl` exits 0 because it successfully fetched an answer. Add `--fail` if a script should treat codes of 400 and above as failure (exit status 22).

#### The method as a picture

```mermaid
flowchart TD
    A{"Got an address?"} -- "no" --> E6["curl 6: check the name"]
    A -- "yes" --> B{"Reply to SYN?"}
    B -- "reset" --> E7["Refused, curl 7: check the listener"]
    B -- "silence" --> E28["Timed out, curl 28: check path and filters"]
    B -- "SYN-ACK" --> C{"HTTP response?"}
    C -- "none" --> E52["Check the server program"]
    C -- "4xx or 5xx" --> H["Check the request or the server"]
    C -- "2xx" --> OK["Success"]
```

#### Faded step 1: you finish the diagnosis

> [!question] Complete steps 2 and 3
>
> 
>
```text
*   Trying 203.0.113.10:8080...
* connect to 203.0.113.10 port 8080 ... failed: Connection refused
curl: (7) Failed to connect to api.shop.example port 8080 ...
```
>
> 1. Name step: *succeeded, since an address is being tried.*
> 2. TCP step: ______
> 3. Next command to run, and on which machine: ______

> [!check]- Answer & Why  
> 2. TCP failed with an active refusal. Something answered the SYN with a reset.  
> 3. On the server, run `ss -ltn` and look for port 8080. It may be absent (the program is not running, or uses another port), or it may show `127.0.0.1:8080`, which accepts only connections from that same machine. Changing the DNS record would be premature unless 203.0.113.10 is the wrong machine, so confirm the address too.

#### Misconception 1: "Refused and timed out mean the same thing"

|  | Connection refused | Connection timed out |
| --- | --- | --- |
| What came back | A reset | Nothing |
| Typical speed | Almost immediate | As long as the client keeps waiting |
| Common causes | No listener on that address and port | Dropped packets, dead address, broken path |

**Boundaries.** "Refused" does not *prove* that no program is listening, because a firewall can be set to send a rejection itself. Also, exit status 28 can occur after connecting if you limit the whole request (`--max-time`). Check whether `Connected to` appeared before blaming the network. Errors such as `No route to host` or `Network is unreachable` also give exit status 7 but are not refusals, so read the message as well as the number.

#### Misconception 2: "A DNS change reaches every client immediately"

Editing the record changes the authoritative copy only. It does not erase copies that caches already hold.

**Worked timeline.** The TTL is 3600 seconds (60 minutes).

| Time | Event | What this client uses |
| --- | --- | --- |
| 10:00 | Resolver fetches the old address | old |
| 10:15 | You change the record | old (45 minutes left) |
| 10:59 | Client asks again | old |
| 11:00 | Saved copy expires, resolver fetches again | new |

A different client with an empty cache at 10:16 gets the new address at once. So for a while, **different users reach different machines**. If caches obey the TTL, the longest a resolver keeps the old answer after your change is one full old TTL.

#### Faded step 2: plan a change

> [!question] Shorten the overlap  
> A record has TTL 7200 seconds. You plan to move the service. At 09:00 you lower the TTL to 60, leaving the address unchanged.
>
> 1. Old-TTL copies may survive until: ______
> 2. If you change the address after that, resolvers may serve the old one for at most: ______

> [!check]- Answer & Why
>
> 1. **11:00.** A cache that fetched just before 09:00 still holds a 7200-second (2-hour) copy, and it has not heard that you lowered the TTL.
> 2. **60 seconds**, assuming caches obey the TTL. Keep the old server running beyond that, because some clients may not.

**Boundaries.** Some programs keep their own saved addresses, and an already-open TCP connection keeps using its old address because it does not look the name up again. A line in `/etc/hosts` overrides DNS for programs using the normal system lookup. "That name does not exist" answers can also be cached. Use `getent ahostsv4 NAME` to see what the system lookup gives a program, and `dig NAME` to see what a DNS query returns.

### Exit Check (Production & Transfer)

> [!question] A. Explain the cause  
> Without looking back, explain to a new teammate why a `404` and `Could not resolve host` call for completely different investigations. Include what each one proves.

> [!check]- Answer & Why  
> A `404` is an HTTP response, so an address was obtained, a connection opened, a request delivered, and something answered. Investigate the path, and whether you reached the intended server. `Could not resolve host` means no address was obtained, so no connection was attempted. Investigate the name, the local lookup settings, and DNS. The server's files cannot be the cause.

> [!question] B. Produce it yourself  
> Restore your snapshot. From a blank terminal and without copying the commands above, create each result and write your predicted exit status **before** each run: success, unresolved name, refused, timed out, and a `404`. For refused and timed out, use the same address and port.

> [!check]- Answer & Why  
> Expected exit statuses: success **0**, unresolved **6**, refused **7**, timed out **28**, `404` **0** (or **22** with `--fail`). You need a listening server for success and `404`, no listener for refused, and a DROP rule for timed out. Using one address and port for the last two shows that the *reply behaviour* causes the difference. Remove the rule or restore the snapshot afterwards.

> [!question] C. Transfer: a server move  
> At 14:00 the A record for `api.shop.example` (TTL 600 seconds) changes from `203.0.113.10` to `203.0.113.20`.
>
> - 14:04, Ana gets `200` from the **old** server.
> - 14:04, Ben resolves the **new** address and gets `Connection refused` on port 80.
> - On the new server, `ss -ltn` shows `127.0.0.1:80`.
> - 14:30, Chen's requests still reach the old server.
>
> Explain all three people's results. Then give the fix for Ben and a way to test the new server for this name regardless of what DNS caches hold.

> [!check]- Answer & Why
>
> - **Ana:** a cached copy of the old address can legitimately survive until 14:10.
> - **Ben:** his lookup is current, but the new server listens only on loopback. No socket accepts `203.0.113.20:80`, so the kernel refuses.
> - **Chen:** the 600-second TTL ran out long ago, so ordinary obedient DNS caching does not explain this. Check for an `/etc/hosts` line, a long-lived connection, a program with its own cache, or a resolver ignoring the TTL. Compare `getent ahostsv4` with `dig`.
> - **Fix:** configure the new server to listen on `203.0.113.20:80` or on all IPv4 interfaces (`0.0.0.0:80`).
> - **Test:** `curl -v --resolve api.shop.example:80:203.0.113.20 http://api.shop.example/`. This supplies the address yourself while keeping the same name in the request. It tests TCP and HTTP, **not** DNS.
>
> Keep the old server running until clients such as Chen's have moved.

### Retention Anchors

**Core primitives**

- **DNS:** name to address, with answers cached for a TTL.
- **TCP:** a connection opened by SYN, SYN-ACK, ACK, carrying ordered bytes.
- **HTTP:** a request and a response, with a status code.

**Causal edges**

- No address → no TCP attempt.
- Reset → refused. Silence → timed out.
- Changed record + unexpired cache → old address still used.
- Status code received → the problem is no longer "can I reach anything?"

**Boundary conditions**

- `curl` exit status 0 does not mean HTTP success unless you ask for that with `--fail`.
- A refusal can come from a firewall as well as from a missing listener.
- TTL limits obedient caches, not open connections or manual overrides.
- A **proxy** (a middle server that makes requests for you) changes which machine an error describes.
- `https` adds an encryption setup between TCP and HTTP, which can fail on its own. This unit used plain `http` only.
