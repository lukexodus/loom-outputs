## Addresses, Ports, and Connections

**From the last unit:** a *process* is a running program. It has a process ID (PID), a parent process ID (PPID), and a user ID (UID), where UID 0 is root.

*About the examples:* the records here are simplified for teaching and do not copy any product's log format. Addresses beginning `198.51.100.` or `203.0.113.` are reserved for documentation. Here they stand for machines out on the internet.

### Advance Organizer

A process record tells you **what ran** on a machine. It does not tell you **whom that process talked to**. Intrusions usually involve talking: someone reaches in, or something on the inside reaches out.

Your path so far is: log records → processes → **network connections (this unit)** → who is acting.

By the end, you should be able to look at the two ends of a connection and say which side probably started it and which service was probably waiting for it.

Three words come first:

- A **network** is a set of machines that can send messages to each other. The internet is a very large one.
- A **host** is one machine on a network.
- A **service** is a job that a running program offers to others, such as handing out web pages.

> [!question] Entry Prediction  
> A log shows one connection with these two ends. The order of `end_a` and `end_b` means nothing.
>
> `time=2026-03-14T09:02:11Z end_a=10.0.4.12:22 end_b=198.51.100.7:50514`
>
> Each end is written as `address:number`. Which side do you think started the connection? What might the other side have been doing? Commit to a guess and a reason.

> [!check]- Answer & Why  
> `198.51.100.7` probably started it, and `10.0.4.12` was probably waiting for remote logins.
>
> The number 22 is the usual choice for **SSH**, a service that lets you log in to another machine and type commands there. The number 50514 is large and looks like one picked on the spot. A waiting service normally uses a known number, and the side that calls it uses a temporary one.
>
> "Probably" matters. You will see why below.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: one laptop opens one web page

A laptop asks a machine called `web01` for a page. `web01` keeps these records:

```text
time=2026-03-14T01:00:00Z host=web01 event=listen pid=880 program=webserver local=10.0.4.12:443
time=2026-03-14T01:05:32Z host=web01 event=accept pid=880 local=10.0.4.12:443 remote=10.0.4.31:52344
```

Read them field by field:

- `local` is this host's end, and `remote` is the other end.
- `event=listen` means process 880 told the operating system: "give me whatever arrives at number 443."
- `event=accept` means a caller arrived, and process 880 took the call.

#### Name the three ideas

**1. IP address.** An IP (Internet Protocol) address is a number that says **where on a network** to deliver data. The common older form, IPv4, is four numbers from 0 to 255 separated by dots, such as `10.0.4.12`. A newer, longer form (IPv6) uses letters, digits, and colons. The reasoning in this unit works for both.

**2. Port and listening service.** A port is a number from 0 to 65,535 that says **which program's traffic** this is on that host. A **listening service** is a process that is waiting for callers on a port.

**3. Connection.** The side that makes the call is the **client**. The side that was waiting is the **server**. Each end, written `address:port`, is called a **socket**. A connection joins two sockets.

As a rough picture, the address is a building's street address, and the port is a numbered service window inside it. The picture breaks in one important way: a real window often has a fixed sign, but any program can sit behind any unused port number.

#### Representational: the same exchange as a picture

```mermaid
sequenceDiagram
    participant C as Laptop 10.0.4.31 (client)
    participant S as web01 10.0.4.12 (server)
    Note over S: PID 880 is listening on port 443
    C->>S: Opening call from port 52344 to port 443
    S-->>C: Accepted, reply from port 443 to port 52344
    C->>S: Request for a page
    S-->>C: The page
```

| Question | Client end | Server end |
| --- | --- | --- |
| Address | `10.0.4.31` | `10.0.4.12` |
| Port | `52344` | `443` |
| How the port was chosen | picked by the operating system for this call | set in advance by the service |
| Who moved first | made the call | was waiting |

#### Abstract: the rule

A connection is identified by **two address-port pairs** (plus the set of communication rules it uses). The server's port is chosen **before** any call. The client's port is usually chosen **at the moment** of the call.

