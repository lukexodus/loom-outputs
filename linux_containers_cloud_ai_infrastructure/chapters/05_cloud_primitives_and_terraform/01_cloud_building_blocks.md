## Cloud Building Blocks

**Label for this whole unit: [Inference].** Cited facts come from sources checked on 24 December 2026. The example services, their numbers and the failure outcomes are invented or reasoned from the model, not tested on a cloud account.

### Advance Organizer

So far you have run programs on a machine you can inspect. Now you rent machines and services from a **cloud provider** (a company that runs computers in its own buildings and rents them to you). Amazon Web Services (AWS) is the main example here.

The problem this unit solves is knowing **where each part of your service lives, and what stops working when that place breaks**.

Two ideas you need from earlier:

- **Addresses, routes and sockets:** a program listens on an address and port, and a route decides where a packet goes next.
- **Names and requests:** DNS turns a name into an address (and the answer may be cached), then TCP connects and HTTP carries the request.

Terms used below:

| Term | Plain meaning |
| --- | --- |
| Data center | A building full of computers, with power, cooling and network links |
| Failure domain | A group of things that can break together from one cause |
| Load balancer | A front door that shares incoming requests among several copies of a program |
| Standby | A second copy kept ready to take over |
| Failover | The act of switching to the standby |

We go in this order: **places**, then **networks**, then **what you rent**, then **where files go**. Places come first because every later choice is a choice about which place a thing sits in.

---

> [!question] Entry Prediction  
> Mina's photo shop runs its web program, database and customer photos on **one** virtual machine (a rented computer simulated in software). The provider can automatically move a VM off broken hardware.
>
> 1. The physical computer under the VM loses power. Does the shop stay up the whole time?
> 2. The whole data center area loses power. Does the automatic move save the shop?
>
> Write down both answers before reading on.

> [!check]- Answer & Why
>
> 1. **No.** A move involves a restart. The shop is down until recovery succeeds, the machine boots and your programs start again.
> 2. **No.** On AWS, the recovered machine keeps the same availability zone (defined next), so it cannot escape a failure of that whole zone.  
>    [aws.amazon.com](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-instance-recover.html)  
>    **Why:** recovery repairs *one copy*. High availability (staying usable while something is broken) needs *another copy* somewhere that did not break.

---

### Intuition to Formalism (Concreteness Fading)

#### Layer 1: Regions and availability zones

Picture Mina's one VM. It sits on a physical computer, in a data center, in some part of the world. The provider names two of these levels:

