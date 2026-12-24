## Addresses, Routes, and Listening Sockets

### Advance Organizer

**Where you are.** This is part of the networking floor. Containers, cloud machines, and model servers all depend on the rules in this unit.

**What you bring.**

- From *File Descriptors, Pipes, and /proc*: a process reads and writes through numbered handles called file descriptors, and `/proc/<PID>/fd` shows which ones it holds.
- From arithmetic: a ratio compares a part with a whole, so 64 addresses out of 256 is 25%.

**The problem this solves.** You start a program, it is clearly running, and nothing else can connect to it. To find out why, you need to answer two questions:

1. Where does the data go?
2. Is anything waiting for it when it arrives?

**Four words first.**

| Word | Meaning here |
| --- | --- |
| **Packet** | A small chunk of data labelled with where it came from and where it is going |
| **Server** | A program that waits for others to connect to it |
| **Client** | A program that starts the connection |
| **Connect** | To open a two-way channel between a client and a server (the next unit shows how) |

> [!question] Entry Prediction  
> Machine **A** has the address `192.168.1.20`. Machine **B**, on the same home or office network, has `192.168.1.30`.
>
> A server on A waits at address `127.0.0.1`, port `8000`. (A *port* is a number that picks out one program on a machine.)
>
> Which of these connect? Write down yes or no, plus one reason, for each.
>
> 1. A client on A connects to `127.0.0.1:8000`
> 2. A client on A connects to `192.168.1.20:8000`
> 3. A client on B connects to `192.168.1.20:8000`
> 4. A client on B connects to `127.0.0.1:8000`

> [!check]- Answer & Why
>
> 1. **Yes.** The address and port match exactly what the server is waiting on.
> 2. **No.** Both programs are on A, but the server asked only for `127.0.0.1`. `192.168.1.20` is a different address, even though it belongs to the same machine.
> 3. **No.** The packet reaches A, but nothing on A is waiting at `192.168.1.20:8000`.
> 4. **No, it never reaches A.** `127.0.0.1` always means "this same machine", so B is talking to itself.
>
> If you missed number 2, that is the key idea of this unit: a server waits on **addresses**, not on "the machine".

---

### Concrete-to-Abstract Model

#### Step 1: A machine has interfaces, and interfaces have addresses

A **network interface** is a connection point through which the kernel sends and receives packets. It may be physical (a network card, Wi-Fi) or exist only in software.

An **IP address** is a number assigned to an interface so that packets can be aimed at it. This unit uses the common version, **IPv4**.

On Machine A, this command shows both:

```bash
ip -4 -br addr
```

(`-4` means IPv4 only, and `-br` means brief output.)

```text
lo      UNKNOWN   127.0.0.1/8
eth0    UP        192.168.1.20/24
eth1    UP        10.8.0.5/24
```

| Interface | What it is | Who can use it |
| --- | --- | --- |
| `lo` | The **loopback** interface: software only, and packets sent into it come straight back | Only this machine |
| `eth0` | A network connection, here to the office network | This machine and others reachable through that network |
| `eth1` | A second connection, here to a separate database network | This machine and others reachable through that network |

The columns are name, state, and address. `UNKNOWN` is normal for `lo`. Your lab VM's names and numbers will differ (for example `enp0s3`).

This one machine has **three** IPv4 addresses.

#### Step 2: The `/24` says which addresses are neighbors

An IPv4 address is 32 **bits** (each bit is a 0 or a 1). It is written as four numbers separated by dots. Each number stands for 8 bits, so it ranges from 0 to 255.

```text
  192     .    168     .     1      .    20
11000000     10101000     00000001     00010100
|<-------- first 24 bits (shared) ---->|<- 8 free ->|
```

In `192.168.1.20/24`, the `/24` means that the first 24 bits name the group, and the remaining bits pick a member. Such a group is a **subnet**, and this `/number` notation is called **CIDR**.

Each free bit doubles the number of possible addresses, so a `/n` block holds $2^{32-n}$ addresses.

| Prefix | Free bits | Addresses | Example range |
| --- | --- | --- | --- |
| `/32` | 0 | 1 | exactly one address |
| `/26` | 6 | 64 | `192.168.1.0` to `192.168.1.63` |
| `/24` | 8 | 256 | `192.168.1.0` to `192.168.1.255` |
| `/16` | 16 | 65,536 | `192.168.0.0` to `192.168.255.255` |
| `/0` | 32 | all of them | every IPv4 address |

A bigger number after the slash means a **smaller, more specific** block.

**Splitting inside the last number.** A `/26` holds 64 addresses, so its blocks start at 0, 64, 128, and 192. The address `192.168.1.200` falls in the block starting at 192. It is therefore *not* in `192.168.1.128/26`, which ends at 191.

