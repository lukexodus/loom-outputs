## Addresses, Ports, and API Requests

### Advance Organizer

In [ch00.it01] you saw that a **process** is a running program, and that it asks the **kernel** (the core of the operating system) to act for it through **system calls**.

This unit adds the next piece: how one process asks *another* process to do something. Later units on isolation, permission policies, and build pipelines all depend on reading such requests correctly.

**Your target skill:** given one line from a log (a program's running record of events), name **who initiated** the request, **what received** it, and **which operation** was asked for.

> [!question] Entry Prediction  
> A program on a rented cloud computer accepts requests only at `127.0.0.1`, an address that means "this same computer". Can someone on the other side of the internet ever cause it to do something?
>
> - (a) No, never.
> - (b) Only if they can type commands on that computer.
> - (c) Yes, possibly, even without typing any commands there.
>
> Commit to one answer and a one-sentence reason before reading on.

> [!check]- Answer & Why  
> **(c).** The outsider cannot connect to that address directly. But another program on the same computer may accept requests from outside and then send its own requests to `127.0.0.1`. If the outsider can influence what it sends, the local program ends up acting on the outsider's wishes. You will trace this below.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: one computer, two waiting programs

A small shop rents one computer. Two programs on it wait for requests:

- `shopfront` serves customers.
- `admin-api` manages the shop's user list and is meant for staff only.

Their settings file might look like this (an illustrative format, built from the lists and key-value maps you know):

```yaml
services:
  - name: shopfront
    listen: 0.0.0.0:8080
  - name: admin-api
    listen: 127.0.0.1:9000
```

Each `listen` value has two parts, separated by a colon.

- An **IP address** is a number that says *where on a network* data should go. A network is a set of computers that can pass data to one another. The common form is four numbers from 0 to 255, such as `198.51.100.10`.
- A **port** is a number from 1 to 65535 that says *which waiting program* at that address should get the data.

Think of a street address and an apartment number. The address finds the building, and the apartment number finds the door.

This computer has three addresses:

| Address | Kind | Who can send to it directly |
| --- | --- | --- |
| `127.0.0.1` | **loopback** (also called `localhost`) | only programs on this same computer |
| `10.0.0.5` | **private** | computers on the shop's internal network, and this one |
| `198.51.100.10` | **public** | computers across the internet, unless something in between blocks them |

The special value `0.0.0.0` in a `listen` setting means "accept on **every** address this computer has". (The `198.51.100.x`, `203.0.113.x`, and `192.0.2.x` addresses in this unit are reserved for examples. Treat them as public.)

#### Concrete: asking the kernel who is waiting

The command `ss -ltnp` lists programs that are waiting for connections. `sudo` runs it as root so that every program's name is shown. The output is trimmed here:

```text
$ sudo ss -ltnp
State    Local Address:Port    Process
LISTEN   0.0.0.0:8080          users:(("shopfront",pid=812))
LISTEN   127.0.0.1:9000        users:(("admin-api",pid=930))
```

`LISTEN` means the process has asked the kernel: "hand me whatever arrives here."

#### Representational: client, server, request, response

The waiting program is the **server**. The program that starts the conversation is the **client**. These are **roles in one conversation**, not kinds of computer.

An **API** (application programming interface) is the menu of operations a server offers to other programs. A client sends an **API request** that picks one item, and the server sends back an **API response**.

Many APIs use **HTTP**, a standard text format for these messages. An HTTP request names:

- a **method**, the verb, such as `GET` (fetch), `POST` (submit), or `DELETE` (remove)
- a **path**, the thing acted on, such as `/orders/1042`

The response carries a **status code**: `200` means it worked, `404` means nothing was found at that path, and `500` means the server failed. It may also carry data.

#### Worked Example: reading a log line

This is a simplified log format. Real programs arrange the fields differently.

```text
time=09:12:07 client=203.0.113.25:51844 server=198.51.100.10:8080 request="GET /orders/1042" status=200
```

| Step | Question | Reading | Why |
| --- | --- | --- | --- |
| 1 | Who initiated? | `203.0.113.25`, using port `51844` | The client speaks first. Its kernel usually picks a temporary port so the reply can find its way back. |
| 2 | What received? | `198.51.100.10:8080`, which is `shopfront` | The `ss` listing shows that process 812 holds port 8080. This assumes the listing still matches what was running at 09:12. |
| 3 | Which operation? | Fetch order 1042 | Method `GET` plus path `/orders/1042`. |
| 4 | Outcome? | The server reports success | Status `200`. |

The line does **not** say which person was at the keyboard. It records the address the connection came from.

#### Faded Example: you finish it

```text
time=09:13:40 client=10.0.0.7:38110 server=10.0.0.5:8080 request="DELETE /orders/1042" status=200
```

> [!question] Complete steps 2 to 4  
> **Step 1 (given):** The initiator is `10.0.0.7`, a computer with a private address, using temporary port `38110`.  
> **Step 2:** What received it?  
> **Step 3:** Which operation was asked for?  
> **Step 4:** What was the outcome?

> [!check]- Answer & Why  
> **Step 2:** `shopfront`. It listens on `0.0.0.0:8080`, which includes `10.0.0.5:8080`.  
> **Step 3:** Remove order 1042. The method gives the action and the path gives the target.  
> **Step 4:** The server reports success.  
> A private source address tells you which network the connection plausibly came from. It does not tell you the request was wanted.

#### Abstract: the rule

> **A client sends a request to an address and port. The kernel there hands it to the process listening on that address and port. That process carries out the operation and sends back a response.**

To read any request, ask: **from where → to which listener → to do what?**

### First-Principles Mechanism & Misconceptions

#### Why the port reaches one particular process

This builds directly on system calls:

1. The server calls `socket` to create a communication endpoint.
2. It calls `bind` to claim an address and port, then `listen` to start waiting.
3. It calls `accept` to take the next incoming connection.
4. The client calls `socket`, then `connect` with the destination address and port.
5. Both sides send and receive bytes through the kernel.

The kernel delivers by matching the destination address and port against its record of listeners. If nothing matches, the connection is **refused**. This describes **TCP**, the most common set of rules for a two-way connection.

**Boundary conditions:**

- By default, Linux lets only root (UID 0), or a specially privileged program, claim ports below 1024.
- Listening on `0.0.0.0` does not guarantee that the internet can reach you. A **firewall** (a filter that drops some traffic) may stand in the way.
- A method name is a convention. A badly written server can delete data in response to a `GET`.
- The method and path are text the client chose. Read them as what was *asked*, not as proof of the sender's intent.

#### Misconception 1: "Only separate computers can send requests to a server"

> [!question] Predict  
> You are on the shop's computer and run `curl http://127.0.0.1:9000/users`. (`curl` is a command that sends one request and prints the response.) Is there a client and a server here?

> [!check]- Answer & Why  
> **Yes.** The `curl` process is the client and the `admin-api` process is the server.

**Refute.** The server's log records an ordinary request:

```text
time=09:14:10 client=127.0.0.1:40150 server=127.0.0.1:9000 request="GET /users" status=200
```

**Repair.** Client and server are **processes** playing roles. They may sit on different continents or on one computer.

#### Misconception 2: "A service on a private or local address is unreachable to attackers"

`shopfront` has a preview feature: give it a web address, and it fetches that page and shows you the result. A web address like `http://127.0.0.1:9000/users` spells out an address, a port, and a path.

> [!question] Predict  
> An outsider sends `shopfront` the request `GET /preview?url=http://127.0.0.1:9000/users`. (The part after `?` is extra input for the operation.) Assume `shopfront` fetches whatever it is given. What will `admin-api` log as the client?

> [!check]- Answer & Why  
> **`127.0.0.1`.** The connection to `admin-api` is opened by `shopfront`, which is on the same computer. The outsider's address never reaches `admin-api` through this connection.

**Refute.** Follow the two conversations:

```mermaid
sequenceDiagram
    participant O as Outsider<br/>203.0.113.25
    participant S as shopfront, PID 812<br/>listens 0.0.0.0:8080
    participant A as admin-api, PID 930<br/>listens 127.0.0.1:9000
    O->>S: GET /preview?url=http://127.0.0.1:9000/users
    Note over S,A: Both processes are on the same computer
    S->>A: GET /users
    A-->>S: 200 and the user list
    S-->>O: 200 and the user list
```

The two logs show it:

```text
shopfront:  time=09:15:02 client=203.0.113.25:52990 server=198.51.100.10:8080 request="GET /preview?url=http://127.0.0.1:9000/users" status=200
admin-api:  time=09:15:02 client=127.0.0.1:40222 server=127.0.0.1:9000 request="GET /users" status=200
```

**Repair.** A local or private address limits **who can connect directly**. It does not limit **who can cause a request to be sent**. `shopfront` acted as a server in the first conversation and as a client in the second. It relayed the outsider's choice.

If the outsider had tried `127.0.0.1:9000` from their own computer, they would have reached their *own* computer. The relay is what makes the difference.

So a log's `client=` field names the **immediate** sender. The original cause may be further back. Matching times across two logs are a strong clue, though not proof on their own.

### Contrasting Cases

| Case | From | To | Operation | What to notice |
| --- | --- | --- | --- | --- |
| A: customer browsing | `203.0.113.25` | `198.51.100.10:8080` (`shopfront`) | `GET /orders/1042` | Separate computers, public address |
| B: staff command on the machine | `127.0.0.1` (`curl`) | `127.0.0.1:9000` (`admin-api`) | `GET /users` | One computer, still client and server |
| C: internal reporting computer | `10.0.0.7` | `10.0.0.5:8080` (`shopfront`) | `GET /orders` | Private network, same request structure |
| **Non-example:** a process reads a file | a process | the kernel | `read` system call | A request for service, but no address, port, or listening server process |

The non-example matters. A system call goes from a process to the **kernel**. An API request in this unit goes from one **process to another**, and both use system calls to send and receive it.

### Exit Check (Unassisted Production)

Answer each one from memory before opening it.

> [!question] 1. Mechanism recall  
> A request is sent to `10.0.0.5:8080`. Explain how it ends up at one specific process.

> [!check]- Answer & Why  
> The IP address gets the data to the computer that has `10.0.0.5`. That computer's kernel looks for a process that claimed this port, on that address or on `0.0.0.0`, using `bind` and `listen`. It hands the connection to that process when it calls `accept`. If no listener matches, the connection is refused. The port matters because one address can host many waiting programs.

> [!question] 2. Discrimination  
> Which of these listeners can another computer on the private network (`10.0.0.7`) connect to **directly**, assuming nothing blocks traffic?  
> (a) `0.0.0.0:9100` (b) `127.0.0.1:9101` (c) `10.0.0.5:9102`

> [!check]- Answer & Why  
> **(a) and (c).** `0.0.0.0` accepts on every address, including `10.0.0.5`. (c) names that private address. (b) accepts only loopback connections, which cannot come directly from another computer. It could still be reached **indirectly** if some local program relays requests to it.

> [!question] 3. Novel transfer  
> A different system produces these two lines. For the second line, name the immediate initiator, the receiver, and the operation. Then judge the claim "Only our own computer can trigger a job restart."
>
> 
>
```text
reports:      time=14:02:11 client=192.0.2.77:60114 server=198.51.100.20:7000 request="POST /import?from=http://127.0.0.1:7070/restart-jobs" status=200
maintenance:  time=14:02:11 client=127.0.0.1:33518 server=127.0.0.1:7070 request="GET /restart-jobs" status=200
```

> [!check]- Answer & Why  
> **Immediate initiator:** a process on the same computer, at `127.0.0.1` port `33518`. The time and matching address in the first line point to the reports program.  
> **Receiver:** the process listening on `127.0.0.1:7070`, the maintenance service.  
> **Operation:** restart jobs. It uses `GET`, which shows that a method named for fetching can still change things.  
> **The claim:** misleading. The connection did come from the same computer, but the evidence strongly suggests that `192.0.2.77` caused it by supplying the address to import from.

> [!question] 4. Spiral link to processes and user IDs  
> `/proc/930/status` shows that `admin-api` runs with user ID `0`. An outsider's request is relayed to it, and it opens a file while handling the request. Whose user ID does the kernel check for that file access?

> [!check]- Answer & Why  
> **The user ID of `admin-api`: 0 (root).** The server process makes the `open` system call, so the kernel checks that process. The outsider is not running a process here, and the request does not bring a user ID that replaces the server's. This is why it matters both **who can cause a request** and **what the receiving process is able to do**.

The next unit asks the question these logs leave open: how can a server tell who is really behind a request, and what that requester should be allowed to do?

### Retention Anchors

**Primitives**

- **IP address:** where on a network
- **Port:** which listener at that address
- **Client / server:** the process that starts / the process that waits
- **API request / response:** the operation asked for / the result sent back

**Causal edges**

- `bind` + `listen` → the kernel knows which process gets arriving connections
- Listen address → determines which destinations are accepted
- Server receives a request → the server's own process does the work, under its own user ID
- A server that also sends requests → can relay an outsider's choice inward

**Refuted misconceptions**

- ✗ "Local or private means attackers cannot reach it." ✓ It limits direct connections, not relayed ones.
- ✗ "Requests need two computers." ✓ They need a client process and a server process.

**The reading habit:** from where → to which listener → to do what? Then ask whether something else caused it.