- An **availability zone (AZ)** is one or more separate data centers with their own redundant power and networking. [aws.amazon.com](https://docs.aws.amazon.com/AmazonS3/latest/userguide/DataDurability.md)
- A **region** is a geographic area holding a group of zones. On AWS the zones are kilometers apart but within 100 km of each other. [aws.amazon.com](https://docs.aws.amazon.com/AmazonS3/latest/userguide/DataDurability.md)

```plaintext
Region
├── Zone A
│   ├── physical computer 1  → Mina's VM
│   └── physical computer 2
└── Zone B
    └── physical computer 3
```

Each level is a bigger failure domain: one computer, then one zone, then one region.

> [!question] Checkpoint 1  
> Mina rents a second VM in Zone A. Which failures can the pair survive: one physical computer, or all of Zone A?

> [!check]- Answer & Why  
> [Inference] Possibly one physical computer, if the two VMs are on different computers. Not the loss of Zone A, because both copies share that failure domain. Count *different places*, not just copies.

#### Layer 2: Virtual networks and subnets

A **virtual network** is your own private network inside a region, with an address range you choose, such as `10.0.0.0/16`. AWS calls it a **VPC** (virtual private cloud).

A **subnet** is a slice of that range. On AWS, each subnet sits entirely inside one zone. So choosing a subnet also chooses a zone. [aws.amazon.com](https://docs.aws.amazon.com/us_us/vpc/latest/userguide/configure-subnets.html)

Each subnet follows a **route table**. Two more terms:

- An **internet gateway** is the virtual network's doorway to the public internet.
- A **NAT gateway** lets private machines start outgoing connections by replacing their source address with its own.

**Worked example: Mina's app VM downloads a security update.**

```plaintext
Public subnet 10.0.1.0/24 (Zone A): holds the NAT gateway
  10.0.0.0/16  -> local (stay inside the virtual network)
  0.0.0.0/0    -> internet gateway

Private subnet 10.0.11.0/24 (Zone A): holds the app VM 10.0.11.25
  10.0.0.0/16  -> local
  0.0.0.0/0    -> NAT gateway
```

| Step | What happens | Why |
| --- | --- | --- |
| 1 | VM sends to `203.0.113.50:443` | It wants the update server |
| 2 | Route table picks `0.0.0.0/0` | The target is outside `10.0.0.0/16` |
| 3 | NAT gateway swaps source `10.0.11.25` for its public address | The internet cannot route replies to a private address |
| 4 | Packet leaves through the internet gateway | The public subnet has that route |
| 5 | Reply returns to the NAT gateway, which forwards it to the VM | It remembered the connection |

This is the **source NAT** you saw with container bridges, now run as a service. An outside computer cannot *start* a connection to the VM this way.

AWS calls a subnet **public** when it has a direct route to an internet gateway. A **private** subnet has no such route and needs a NAT device to reach the public internet. [aws.amazon.com](https://docs.aws.amazon.com/vpc/latest/userguide/configure-subnets.html?tag=howpremium-20)

> [!question] Checkpoint 2  
> You delete the `0.0.0.0/0` line from the private route table. Can the app VM still reach a database at `10.0.12.8`? Can it still download updates?

> [!check]- Answer & Why  
> The database: yes as far as routing goes, because `10.0.0.0/16 → local` still matches. (Firewall rules and a listening program are still required.) Updates: no, because no route matches the internet address.

#### Layer 3: Virtual machines and managed services

A **virtual machine (VM)** has its own kernel and you run it. A **managed service** is software the provider runs for you, such as a database that you reach by a DNS name.

| Job | Database you install on a VM | Managed database |
| --- | --- | --- |
| Physical hardware | Provider | Provider |
| Operating system and database patching | You | Mostly the provider, with settings you choose |
| Standby and failover | You build it | An option you turn on |
| Your tables, queries and mistakes | You | You |

**Managed does not automatically mean multi-zone.** On AWS's managed relational database (RDS), the Multi-AZ option keeps a synchronous standby copy in another zone. "Synchronous" means a write is copied there before it counts as done. Failover is automatic and typically takes 60 to 120 seconds for the one-standby instance setup. [aws.amazon.com](https://aws.amazon.com/rds/details/multi-az/)[aws.amazon.com](https://docs.aws.amazon.com/jp_jp/AmazonRDS/latest/UserGuide/Concepts.MultiAZ.Failover.html)

A VM also needs a **disk**. AWS's network disk service, EBS, keeps a standard volume's copies inside one zone. Since 30 November 2026, some volume types can also be copied synchronously into a second zone, with a failover that you start yourself. The VM itself is still in one zone. [aws.amazon.com](https://aws.amazon.com/about-aws/whats-new/2026/11/ebs-multi-az-volumes/)

#### Layer 4: Object storage

**Object storage** keeps whole files, called **objects**, in a named container called a **bucket**. Each object has a name called a **key**. You use HTTP requests: roughly, `PUT` to store and `GET` to fetch.

```plaintext
PUT  bucket "mina-photos", key "orders/812/beach.jpg"   (store)
GET  bucket "mina-photos", key "orders/812/beach.jpg"   (fetch from any app VM)
```

It is not the VM's disk. In the ordinary case you replace a whole object instead of editing a few bytes inside it.

Two different promises matter:

- **Durability** asks whether the data will still exist.
- **Availability** asks whether you can get it right now.

AWS's S3 Standard class is designed for 99.999999999% durability and 99.99% availability over a year, and stores objects across at least three zones. Some cheaper or specialized classes use only one zone. [Data protection in Amazon S3 - Amazon Simple Storage Service +2](https://docs.aws.amazon.com/AmazonS3/latest/dev/DataDurability.html)

> [!question] Checkpoint 3  
> Mina accidentally deletes a photo. Does storing it in three zones bring it back?

> [!check]- Answer & Why  
> [Inference] No. Copies across zones protect against broken hardware and lost zones. A valid delete request applies to the object itself. Recovering from mistakes needs a separate feature, such as kept old versions or backups, set up beforehand.

---

#### Worked example: rebuild Mina's shop to survive one zone

Start: everything is on one VM. Change one weakness at a time.

| Step | Change | Causal reason |
| --- | --- | --- |
| 1 | Move photos to object storage | A new app VM can read them without the old VM's disk |
| 2 | Move the database to a managed service with a standby in Zone B | The data already exists outside Zone A |
| 3 | Run one app VM in Zone A and another in Zone B | One zone's loss leaves a running program |
| 4 | Put a load balancer across both zones | Something must stop sending requests to the dead copy |
| 5 | Give each zone its own NAT gateway and route | Outgoing calls from B must not depend on A |
| 6 | Size **each** app VM for the full peak load | The survivor gets all the traffic |

```mermaid
flowchart TB
  U["Customers"] --> LB["Load balancer (spans both zones)"]
  subgraph R["Region"]
    subgraph VN["Virtual network 10.0.0.0/16"]
      LB
      subgraph A["Zone A"]
        NA["Public subnet: NAT gateway A"]
        WA["Private subnet: app VM 1"]
        DA[("Private subnet: database primary")]
      end
      subgraph B["Zone B"]
        NB["Public subnet: NAT gateway B"]
        WB["Private subnet: app VM 2"]
        DB[("Private subnet: database standby")]
      end
    end
    O[("Object storage: photos")]
  end
  LB --> WA
  LB --> WB
  WA --> DA
  WB --> DA
  DA -. "synchronous copy" .-> DB
  WA -- "via NAT A" --> O
  WB -- "via NAT B" --> O
```

[Inference] Predicted behavior of this design:

| What breaks | What customers see | What takes over |
| --- | --- | --- |
| App VM 1 | Some requests may fail until the load balancer notices | App VM 2 |
| Zone A | Errors or delay while the database fails over | App VM 2, standby database, NAT B |
| Zone B | App VM 2 and the standby are lost; the shop keeps serving, with no database standby for now | App VM 1 and the primary |
| Region | The shop is down | Nothing; this design has one region |

#### Faded example: you finish it

A clinic booking service has app VMs in Zones A and B behind a load balancer. It also has:

- a managed database in Zone A only,
- PDF receipts saved on app VM 1's disk,
- one zone-bound NAT gateway in Zone A, used by both app VMs to call a text-message service.

> [!question] Faded Example  
> Zone A fails. Fill in the blanks, then give one fix for each.
>
> 1. Bookings: ______ because ______.
> 2. Old receipts: ______ because ______.
> 3. Text messages from app VM 2: ______ because ______.

> [!check]- Answer & Why
>
> 1. **Bookings stop**, because the only database is in Zone A. Fix: a standby in Zone B with tested failover.
> 2. **Old receipts are unreachable**, because they are on VM 1's disk. Fix: put them in multi-zone object storage. A multi-zone disk could preserve the bytes, but app VM 2 would still need the disk failed over and attached.
> 3. **Messages fail**, because VM 2's outgoing route goes through Zone A. A zone-bound NAT gateway shared across zones is a single point of failure. Fix: one per zone, or AWS's newer regional mode that spans several zones.  
>    [savemycert](https://www.savemycert.com/revision/aws-solutions-architect-associate/aws-vpc-security-secure-workloads/)[aws.amazon.com](https://docs.aws.amazon.com/goto/cli2/ec2-2016-11-15/CreateNatGateway)  
>    **Why:** a running app VM is not a working service. Follow *every* thing the request needs.

#### The invariant rule

> A service survives the loss of a failure domain only if **everything each request needs** has all four of these outside that domain:
>
> 1. a **running or startable copy**,
> 2. the **data** that copy needs,
> 3. a way to **redirect** work to it,
> 4. enough **capacity** to carry the load.

---

### First-Principles Mechanism & Misconceptions

**Why it works:** redundancy helps when the copies do not fail from the same cause. Zones separate physical causes such as power loss. They do not separate causes that both copies share, such as the same bad code, the same wrong setting or the same deleted record.

**Boundary conditions:**

- **One region:** multi-zone design does not cover losing the region.
- **Other providers:** subnets are not always zone-bound. They are regional on Google Cloud, and on Azure they span all the zones in a region. There you check where each VM is, not only its subnet. [cloud.google.com](https://docs.cloud.google.com/compute/docs/regions-zones/global-regional-zonal-resources)[learn.microsoft.com](https://learn.microsoft.com/en-za/azure/architecture/aws-professional/networking)
- **Recovery time:** having a standby does not mean zero downtime. Detection, switching and reconnecting all take time.

#### Misconception 1: "The provider makes any single VM highly available"

**Predict:** automatic recovery is on. Is one VM enough?

**Refute:** AWS turns simplified automatic recovery on by default at launch for supported machines, but: [aws.amazon.com](https://docs.aws.amazon.com/en_gb/AWSEC2/latest/UserGuide/ec2-instance-recover.md)

- To your VM it looks like an unplanned reboot, and memory contents are lost. [aws.amazon.com](https://docs.aws.amazon.com/en_gb/AWSEC2/latest/UserGuide/ec2-instance-recover.md)[aws.amazon.com](https://docs.aws.amazon.com/en_eu/AWSEC2/latest/UserGuide/ec2-instance-recover.md)
- It does not act when only the check on your own instance fails. [aws.amazon.com](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-instance-recover.html)
- It can fail, for example when there is temporarily not enough replacement hardware. [aws.amazon.com](https://docs.aws.amazon.com/en_gb/AWSEC2/latest/UserGuide/instance-configuration-recovery.html)

AWS's service level agreement (SLA, a written uptime commitment backed by partial refunds) targets at least 99.5% monthly uptime for a single instance, against 99.99% for the region-level commitment across zones. In a 30-day month: [aws.amazon.com](https://aws.amazon.com/ar/ec2-sla/)

$$
0.005 \times 720 \text{ hours} = 3.6 \text{ hours}
$$

$$
0.0001 \times 43{,}200 \text{ minutes} = 4.32 \text{ minutes}
$$

[Inference] These figures describe refund thresholds for the provider's infrastructure. They do not promise that your application works.

**Repair:** "The provider may *recover* my VM. I must *design* availability with more than one copy."

#### Misconception 2: "A private subnet can never reach the internet"

**Predict:** can a VM with no public address download an update?

**Refute:** yes, in the worked packet trace it did, through a NAT gateway.

**Repair:** "Private means no *direct* internet-gateway route. Outgoing access depends on the route table." A subnet with no routes outside the virtual network is called **isolated**, and that one has no internet path while its routes stay that way. [aws.amazon.com](https://docs.aws.amazon.com/AmazonVPC/latest/UserGuide/configure-subnets.html)

---

### Contrasting Cases

[Inference] Assume each design has a load balancer spanning zones.

| Design | Lose Zone A | Verdict and reason |
| --- | --- | --- |
| Two app VMs, both in A | Down | **Non-example:** two copies, one failure domain |
| App VMs in A and B, database on A's VM disk only | Down or unusable | **Non-example:** the program survived but the data did not |
| App VMs in A and B, managed database with standby, object storage | Interrupted, then continues | **Example:** all dependencies have another place, if capacity is enough |
| One app VM, automatic recovery on | Down until the zone or VM returns | **Non-example:** recovery is not a second copy |

The network types side by side:

| Subnet's internet route | Name | Outgoing to internet | Incoming from internet |
| --- | --- | --- | --- |
| To internet gateway | Public | Possible with a public address | Possible with a public address, firewall permission and a listening program |
| To NAT gateway | Private | Possible | Cannot be started directly; a load balancer can accept requests and pass them in |
| None | Isolated | No | No |

---

### Exit Check (Unassisted Production)

Answer each without scrolling up.

> [!question] 1. Mechanism recall  
> Why can a service still go down when it has running app VMs in two zones? Name the four requirements for surviving a zone loss.

> [!check]- Answer & Why  
> A request may depend on something that exists only in the failed zone, such as a database, file or NAT gateway. The requirements are a **copy**, its **data**, a way to **redirect**, and enough **capacity**. Missing any one can break the service.

> [!question] 2. Discrimination  
> A virtual network is `10.0.0.0/16`. Besides the local route, subnet X has nothing, subnet Y has `0.0.0.0/0 → NAT gateway`, and subnet Z has `0.0.0.0/0 → internet gateway`. Classify each. A VM in Z has a public address and an open firewall, but its program listens on `127.0.0.1:8000`. Can customers reach it?

> [!check]- Answer & Why  
> X is isolated, Y is private, Z is public. Customers **cannot** reach the program, because it listens on loopback, which accepts only connections from that machine. It must listen on a suitable network interface. A public subnet provides a route, not a listening socket.

> [!question] 3. Novel transfer  
> A text-summarizing service uses an 8 GB model file. Each VM serves up to 6 requests per second, and peak traffic is 10. There is one VM in Zone A and one in Zone B. The only copy of the model is on A's disk, and B reads it over the network when it starts.
>
> 1. What breaks if Zone A fails?
> 2. How would you fix the file problem?
> 3. What is the smallest number of equal VMs that keeps 10 requests per second after losing any one zone, using two zones? Using three zones?
> 4. At 200 MB per second, how long does downloading the model take?

> [!check]- Answer & Why
>
> 1. A's capacity is lost, and B cannot restart and reload the model. If B already has it in memory, it serves at most 6 of 10 requests per second.
> 2. Keep the model in multi-zone object storage, so each VM can fetch its own copy. A copy on each VM's disk also avoids depending on A at startup.
> 3. **Two zones: 4 VMs** (2 per zone), leaving $2 \times 6 = 12$. **Three zones: 3 VMs** (1 per zone), also leaving $2 \times 6 = 12$.
> 4. $8{,}000 \text{ MB} \div 200 \text{ MB/s} = 40 \text{ s}$, before any time needed to boot or load it into memory.
>
> **Why:** data placement and spare capacity are separate requirements, and startup time affects how quickly a replacement helps.

> [!question] 4. Spiral link  
> A managed database finishes failover in 90 seconds, but your app keeps reporting errors for 10 minutes. The database is healthy. Using what you know about DNS and TCP, give two possible causes and how you would handle them.

> [!check]- Answer & Why  
> RDS failover changes the database's DNS record to point to the standby. Possible causes:
>
> - **A cached old address.** Make the app's DNS caching expire promptly and look the name up again.
> - **Old TCP connections still being reused.** Set timeouts, discard broken connections and reconnect.  
>   [aws.amazon.com](https://docs.aws.amazon.com/jp_jp/AmazonRDS/latest/UserGuide/Concepts.MultiAZ.Failover.md)  
>   Retry with backoff and jitter. A write whose result is unknown should be retried only if it is idempotent, meaning repeating it has the same effect as doing it once.

**Ready to move on** when you can draw Mina's design from memory, explain all six changes and apply the four requirements to the model service.

---

### Retention Anchors

**Primitives**

- **Region:** a geographic area containing zones.
- **Availability zone:** a separate failure domain made of one or more data centers.
- **Virtual network and subnet:** your private address space and its slices; routes decide where packets go.
- **VM:** you run the machine's software. **Managed service:** the provider runs more of it, but you still choose how resilient it is.
- **Object storage:** whole objects, fetched by bucket and key over HTTP.

**Causal edges**

- Same zone → copies can fail together.
- Data only on the failed side → a surviving program cannot do its job.
- Failover → names and connections may need refreshing.
- Fewer surviving machines → each must carry more load.
- Private subnet + NAT route → outgoing internet access.

**Refuted**

- ~~A single cloud VM is highly available by itself.~~ Recovery restarts one copy; it does not provide a second.
- ~~A private subnet can never reach the internet.~~ It can through NAT; an isolated subnet has no such route.