So, to read an unknown connection:

1. Split it into its two `address:port` ends.
2. Find the end whose port is a known service number. That end was **probably listening**.
3. The end with a large, temporary-looking port **probably started** the connection.
4. State what record would confirm it.

| Port range | Usual description | What it hints |
| --- | --- | --- |
| 0 to 1023 | "well-known" ports | Long-standing services, such as 22 (SSH) and 443 (secure web, called HTTPS). Likely the listening end. |
| 1024 to 49151 | "registered" ports | Many services, such as 3306 (MySQL database), 5432 (PostgreSQL database), and 8080 (a second choice for web). |
| 32768 to 60999 | Linux's default temporary range | Often the client's end. Other systems use different ranges. |

The last two ranges overlap. This is one reason the rule gives a likely answer and not a proof.

### First-Principles Mechanism & Misconceptions

#### Why it works this way

- **Why ports exist:** one host runs many processes, often behind one address. The address gets data to the host, and the port lets the operating system hand it to the right process.
- **Why the server's port is fixed:** the client must know where to call *before* any contact happens.
- **Why the client's port is temporary:** nobody has to find the client in advance. The server learns the client's port from the opening call.
- **Why both ends matter:** one server port can carry thousands of connections at once. Each has a different client address, client port, or both.

#### Worked Example: three records from one night

```text
R1 time=02:10:58Z host=web01 event=accept  pid=880  local=10.0.4.12:443   remote=203.0.113.50:51544
R2 time=02:11:07Z host=web01 event=process pid=2207 ppid=880 uid=33 command="sh"
R3 time=02:11:09Z host=web01 event=connect pid=2207 local=10.0.4.12:48822 remote=198.51.100.23:4444
```

All times are UTC on 2026-03-14. `event=connect` means this host made the call. `sh` is a **shell**, a program that runs commands given to it.

**Step 1. Read R1.** `web01` accepted a call on port 443.  
*Why:* `accept` directly records that `web01` was waiting. So `203.0.113.50` started this connection.

**Step 2. Read R2.** Process 880, the web server, is the parent of a new shell running as UID 33, which is not root.  
*Why it stands out:* a web server's normal job is serving pages. Starting a shell is worth explaining, although some websites do it on purpose.

**Step 3. Read R3.** The shell, PID 2207, made a call *out* from temporary port 48822 to port 4444.  
*Why:* `connect` shows that `web01` is now the **client**. A machine that is a server in one connection can be a client in another.

**Step 4. State the limits.** Port 4444 is not one of the familiar service numbers. Something at `198.51.100.23` answered or was expected to answer there, but R3 does not say what, or even whether the call succeeded.

```mermaid
flowchart LR
    A["203.0.113.50:51544"] -->|"R1: called"| B["PID 880, web server<br/>10.0.4.12:443"]
    B -->|"R2: is parent of"| C["PID 2207, shell<br/>UID 33"]
    C -->|"R3: called"| D["198.51.100.23:4444"]
```

[Inference] One possible explanation is that the caller in R1 tricked the web server into starting a shell that then dialed out to receive commands. This pattern is called a **reverse shell**. These three records make it worth investigating but do not prove it. They do not show that R1's request caused R2, or what travelled over R3.

#### Faded Example

```text
F1 time=03:40:00Z host=db01 event=listen pid=612 local=10.0.4.20:5432
F2 time=03:41:12Z host=db01 event=accept pid=612 local=10.0.4.20:5432 remote=10.0.4.12:39210
```

Step 1 is done for you: F1 shows that process 612 on `db01` was waiting on port 5432 before any caller arrived.

> [!question] Complete steps 2 to 4  
> Which host started the connection? What service was probably listening? What one extra fact would confirm the service?

