## Subnet arithmetic: same-subnet tests, sizing, and aggregation

### Advance Organizer

**Goal.** By the end of this unit you can do three things with pencil and paper:

1. Decide whether two hosts are on the same subnet.
2. Carve a /24 block into equal subnets that each hold a required number of hosts.
3. Merge two adjacent prefixes into one summary prefix, or recognize when you can't.

**Prerequisite refresher (ch04.it02).** A prefix length `/n` means the first $n$ bits of a 32-bit address name the network and the remaining $32-n$ bits name the host. The subnet mask is $n$ ones followed by $32-n$ zeros. ANDing an address with the mask gives the network address.

**Spiral link (ch04.it01).** An IPv4 address is just a 32-bit number. A subnet is a run of consecutive 32-bit values that share their first $n$ bits. Everything below is arithmetic on that idea.

**When to use this procedure.**

- Checking whether two machines can reach each other directly on one link, or whether a router would have to sit between them.
- Planning how to divide an address block among departments or floors.
- Replacing several prefixes with one shorter description of the same addresses.

> [!question] Entry Prediction  
> Two hosts are both configured with the prefix `/26` (mask `255.255.255.192`):
>
> - Host A: `203.0.113.70`
> - Host B: `203.0.113.130`
>
> They share the first three octets (`203.0.113`). Are they on the same subnet? Commit to a guess before opening the answer.

> [!check]- Answer & Why  
> **No.** A `/26` fixes 26 bits, so the network part covers all of the first three octets *plus the top 2 bits of the fourth octet*. Host A's fourth octet is `70` = `01000110`, so its top two bits are `01`. Host B's is `130` = `10000010`, so its top two bits are `10`. The network parts differ, so the hosts are on different subnets.
>
> Matching first three octets is only a coincidence of where the prefix boundary happens to fall. It is not a rule. The procedure below makes the real comparison.

### Conceptual Why + Worked Example

#### Why the same-subnet test works

The mask marks which bits name the network. ANDing with the mask erases the host bits (they become 0) and keeps the network bits. Two addresses with the same network part get the same result, so **equal network addresses means same subnet**.

Octet by octet, the AND is easy:

- Where the mask octet is `255`, the address octet passes through unchanged.
- Where the mask octet is `0`, the result is `0`.
- Only the octet where the mask is *neither* needs binary.

#### Worked Example 1: same-subnet test

**Question.** Are `203.0.113.70/26` and `203.0.113.100/26` on the same subnet?

| Step | Action | Rationale |
| --- | --- | --- |
| 1 | Write the mask: `/26` → `255.255.255.192` | 26 ones = three full octets (24) + 2 more ones: `11000000` = 192 |
| 2 | First three octets of the mask are `255` | They pass through: both results start `203.0.113` |
| 3 | Fourth octet of A: `70` = `01000110`. AND `11000000` → `01000000` = **64** | Only the top 2 bits survive |
| 4 | Fourth octet of B: `100` = `01100100`. AND `11000000` → `01000000` = **64** | Same top 2 bits (`01`), different lower bits, which are discarded |
| 5 | Compare: both network addresses are `203.0.113.64` | Equal, so **same subnet** |

Compare this with the entry prediction: `130` = `10000010` gives `10000000` = 128, so it lands in the `203.0.113.128` network.

#### Conceptual Why: sizing

The $32-n$ host bits can take $2^{32-n}$ different values. Two of those are reserved: all host bits `0` is the network address, and all host bits `1` is the broadcast address. So:

$$
\text{usable hosts} = 2^{32-n} - 2
$$

| Prefix | Host bits | Total addresses | Usable hosts |
| --- | --- | --- | --- |
| /24 | 8 | 256 | 254 |
| /25 | 7 | 128 | 126 |
| /26 | 6 | 64 | 62 |
| /27 | 5 | 32 | 30 |
| /28 | 4 | 16 | 14 |
| /29 | 3 | 8 | 6 |
| /30 | 2 | 4 | 2 |

**Refuting "a larger prefix number means a larger network."** The table runs the other way. The number after the slash counts bits *fixed* as network, and every extra fixed bit leaves one fewer host bit, which halves the block. A `/30` is tiny and a `/24` is big.

#### Worked Example 2: splitting a /24

**Question.** Split `203.0.113.0/24` into equal subnets that each hold at least 50 hosts. How many subnets do you get, and what are they?