In an ordinary subnet, the first and last addresses of the block are reserved and not given to machines.

#### Step 3: The routing table chooses the way out

A **route** is a rule that says "for destinations in this block, send the packet this way." The collection of rules is the **routing table**.

```bash
ip route
```

```text
default via 192.168.1.1 dev eth0
10.8.0.0/24 dev eth1 proto kernel scope link src 10.8.0.5
192.168.1.0/24 dev eth0 proto kernel scope link src 192.168.1.20
```

| Piece | Meaning |
| --- | --- |
| `10.8.0.0/24` | The destination block this rule covers |
| `dev eth1` | Send through this interface |
| `scope link` | Those destinations are directly reachable, with no middleman |
| `src 10.8.0.5` | Use this as the sender's address |
| `proto kernel` | The kernel added this rule itself when the address was assigned |
| `via 192.168.1.1` | Hand the packet to this **gateway**, a neighboring device that forwards it onward |
| `default` | Shorthand for `0.0.0.0/0`, which matches everything |

**The rule for choosing:** among all routes whose block contains the destination, the one with the **longest prefix** (largest `/n`) wins. This is called *longest prefix match*.

**One check comes before this table.** If the destination is one of the machine's *own* addresses, the packet never leaves. The kernel delivers it internally through `lo`. (The kernel keeps these self-addresses in a separate table that plain `ip route` does not show.)

#### Step 4: A listening socket waits at an address and port

A **socket** is a kernel object that a program uses to communicate over a network. The program holds it through a **file descriptor**, just like an open file or a pipe.

A **listening socket** is one that waits for clients. It is registered with two things:

- a **bind address**: which of the machine's addresses it accepts
- a **port**: a number from 0 to 65535 that separates one service from another

"To bind" means to claim that address and port. By default, only root may claim ports below 1024.

There are three kinds of bind address to know:

| Bind address | Name | Accepts connections addressed to |
| --- | --- | --- |
| `127.0.0.1` | **Loopback** binding | `127.0.0.1` only, so clients on this machine only |
| `192.168.1.20` | Specific-address binding | that one address only |
| `0.0.0.0` | **All-interface** binding | every IPv4 address this machine has |

`0.0.0.0` as a bind address means "any of my addresses." It is not an address that another machine can use to find you.

#### The whole path (diagram)

```mermaid
flowchart TD
    A["Client names a destination: address and port"] --> B{"Is the address one of<br/>this machine's own?"}
    B -- "Yes" --> C["Delivered inside the machine via lo"]
    B -- "No" --> D{"Does any route<br/>contain the address?"}
    D -- "No" --> E["Fails at the sender:<br/>Network is unreachable"]
    D -- "Yes, longest prefix wins" --> F["Sent out that interface,<br/>directly or through a gateway"]
    F --> G["Arrives at the machine<br/>that owns the address"]
    C --> H{"Listening socket with this port AND<br/>this address or 0.0.0.0?"}
    G --> H
    H -- "Yes" --> I["Connection accepted"]
    H -- "No" --> J["Connection refused"]
```

**Invariant (the rule that stays true):** routing decides which machine and interface the packet goes to. The listening socket decides whether anyone there accepts it. Both must succeed.

The diagram assumes that nothing along the way is deliberately blocking packets.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked Example 1: Where does the packet go?

Use Machine A's routing table from Step 3.

| Destination | Matching routes | Winner and action | Why |
| --- | --- | --- | --- |
| `192.168.1.30` | `192.168.1.0/24`, `default` | Directly out `eth0` | `/24` is more specific than `/0` |
| `10.8.0.9` | `10.8.0.0/24`, `default` | Directly out `eth1` | It is a neighbor on the database network |
| `10.8.1.9` | `default` only | To gateway `192.168.1.1` via `eth0` | The third number is 1, so it is **outside** `10.8.0.0/24` |
| `203.0.113.7` | `default` only | To gateway `192.168.1.1` via `eth0` | No narrower rule covers it |
| `192.168.1.20` | (own address) | Stays inside, via `lo` | The self-address check comes first |

On a real machine you can ask the kernel for its decision without sending anything:

```bash
ip route get 10.8.1.9
```

#### Worked Example 2: Is anyone listening? (run this in your lab VM)

The tool `nc` (netcat) can act as a very simple server or client. If it is missing, install it with `sudo apt install netcat-openbsd`.

First find your VM's non-loopback address with `ip -4 -br addr`. Below, replace `192.168.1.20` with yours.

**1. Start a loopback server in terminal 1.** `-l` means listen, and `-k` means keep listening after a client leaves.

