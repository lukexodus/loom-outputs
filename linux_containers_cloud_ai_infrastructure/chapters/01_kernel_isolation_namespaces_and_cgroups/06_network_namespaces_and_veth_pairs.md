## Network Namespaces and veth Pairs

### Advance Organizer

**Goal.** You will connect two isolated network environments from memory, and predict whether a `ping` between them will succeed before you run it.

**Refreshers**

- **ch01.it02:** `unshare` starts a program in a new namespace, giving it a private view of one kind of kernel resource (you did this with the hostname).
- **ch00.it07:** Interfaces hold IP addresses, the routing table says where to send each destination, and a program listens on an address and port.

**When this applies.** Use it when a container needs its own network, or when a program in a container reports that it cannot reach something.

**Lab setup.** Snapshot your lab VM, then open a root shell with `sudo -i`. Every command below assumes UID 0.

| Term | Plain meaning |
| --- | --- |
| `ping` | Sends a small "are you there?" message to an address and waits for the reply |
| Link | An interface together with whatever it is connected to |
| `UP` | *You* have switched this interface on |
| `LOWER_UP` | The connection underneath is live, so the other end is on too |
| `NO-CARRIER` | This end is on, but the other end is not |

> [!question] Entry Prediction  
> A web server on your VM listens on `127.0.0.1:8000`. You create a brand-new network environment called `red`, and run these three commands inside it:
>
> 1. `ping -c 1 127.0.0.1`
> 2. `ping -c 1` to your VM's own IP address
> 3. `curl http://127.0.0.1:8000` (`curl` makes an HTTP request from the command line)
>
> Which of them succeed?

> [!check]- Answer & Why  
> **None.**
>
> - A new environment has only a loopback interface, `lo`, and it starts switched **off**. So command 1 fails with `Network is unreachable`.
> - It has no other interface and an empty routing table, so command 2 fails the same way.
> - Command 3 fails too. Even after you switch `lo` on, `127.0.0.1` means *red's own* loopback, where nothing is listening on port 8000.

### Conceptual Why + Worked Example

#### Step A: Look inside an empty network namespace

```bash
ip netns add red
ip netns exec red ip link show
ip netns exec red ip route show
```

Typical output:

```text
1: lo: <LOOPBACK> mtu 65536 qdisc noop state DOWN ...
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
```

The route command prints **nothing**. Your VM may also list unused tunnel devices such as `sit0`; ignore them.

- `ip netns add red` creates a namespace and keeps it alive by mounting a handle to it at `/run/netns/red`. It therefore survives even with no process inside.
- `ip netns exec red CMD` runs `CMD` inside that namespace.

What you just saw is a **network namespace**: a private set of network interfaces, addresses, routes, and ports.