1. **Find the host bits.** Look for the smallest $h$ with $2^h - 2 \ge 50$. $h=5$ gives 30, which is too few. $h=6$ gives $64-2 = 62$, which fits.
2. **Convert to a prefix.** $n = 32 - 6 = 26$, so each subnet is a `/26`.
3. **Count the subnets.** Going from `/24` to `/26` fixes 2 more bits, so there are $2^{26-24} = 4$ subnets.
4. **Find the block size.** Each block spans $2^6 = 64$ addresses, so the network addresses step by 64 (also $256 - 192 = 64$, using the mask octet).

| Subnet | Network | Usable range | Broadcast |
| --- | --- | --- | --- |
| 1 | `203.0.113.0/26` | `.1` – `.62` | `.63` |
| 2 | `203.0.113.64/26` | `.65` – `.126` | `.127` |
| 3 | `203.0.113.128/26` | `.129` – `.190` | `.191` |
| 4 | `203.0.113.192/26` | `.193` – `.254` | `.255` |

Each network address is a multiple of the block size, because the host bits must all be zero. The broadcast address is the next network address minus 1.

```mermaid
graph TD
  A["203.0.113.0/24<br/>256 addresses"] --> B["203.0.113.0/25<br/>128 addresses"]
  A --> C["203.0.113.128/25<br/>128 addresses"]
  B --> D["203.0.113.0/26<br/>64"]
  B --> E["203.0.113.64/26<br/>64"]
  C --> F["203.0.113.128/26<br/>64"]
  C --> G["203.0.113.192/26<br/>64"]
```

Reading the tree downward is splitting. Reading it upward is aggregation.

#### Conceptual Why: aggregation

Aggregation is splitting run backwards. Two blocks merge into one **only if** they are the two halves of a single larger block. That requires:

1. They have the same prefix length $n$.
2. They agree on the first $n-1$ bits and differ only in bit $n$. Equivalently, ANDing both network addresses with the `/(n-1)` mask gives the same result.

If so, the summary is that shared network address with prefix `/(n-1)`. The payoff is that a router stores one prefix instead of two.

#### Worked Example 3: merging two /26s

**Question.** Can `203.0.113.0/26` and `203.0.113.64/26` merge?

1. Both are `/26`, so try `/25` (mask `255.255.255.128`).
2. Fourth octets: `0` = `00000000` and `64` = `01000000`. ANDing with `10000000` gives `0` and `0`. The results match.
3. Summary: `203.0.113.0/25`. It covers `.0`–`.127`, which is 128 addresses, exactly $64 + 64$. Nothing extra is claimed.

**Non-example.** Try `203.0.113.64/26` and `203.0.113.128/26`. They are adjacent and the same size. But `64` AND `128` = `0` while `128` AND `128` = `128`, so the results differ. A `/25` containing `.64` would start at `.0`, so it would drag in `.0`–`.63`, which isn't part of this pair. These two cannot merge.

### Faded Example

**Problem.** Split `198.51.100.0/24` into equal subnets that each hold **at least 28 hosts**. Then say whether `198.51.100.50` and `198.51.100.77` end up on the same subnet.

| Step | Work |
| --- | --- |
| 1. Host bits | $2^4 - 2 = 14 < 28$, $2^5 - 2 = 30 \ge 28$ → $h = 5$ |
| 2. Prefix | ______ |
| 3. Number of subnets and block size | ______ |
| 4. The fourth subnet: network, usable range, broadcast | ______ |
| 5. Same-subnet test on `.50` and `.77` | ______ |

> [!question] Fill in steps 2 to 5  
> Work them out on paper first, then check.

> [!check]- Answer & Why  
> 2. **Prefix.** $n = 32 - 5 = 27$, so each subnet is a `/27` (mask `255.255.255.224`).  
> 3. **Count and size.** $2^{27-24} = 8$ subnets, each a block of $2^5 = 32$ addresses (also $256 - 224 = 32$). Network addresses: `.0`, `.32`, `.64`, `.96`, `.128`, `.160`, `.192`, `.224`.  
> 4. **Fourth subnet.** `198.51.100.96/27`, usable `.97`–`.126`, broadcast `.127`. It starts at 96 because the first subnet starts at 0, so the fourth starts at $3 \times 32$.  
> 5. **Same-subnet test.** `50` = `00110010` AND `11100000` = `00100000` = 32. `77` = `01001101` AND `11100000` = `01000000` = 64. The results are 32 and 64, so they are **different subnets**. Seeing which block each lies in confirms it: 50 is in `.32`–`.63` and 77 is in `.64`–`.95`.