```bash
nc -lk 127.0.0.1 8000
```

**2. Inspect it from terminal 2.**

```bash
ss -ltnp
```

`ss` shows sockets. The flags mean: `-l` listening only, `-t` the connection-style sockets used in this unit, `-n` show numbers, `-p` show the owning process.

```text
State   Recv-Q  Send-Q  Local Address:Port  Peer Address:Port  Process
LISTEN  0       1       127.0.0.1:8000      0.0.0.0:*          users:(("nc",pid=2314,fd=3))
```

Read **Local Address:Port**, which is the bind address and port. `Peer Address` shows `0.0.0.0:*` because no particular client is attached to a listening socket. Ignore the two queue columns for now.

**3. Connect the line to what you know.** `pid=2314,fd=3` says that process 2314 holds this socket as descriptor 3. Confirm it, using your own PID:

```bash
ls -l /proc/2314/fd
```

You will see `3` pointing to something like `socket:[31582]`. Descriptors 0, 1, and 2 are still input, output, and errors.

**4. Test both addresses.** `-z` means "just check whether it connects," and `-v` means report the result. `echo $?` prints the exit status.

```bash
nc -vz 127.0.0.1 8000; echo $?
nc -vz 192.168.1.20 8000; echo $?
```

Shortened output:

```text
Connection to 127.0.0.1 8000 port ... succeeded!
0
nc: connect to 192.168.1.20 port 8000 ... failed: Connection refused
1
```

**Why:** the second attempt reached the right machine, but no listening socket matched `192.168.1.20:8000`.

**5. Change one thing.** Press Ctrl+C in terminal 1, then run:

```bash
nc -lk 0.0.0.0 8000
```

Repeat step 4. Both now print exit status `0`, because `0.0.0.0` matches every address the VM has. Stop the server when you finish, since other machines that can reach your VM could also connect to it.

When the process ends, the kernel closes its descriptors, and the line disappears from `ss`.

#### Faded Practice

> [!question] Complete the missing steps  
> Machine **C** has `lo` and `eth0 172.16.4.70/26`. Its default route is `via 172.16.4.65`. A server on C is bound to `172.16.4.70`, port `9000`.
>
> **Step 1 (done for you).** A `/26` holds 64 addresses. The number 70 falls in the block 64 to 127, so C's subnet is `172.16.4.64/26`.
>
> **Step 2.** How does C send to `172.16.4.100`? ______
>
> **Step 3.** How does C send to `172.16.4.130`? ______
>
> **Step 4.** Accepted or refused?
>
> - a) A client on C connects to `127.0.0.1:9000`: ______
> - b) A client on C connects to `172.16.4.70:9000`: ______
> - c) A neighbor at `172.16.4.100` connects to `172.16.4.70:9000`: ______

> [!check]- Answer & Why  
> **Step 2:** Directly out `eth0`. The number 100 is between 64 and 127, so it is inside the subnet.
>
> **Step 3:** To the gateway `172.16.4.65`. The number 130 is in the next block (128 to 191), so only the default route matches. Looking at the first three numbers alone would mislead you here.
>
> **Step 4a:** Refused. The server claimed only `172.16.4.70`, not loopback.
>
> **Step 4b:** Accepted. The packet travels internally through `lo`, but its **destination address** is still `172.16.4.70`, which matches. Matching depends on the destination address, not on which interface carried the packet.
>
> **Step 4c:** Accepted. The neighbor can reach C directly, and the address and port both match.

#### Misconception Repair

**Misconception 1: "A server on `127.0.0.1` is reachable from other machines, because it is running and the port is open."**

- **Why it is tempting:** your own test succeeds, and `ss` says `LISTEN`.
- **What is wrong:** `LISTEN` applies only to the address shown next to it. Every machine has its own `127.0.0.1`, and packets sent there stay on the sender.
- **Repair:** read the whole `Local Address:Port` entry, not just the port. A successful test from the same machine through loopback says nothing about access from outside.

**Misconception 2: "A machine has exactly one IP address."**

- **Why it is tempting:** people often speak of "the server's IP."
- **What is wrong:** addresses are assigned to interfaces. Machine A has `127.0.0.1`, `192.168.1.20`, and `10.8.0.5`, and a single interface can also hold several.
- **Repair:** ask "which of its addresses, and reachable from where?"

#### When this model needs more