| Private to each network namespace | Not separated by a network namespace |
| --- | --- |
| Interfaces, including `lo` | The kernel itself |
| IP addresses | Files (that is the mount namespace's job) |
| Routing table | The process list (PID namespace) |
| Listening ports | The hostname (UTS namespace) |

Because ports are private, a server in `red` and another in `blue` can both listen on port 8000 without conflict.

#### Step B: The cable

An isolated namespace needs a connection. A **veth pair** (virtual Ethernet pair) behaves like a network cable made in software, with an interface at each end. What goes into one end comes out of the other. The two ends are created together, and destroying one destroys the other. Each end can live in a different namespace.

```mermaid
flowchart LR
    subgraph RED["network namespace: red"]
        RL["lo<br/>127.0.0.1"]
        RV["veth-red<br/>10.10.0.1/24"]
        RT["red's routes<br/>10.10.0.0/24 via veth-red"]
    end
    subgraph BLUE["network namespace: blue"]
        BL["lo<br/>127.0.0.1"]
        BV["veth-blue<br/>10.10.0.2/24"]
        BT["blue's routes<br/>10.10.0.0/24 via veth-blue"]
    end
    RV <-->|"veth pair (virtual cable)"| BV
```

#### Step C: Worked example, wiring `red` to `blue`

Each command has a reason. Learn the reasons and the order follows.

```bash
# 1. MAKE the second namespace (red already exists)
ip netns add blue

# 2. CABLE: both ends start in the namespace where you are now (the host's)
ip link add veth-red type veth peer name veth-blue

# 3. MOVE each end into its namespace
ip link set veth-red netns red
ip link set veth-blue netns blue

# 4. ADDRESS each end. Do this after moving: a move erases addresses
ip -n red  addr add 10.10.0.1/24 dev veth-red
ip -n blue addr add 10.10.0.2/24 dev veth-blue

# 5. UP: loopbacks first, then ONE end of the cable
ip -n red  link set lo up
ip -n blue link set lo up
ip -n red  link set veth-red up
```

`ip -n red ...` is shorthand for running `ip` inside `red`.

Stop here and look, with only one end switched on:

```bash
ip -n red link show veth-red
ip -n red route show
```

```text
3: veth-red@if2: <NO-CARRIER,BROADCAST,MULTICAST,UP> ... state LOWERLAYERDOWN ...
10.10.0.0/24 dev veth-red proto kernel scope link src 10.10.0.1 linkdown
```

You switched `red`'s end on (`UP`), but the cable is dead (`NO-CARRIER`, `linkdown`). Interface numbers such as `@if2` will vary.

Now finish and test:

```bash
ip -n blue link set veth-blue up
ip netns exec red ping -c 2 10.10.0.2
```

```text
64 bytes from 10.10.0.2: icmp_seq=1 ttl=64 time=0.05 ms
64 bytes from 10.10.0.2: icmp_seq=2 ttl=64 time=0.04 ms
2 packets transmitted, 2 received, 0% packet loss, ...
```

#### Where did the route come from?

You never typed `ip route add`. Each namespace has its own **routing table** (the per-namespace routing table). When an interface is up and has address `10.10.0.1/24`, the kernel adds a route to that whole subnet: "all of `10.10.0.0/24` is directly on this cable."

| Moment | Where `veth-red` is | Its state | `red`'s route to `10.10.0.0/24` |
| --- | --- | --- | --- |
| Pair created | host | `DOWN` | none |
| Moved | `red` | `DOWN` | none |
| Address added | `red` | `DOWN` | none |
| `red` end up | `red` | `LOWERLAYERDOWN` | present, `linkdown` |
| `blue` end up | `red` | `UP`, `LOWER_UP` | present and usable |

#### How to predict a ping

Ask four questions in order. The first "no" tells you how it fails.

```mermaid
flowchart TD
    Q1{"1. Does the sender have a<br/>route to the destination?"}
    Q2{"2. Are both cable ends up?"}
    Q3{"3. Does the far end own<br/>the destination address?"}
    Q4{"4. Does the far end have a<br/>route back to the sender?"}
    OK["Ping succeeds"]
    F1["Immediate:<br/>Network is unreachable"]
    F2["After a wait:<br/>Host Unreachable or 100% loss"]
    F3["No reply<br/>(exact message can vary)"]
    Q1 -->|no| F1
    Q1 -->|yes| Q2
    Q2 -->|no| F2
    Q2 -->|yes| Q3
    Q3 -->|no| F2
    Q3 -->|yes| Q4
    Q4 -->|no| F3
    Q4 -->|yes| OK
```

One detail matters for question 1. If the sender's **own** end is down, its route does not exist, so you get `Network is unreachable`. If only the **far** end is down, the route remains (marked `linkdown`) and you fail at question 2.

#### Refuting "localhost reaches the host"

With `red` and its `lo` up, start a server on the host that listens only on the host's loopback:

```bash
python3 -m http.server 8000 --bind 127.0.0.1 &
curl -s -o /dev/null http://127.0.0.1:8000; echo $?                      # 0
ip netns exec red curl -s -o /dev/null http://127.0.0.1:8000; echo $?    # 7
kill %1
```

The URL is the same, but the result differs. Exit status 7 means `curl` could not connect. **`localhost` means "this network namespace," not "this physical machine."**

### Faded Example

> [!question] Connect a namespace to a service on the host  
> A namespace called `app` must fetch a page from a web server running on the host. This time only **one** end of the cable moves. Fill in blanks (1) to (5).
>
> 
>
```bash
ip netns add app
ip link add veth-host type veth peer name veth-app
ip link set veth-app ________                      # (1)
ip addr add 10.20.0.1/24 dev veth-host
ip -n app addr add ________ dev veth-app           # (2)
ip link set veth-host up
________                                           # (3)
ip -n app link set lo up
python3 -m http.server 8000 --bind ________ &      # (4)
sleep 1
ip netns exec app curl -s -o /dev/null -w '%{http_code}\n' http://________:8000   # (5)
```
>
> Also: do you need `ip route add` anywhere?

> [!check]- Answer & Why
>
> 1. `netns app`. This end moves into `app`; `veth-host` stays where it was created.
> 2. `10.20.0.2/24`. Any unused host address in the same subnet works. The shared subnet gives both sides a matching route.
> 3. `ip -n app link set veth-app up`. Without it, the host end shows `NO-CARRIER`.
> 4. `10.20.0.1`. The server must listen on an address `app` can reach. Bound to `127.0.0.1`, it would refuse the connection even though `ping` worked.
> 5. `10.20.0.1`, the host's end of the cable. The expected output is `200`.
>
> No `ip route add` is needed. Both addresses are in `10.20.0.0/24`, so each side gets its subnet route automatically.
>
> If everything is wired correctly but the request still fails, check for a host firewall (kernel rules that can discard packets) blocking traffic arriving on `veth-host`.

Stop the server with `kill %1` before continuing.

### Boundary Conditions & Failure Modes

#### A cable does not imply a shared subnet

Suppose `blue` had `10.10.1.2/24` in place of `10.10.0.2/24`. The cable is fine, but `red` has no route to `10.10.1.0/24`. You would need a route in **each** direction:

```bash
ip -n red  route add 10.10.1.0/24 dev veth-red
ip -n blue route add 10.10.0.0/24 dev veth-blue
```

With only the first line, `red` can send, but `blue` has no way to answer.

#### Refuting "a new namespace has internet access"

A new namespace has no connection to anything. A veth pair gives it exactly one neighbor: whatever holds the other end. Connecting `app` to the host does **not** by itself connect it to the internet. That needs more host configuration, covered in the next unit.

#### Other traps

| Situation | What happens | Why |
| --- | --- | --- |
| `lo` is down, and you ping your own veth address | No reply | Traffic to your own address travels through `lo` |
| You address an interface, then move it | The address is gone | A move resets the interface to down and unaddressed |
| Names fail to resolve, but numeric addresses work | DNS lookup errors | `/etc/resolv.conf` may name a resolver on a loopback address such as `127.0.0.53`, which now means the namespace's own loopback |
| Your chosen subnet is already used by the VM or a VPN | Traffic goes the wrong way | The host now has competing routes for one range |
| A program was **not** given a new network namespace | Its `localhost` is the host's | It shares the host's network view |

The DNS row assumes there is no route or resolver setup for the namespace beyond what you built here. Reaching a real DNS server also requires a working path to it.

### Exit Check (Unassisted Problem & Transfer)

Clean up first. Deleting a namespace with no processes left in it destroys its veth end, and the peer goes with it.

```bash
ip netns del red
ip netns del blue
ip netns del app
```

> [!question] 1. Build it from memory  
> Without scrolling up:
>
> - Create namespaces `web` and `db`.
> - Connect them, giving `web` `172.30.5.1/28` and `db` `172.30.5.14/28`.
> - Run a web server inside `db` on port 8000.
> - Fetch from it inside `web`.

> [!check]- Answer & Why
>
> 
>
```bash
ip netns add web
ip netns add db
ip link add veth-web type veth peer name veth-db
ip link set veth-web netns web
ip link set veth-db netns db
ip -n web addr add 172.30.5.1/28 dev veth-web
ip -n db  addr add 172.30.5.14/28 dev veth-db
ip -n web link set lo up
ip -n db  link set lo up
ip -n web link set veth-web up
ip -n db  link set veth-db up
ip netns exec db python3 -m http.server 8000 --bind 172.30.5.14 &
sleep 1
ip netns exec web curl -s -o /dev/null -w '%{http_code}\n' http://172.30.5.14:8000
```
>
> Expect `200`. A `/28` holds 16 addresses (`.0` to `.15`), so `.1` and `.14` share a subnet and no manual routes are needed.

> [!question] 2. Predict four variations  
> Each starts from the working setup in question 1. Predict the result before testing.
>
> - **A.** `db` has `172.30.5.20/28` instead. `web` pings `.20`.
> - **B.** `veth-db` is set down. `web` pings `.14`.
> - **C.** `web`'s `lo` is down. `web` pings `.14`, then `.1`.
> - **D.** The server is restarted with `--bind 127.0.0.1` inside `db`. `web` runs `ping` and then `curl` against `.14`.

> [!check]- Answer & Why
>
> - **A:** `Network is unreachable`. `web`'s route covers only `.0` to `.15`, and `.20` belongs to the next `/28` block.
> - **B:** It fails after a wait, with `Host Unreachable` or 100% loss. `web`'s route still exists but is marked `linkdown`.
> - **C:** Pinging `.14` succeeds, because that traffic uses the veth pair. Pinging `.1` fails, because traffic to `web`'s own address needs `lo`.
> - **D:** `ping` succeeds, but `curl` cannot connect. Ping tests whether the address is reachable, not whether a program is listening on it. The server now listens only on `db`'s loopback.

> [!question] 3. Transfer: an unfamiliar failure  
> A colleague's program runs in namespace `app`. Their database runs on the host and listens on `127.0.0.1:5432`. The program is configured to connect to `localhost:5432`. The veth pair is already working: the host end is `10.20.0.1`, the `app` end is `10.20.0.2`, and ping succeeds. Why does the connection fail, and what must change?

> [!check]- Answer & Why  
> There are **two** independent faults.
>
> 1. The program's `localhost` is `app`'s own loopback. Change its target to `10.20.0.1:5432`.
> 2. The database listens only on the host's loopback. Configure it to also listen on `10.20.0.1`.
>
> Fixing only one still fails. Listening on `0.0.0.0` (all interfaces) would also work, but it exposes the database on every host network, so the specific address is the narrower choice. A real database may also have its own rules about which clients it accepts.

Finish by stopping the server and removing the namespaces: `kill %1; ip netns del web; ip netns del db`.

### Retention Anchors

**Build order:** Make namespaces → Cable → Move → Address → Up (including `lo`) → Test.

**Prediction order:** Route out → Link up → Address owned → Route back.

**Invariants**

- Each network namespace has its own interfaces, routes, ports, and loopback.
- A new namespace has only `lo`, and it is down.
- A veth pair has two ends, and both must be up.

**Decision triggers**

| You see | Check first |
| --- | --- |
| `Network is unreachable` | The sender's `ip route`, and whether its own interface is up |
| `Host Unreachable` or silent loss | The far end's state and address, then its route back |
| Ping works, connection fails | Is a program listening, and on which address? |
| `localhost` fails from a container | Is the service really in the same network namespace? |

**Error traps:** addressing before moving, switching on only one end, forgetting `lo`, and reading `localhost` as "this machine."