### Boundary Conditions & Failure Modes

- **Shared first three octets prove nothing.** Whenever the prefix is longer than `/24`, the boundary cuts through the fourth octet. A prefix shorter than `/24` also fails the shortcut: with `/23`, `203.0.113.5` and `203.0.114.5` *differ* in the third octet, yet that is not what decides the answer. Always run the AND.
- **Two hosts that disagree about the mask.** The test assumes both use the same prefix. If A thinks `/24` and B thinks `/26`, each reaches a different verdict about the other, and communication fails in confusing, one-directional ways. Compare the configured masks first.
- **The "minus 2" rule has limits.** For `/31`, the formula gives $2^1-2 = 0$, and for `/32` it gives $-1$. By convention a `/31` is used on two-ended point-to-point links with both addresses usable, and a `/32` names a single host. Treat these as special cases, not as formula failures.
- **Adjacent is not mergeable.** The merge needs equal sizes *and* alignment on the larger block's boundary. Consider `203.0.113.0/24` and `203.0.114.0/24`. The third octets are `113` = `01110001` and `114` = `01110010`. ANDing with the `/23` third-octet mask `254` gives `112` and `114`, so they differ and cannot merge. The pair `203.0.112.0/24` + `203.0.113.0/24` can.
- **Over-summarizing.** A summary that includes addresses you don't own claims traffic that belongs elsewhere. Check that the summary's size equals the sum of the parts.
- **Rounding up wastes space.** Needing 31 hosts forces a `/26` (62 usable), not a `/27` (30). Equal-size splitting wastes addresses by design.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem and transfer  
> **A.** Are `203.0.113.37/28` and `203.0.113.44/28` on the same subnet?
>
> **B.** Split `203.0.113.0/24` into equal subnets of at least 12 hosts each. What prefix, how many subnets, and what is the network address of the last one?
>
> **C. (Transfer)** You own three subnets: `203.0.113.0/26`, `203.0.113.64/26`, and `203.0.113.128/26`. You want to advertise as few prefixes as possible without claiming any address you don't own. What is the result? Why not a single `/24`?

> [!check]- Answer & Why  
> **A. Same subnet.** `/28` mask is `255.255.255.240` (`11110000`). `37` = `00100101` → `00100000` = 32. `44` = `00101100` → `00100000` = 32. Both are in `203.0.113.32/28`.
>
> **B.** $2^3-2 = 6 < 12$ and $2^4-2 = 14 \ge 12$, so $h=4$ and $n = 28$. Number of subnets: $2^{28-24} = 16$, each a block of 16. The last starts at $15 \times 16 = 240$: **`203.0.113.240/28`**.
>
> **C. Two prefixes: `203.0.113.0/25` and `203.0.113.128/26`.** The first two blocks are the two halves of `203.0.113.0/25` (as in Worked Example 3). The third, `.128/26`, would need its sibling `.192/26` to merge into a `/25`, and you don't own `.192/26`. A single `/24` would claim `.192`–`.255` too, so it over-summarizes. The test: 192 addresses owned, 256 claimed.

### Retention Anchors

| Situation | Trigger | Action |
| --- | --- | --- |
| "Same subnet?" | Two addresses, one prefix | AND both with the mask; compare network addresses |
| "How many hosts?" | A prefix `/n` | $2^{32-n} - 2$ (normal case) |
| "Which prefix for $H$ hosts?" | A target host count | Smallest $h$ with $2^h - 2 \ge H$, then $n = 32 - h$ |
| "Split this block" | `/m` into `/n` | $2^{n-m}$ subnets; network addresses step by $2^{32-n}$ |
| "Merge these two" | Same length $n$ | AND both with the `/(n-1)` mask; merge only if equal |

**Invariants.**

- Network address = host bits all `0`. Broadcast = host bits all `1`.
- Every subnet starts at a multiple of its own block size.
- A summary's size must equal the total of the parts it replaces.

**Error traps.**

- Reading a bigger prefix number as a bigger network (it is the opposite).
- Comparing octets by eye instead of ANDing.
- Forgetting the "−2" when reporting usable hosts, or applying it to `/31` and `/32`.
- Merging blocks that are adjacent but straddle the larger block's boundary.