> [!check]- Answer & Why  
> **Step 2:** `10.0.4.12` started it, because `db01` *accepted* the call. The port 39210 also fits a temporary client port.
>
> **Step 3:** The service is probably a PostgreSQL database, because 5432 is its usual port.
>
> **Step 4:** Find which program process 612 is running. The port number alone is only a convention, while the process record shows what was actually there.
>
> The address `10.0.4.12` belonged to `web01` in the earlier records. A web server calling a database is often normal, but confirm that `web01` still held that address at 03:41.

#### Misconception 1: "An IP address identifies one person or machine for good"

> [!question] Predict  
> `10.0.4.55` appears in a log on Monday and again on Tuesday. Is it the same laptop?

> [!check]- Answer & Why  
> **Refute:** You cannot tell from the address. Many networks lend addresses for a limited time, using a service called DHCP (Dynamic Host Configuration Protocol). Its records might show:
>
> 
>
```text
time=2026-03-16T08:01:00Z event=lease address=10.0.4.55 hostname=laptop-ana
time=2026-03-17T08:15:00Z event=lease address=10.0.4.55 hostname=laptop-ben
```
>
> **Repair:** An address names a **place on a network at a particular time**. Always keep the timestamp with it, and check who held it then.

The same problem appears in other forms:

- **Many machines, one address.** Addresses starting `10.`, `192.168.`, or `172.16.` through `172.31.` are *private*: they are used inside local networks and reused all over the world. A router (the device linking a local network to the internet) often makes many private machines appear as **one shared public address**. This is network address translation (NAT), and it can change the port numbers too.
- **One machine, changing addresses.** A rented cloud machine may get a new public address after being stopped and restarted.
- **A stand-in.** The address you see may belong to a relay that passes traffic along for someone else.

This is why a saved list of "bad addresses" goes stale. An attacker can move to a new address, and the old one can pass to an innocent user.

#### Misconception 2: "The port number tells you the protocol"

A **protocol** is an agreed set of rules for a conversation. SSH and HTTPS are two examples.

> [!question] Predict  
> A connection goes to port 443. Is it definitely secure web traffic?

> [!check]- Answer & Why  
> **Refute:** No. Consider this record:
>
> 
>
```text
host=vps9 event=listen pid=71 program=sshd local=203.0.113.77:443
```
>
> `sshd` is the program that serves SSH logins. It can be set to listen on 443. Calls to that port would then carry SSH and not web pages.
>
> **Repair:** A port number is a **convention**, meaning a shared habit that nothing about the number itself enforces. Say "probably HTTPS" until you have better evidence, such as the name of the listening program or an inspection of how the conversation opens.
>
> This matters for defense: an attacker may use port 443 so that traffic looks ordinary. Encryption (scrambling so that only the two ends can read the contents) can hide what is said, even when you know who connected to whom.

#### Boundary conditions

- **"Source" may not mean "starter."** Some logs record single messages. In a reply, the *source* is the server. Check whether a record describes one message or a whole connection.
- **Starting is not the same as sending the data.** Once connected, data can flow both ways. A client can upload a large file.
- **Not everything is a connection.** This rule was built on TCP (Transmission Control Protocol), which sets up a connection before exchanging data. Another method, UDP (User Datagram Protocol), sends messages with no connection setup.
- **Some listeners are local only.** A service listening on `127.0.0.1`, an address meaning "this same machine," cannot be called directly from another host.
- **Clients can choose their ports.** A program may deliberately call from an unusual port number, including a well-known one.

### Contrasting Cases

| Case | What you see | Best reading | Why |
| --- | --- | --- | --- |
| A. Ordinary visit | `10.0.4.31:52344` and `10.0.4.12:443` | `.31` probably called a web service on `.12` | One temporary port, one well-known port |
| B. Server as client | `10.0.4.12:48900` and `198.51.100.40:443` | `web01` probably called out | A server's role is set per connection |
| C. Two calls at once | `10.0.4.31:52344` and `10.0.4.31:52345`, both to `10.0.4.12:443` | Two separate connections to one service | The client ports differ |
| D. Ports do not decide | `10.0.4.31:50001` and `10.0.4.88:50002` | Unknown who started | Both look temporary, so you need a `connect`, `accept`, or `listen` record |
| **Non-example** | `event=listen local=10.0.4.12:443`, with no remote end | A waiting service, **not a connection** | Nobody has called yet |