| Situation | What changes |
| --- | --- |
| A **firewall** (a kernel or network filter) blocks packets | A matching socket may exist and the client still fails, often with no answer at all |
| Another program on A accepts outside connections and passes the data to `127.0.0.1` | The loopback server becomes reachable *indirectly*, through that relay |
| Replies | They follow the **other** machine's routing table, so a route there does not guarantee a route back |
| Private blocks `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16` | The public internet does not route to them directly |
| IPv6 | It has its own addresses: `::1` is loopback and `[::]` is the all-addresses bind |
| Specific-address binding | It filters by destination address, not arrival interface, so it is not a substitute for a firewall |

---

### Exit Check (Production & Transfer)

Work without looking back. Write your answers before opening the keys.

> [!question] 1. Causal explanation  
> A colleague says: "My server works. I connected to `127.0.0.1:8000` on the machine itself. So the failure from my laptop must be a routing problem."
>
> Explain why this conclusion does not follow, and name the one command you would run first on the server.

> [!check]- Answer & Why  
> The local test used loopback, which proves only that something accepts connections addressed to `127.0.0.1:8000`. It says nothing about the server's other addresses.
>
> Run `ss -ltn` (or `ss -ltnp`) and read the local address. If it shows `127.0.0.1:8000`, routing is not the first problem: even a perfectly delivered packet would be refused. If it shows `0.0.0.0:8000` or the address the laptop is using, then investigate routes and filtering.

> [!question] 2. New situation  
> Machine **D** reports:
>
> 
>
```text
lo      UNKNOWN   127.0.0.1/8
ens3    UP        203.0.113.10/24     (stands in for a public address)
ens4    UP        10.20.0.4/24        (private team network)
```
>
> 
>
```text
default via 203.0.113.1 dev ens3
10.20.0.0/16 via 10.20.0.1 dev ens4
10.20.0.0/24 dev ens4 proto kernel scope link src 10.20.0.4
203.0.113.0/24 dev ens3 proto kernel scope link src 203.0.113.10
```
>
> **a)** How does D send to each of `10.20.0.9`, `10.20.7.9`, and `10.21.0.9`?
>
> **b)** A service on D is bound to `127.0.0.1:6000`. A teammate's machine at `10.20.0.9` needs to use it, and it should not be offered on the public address. Which bind address do you choose? Using `nc` as a stand-in for the service, write the start command and two tests with their expected results.
>
> **c)** What does your choice break, and what does it *not* guarantee?

> [!check]- Answer & Why  
> **a)**
>
> - `10.20.0.9`: directly out `ens4`. It matches `/24`, `/16`, and `default`, and `/24` is the longest.
> - `10.20.7.9`: to gateway `10.20.0.1` via `ens4`. It is outside the `/24` (third number 7) but inside the `/16`.
> - `10.21.0.9`: to gateway `203.0.113.1` via `ens3`. The second number is 21, so only `default` matches.
>
> **b)** Bind to `10.20.0.4`:
>
> 
>
```bash
nc -lk 10.20.0.4 6000
```
>
> - From `10.20.0.9`, `nc -vz 10.20.0.4 6000` should succeed, because address and port match.
> - From any machine, `nc -vz 203.0.113.10 6000` should fail. On a path with no filtering you get "refused," because no socket claims that address.
>
> `0.0.0.0` would satisfy the teammate but also offer the service on the public address.
>
> **c)** Programs on D that connect to `127.0.0.1:6000` are now refused, so they must use `10.20.0.4:6000`. The binding also does not guarantee that only the team network can reach the service. It checks the destination address, so a packet for `10.20.0.4` that somehow arrived through `ens3` could still match. Enforcing *who may connect* takes a firewall as well.

**Gate to move on:** you should be able to get both questions right, including the reasons. If `/n` membership tripped you up, redo Step 2. If accept or refuse did, rerun Worked Example 2 and predict each result before pressing Enter.

---

### Retention Anchors

**Core primitives**

| Primitive | One line | Inspect with |
| --- | --- | --- |
| Interface and address | Addresses belong to interfaces, and a machine has several | `ip -4 -br addr` |
| `/n` block | The first `n` bits are fixed, giving $2^{32-n}$ addresses | arithmetic |
| Route | Destination block mapped to an interface and possibly a gateway | `ip route`, `ip route get` |
| Listening socket | A file descriptor waiting at a bind address and port | `ss -ltnp` |

**Causal edges**

- Own address → delivered through `lo`.
- Other address → longest matching prefix → direct or through a gateway.
- Arrival + matching port + (same address or `0.0.0.0`) → accepted.
- Arrival without a matching socket → refused.
- Process exits → descriptors close → it stops listening.

**Boundary conditions**

- "Accepted" means a channel opened, not that the program answers correctly.
- Firewalls can block a path that the model says should work.
- Relays can expose a loopback service indirectly.
- `0.0.0.0` means "all my addresses" when binding, while `0.0.0.0/0` means "every destination" in a route.