Compare A with B: the port 443 is in both, but `10.0.4.12` changes role. Compare A with D: without a recognizable service number, the port shortcut stops working.

### Exit Check (Unassisted Production)

Answer each from memory before opening it.

> [!question] 1. Mechanism recall  
> Why does a service keep the same port, while a client usually gets a different one for each connection?

> [!check]- Answer & Why  
> Callers must know the service's port **before** making contact, so it has to be predictable. Nobody needs to find the client in advance, because the server learns its port from the opening call. A fresh client port also keeps simultaneous connections to the same service apart.

> [!question] 2. Discrimination  
> A log of **single messages** shows:
>
> `source=198.51.100.9:443 destination=10.0.4.31:50112`
>
> Who probably started the connection?

> [!check]- Answer & Why  
> `10.0.4.31` probably did. This message comes *from* port 443, so it is likely a reply from the server. "Source" tells you who sent this one message, not who made the first call. A `connect` record on `10.0.4.31` would confirm it.

> [!question] 3. Novel transfer
>
> 
>
```text
time=04:00:00Z host=db01 event=listen pid=990 program=sshd local=10.0.4.20:8080
time=04:00:40Z host=db01 event=accept pid=990 local=10.0.4.20:8080 remote=10.0.4.31:60412
```
>
> Who started the connection, and what was listening? A teammate says, "Port 8080, so it is web traffic. And `10.0.4.31` is Ana's laptop." Assess both claims.

> [!check]- Answer & Why  
> `10.0.4.31` started it, because `db01` accepted the call. The listener was `sshd`, the SSH login service.
>
> **Web traffic:** not supported. The program name is stronger evidence than the habit linking 8080 to web services. An SSH service on an unusual port is worth asking about.
>
> **Ana's laptop:** not established. These records contain no owner. You would need to know which machine held that address at 04:00, and even then a machine is not proof of which person used it.

> [!question] 4. Spiral link: processes plus connections  
> All records are from `db01`, and all processes are still running at the time of the connection.
>
> 
>
```text
pid=540  ppid=1    uid=0 command="cron"
pid=4101 ppid=540  uid=0 command="backup.sh"
pid=4102 ppid=4101 uid=0 command="curl"
event=connect pid=4102 local=10.0.4.20:41876 remote=203.0.113.200:443
```
>
> `cron` runs commands on a schedule, and `curl` sends or fetches data, often over the web. Which process made the call, what led to it, and what remains unknown?

> [!check]- Answer & Why  
> `curl` (PID 4102) made the call. Following parent IDs gives `cron` → `backup.sh` → `curl`, all running as root. `db01` is the client, and the far end was probably an HTTPS service.
>
> **Unknown:** whether this is a real backup or a script someone has altered to send data away, what data moved, and who controls the remote address. The name `backup.sh` is only a name. Useful next evidence includes the script's contents, its change history, and whether this destination is expected.

### Retention Anchors

**Primitives**

- **IP address:** where on a network to deliver, at a given time.
- **Port:** which program's traffic on that host.
- **Listening service:** a process waiting for callers on a port.
- **Socket:** one `address:port` end. A connection joins two.

**Causal edges**

- Callers must find the service first → the service uses a predictable port.
- Nobody must find the client first → the client usually gets a temporary port.
- Known service port on one end + temporary port on the other → **probably** listener and caller.
- A direct `listen`, `accept`, or `connect` record → stronger evidence than port numbers.
- A connection has a process behind it → follow its PID and parents to learn what led to the call.

**Refuted misconceptions**

- ~~An address is a permanent identity.~~ Addresses are lent, shared, changed, and relayed.
- ~~A port guarantees a protocol.~~ A port is a convention that a program can ignore.
