---
deck: Learning::networking
tags: [weave, ch04]
status: draft
---

Q: [Networking / Ch04 / IPv4 as 32-bit numbers] Why can you convert a dotted-decimal address to binary one octet at a time and simply concatenate the results?
A: Each octet is a fixed 8-bit field, so the address is a 4-digit number in base 256 and each digit maps to exactly 8 bits.
Extra: Keep all eight digits per octet (pad with leading zeros), or the concatenation shifts every later bit.

---

Q: [Networking / Ch04 / IPv4 as 32-bit numbers] Why does 10.0.0.255 + 1 equal 10.0.1.0 and not 10.0.0.256?
A: The octets are digits of one 32-bit integer, so a carry crosses the dot like any other digit carry.
Extra: Treating octets as independent numbers is the refuted model.

---

Q: [Networking / Ch04 / IPv4 as 32-bit numbers] Why does a router's table grow with the number of networks rather than the number of devices?
A: Hosts on one network share leading bits, so one entry matching that prefix covers all of them.
Extra: This works only because the address carries location in its leading bits.

---

Q: [Networking / Ch04 / IPv4 as 32-bit numbers] MAC vs IP: what do the leading bits of each address identify?
A: MAC leading bits identify the vendor, which says nothing about location (flat). IP leading bits identify the network (hierarchical, location-bearing).
Extra: A flat MAC space would force a switch-style entry per device; the IP hierarchy is what lets routers summarize.

---

Q: [Networking / Ch04 / IPv4 as 32-bit numbers] Can the network/host boundary fall inside an octet? Give a case.
A: Yes. 172.16.5.130 can be cut mid-third-octet (for example, /20), so the network part ends partway through the 5.
Extra: The dots are a notation convenience, not a structural boundary.

---

Q: [Networking / Ch04 / Prefixes and masks] You see `/26`. Which octet holds the split, and what is the minimum conversion work?
A: The 4th octet (26 = 3×8 + 2). Convert only that octet and keep its top 2 bits as network.
Extra: The first three octets are entirely network, so they pass through unchanged.

---

Q: [Networking / Ch04 / Prefixes and masks] Why does ANDing an address with the mask give the network address?
A: Mask 1-bits keep the address bit and 0-bits force it to 0, so the host bits are cleared.
Extra: The mask is a stencil that blanks the host part; it hides nothing from the network part.

---

Q: [Networking / Ch04 / Prefixes and masks] Find the network and broadcast addresses of 192.168.10.77/26.
A: Network 192.168.10.64, broadcast 192.168.10.127.
Extra: 77 = 01001101; keeping the top 2 bits gives 01000000 = 64, and setting the 6 host bits to 1 gives 64 + 63 = 127.

---

Q: [Networking / Ch04 / Prefixes and masks] What does the 26 in `/26` count, and why is "26 hosts" wrong?
A: It counts network bits. Hosts come from the remaining 6 bits: 2⁶ − 2 = 62.
Extra: The prefix describes the network part; host capacity is determined by what is left over.

---

Q: [Networking / Ch04 / Prefixes and masks] Is `.0` always a network address and `.255` always a broadcast address? Give a counterexample.
A: No. In 10.0.0.0/23 (10.0.0.0 to 10.0.1.255), 10.0.0.255 and 10.0.1.0 are ordinary usable hosts.
Extra: Network and broadcast are defined by the host bits being all 0 or all 1, not by the last octet's value.

---

Q: [Networking / Ch04 / Prefixes and masks] In Python, why must you write `~mask & 0xFFFFFFFF` to get the wildcard (host-bit) mask?
A: Python integers are unbounded, so `~` yields a negative number; ANDing with 0xFFFFFFFF restricts the result to 32 bits.
Extra: Forgetting this gives a negative or oversized value instead of the host-bit pattern.

---

Q: [Networking / Ch04 / Subnet arithmetic] Are 10.1.4.200 and 10.1.5.10 on the same subnet under /23?
A: Yes. Both AND to 10.1.4.0, since 4 and 5 differ only in the last bit of the third octet, which /23 masks out.
Extra: Eyeballing "4 ≠ 5" would give the wrong answer; always AND on the split octet.

---

Q: [Networking / Ch04 / Subnet arithmetic] A site needs 500 hosts. Which prefix is the smallest that fits?
A: /23, since 2⁹ − 2 = 510 ≥ 500, while 2⁸ − 2 = 254 falls short.
Extra: Find the smallest h with 2ʰ − 2 ≥ H, then n = 32 − h.

---

Q: [Networking / Ch04 / Subnet arithmetic] Does a larger prefix number mean a larger network?
A: No, the opposite. More network bits leave fewer host bits, so /27 is smaller than /24.
Extra: Each extra prefix bit halves the block.

---

Q: [Networking / Ch04 / Subnet arithmetic] Split a /24 into /27s. How many subnets, and how far apart are their network addresses?
A: 2³ = 8 subnets, with network addresses stepping by 2⁵ = 32 (.0, .32, .64, ...).
Extra: Borrowing k host bits multiplies the subnet count by 2ᵏ and divides the block size by 2ᵏ.

---

Q: [Networking / Ch04 / Subnet arithmetic] Why must every subnet start at a multiple of its own block size?
A: A network address has all its host bits 0, so the address is divisible by 2^(host bits), which is the block size.
Extra: A /27 can start at .32 but never at .16, which would force a 1 into a host bit.

---

Q: [Networking / Ch04 / Subnet arithmetic] Can 10.0.1.0/24 and 10.0.2.0/24 be merged into 10.0.0.0/23? Why or why not?
A: No. ANDing both with the /23 mask gives 10.0.0.0 and 10.0.2.0, which differ, so they straddle a /23 boundary.
Extra: Adjacent is not enough: both blocks must fall inside the same larger aligned block.

---

Q: [Networking / Ch04 / Subnet arithmetic] Why is the "−2" rule not applied to /31 and /32?
A: With only 1 host bit (/31) or none (/32) there is no room to reserve network and broadcast addresses. /31 gives two usable addresses (point-to-point) and /32 identifies a single host.
Extra: The −2 formula assumes a block big enough to hold both reserved addresses.

---

Q: [Networking / Ch04 / Subnet arithmetic] Why is summarizing three /26 blocks into one /24 unsafe?
A: A summary's size must equal the total of its parts. A /24 contains four /26s, so it would also advertise a fourth block you do not own.
Extra: Over-summarizing attracts traffic for addresses you cannot deliver.

---

Q: [Networking / Ch04 / Special-purpose space] Loopback `127/8` vs link-local `169.254/16`: how do they differ in scope?
A: 127/8 never leaves the host. 169.254/16 is valid only on the local link and is never routed beyond it.
Extra: Position on the scope ladder (host, then link, then organization, then carrier, then internet) says how far an address may travel.

---

Q: [Networking / Ch04 / Special-purpose space] A client shows 169.254.x.x. What does that tell you, and what do you check first?
A: It asked for an address and got no answer from DHCP. Check DHCP reachability and the VLAN before blaming the cable.
Extra: The OS self-assigned the address after the DHCP request timed out.

---

Q: [Networking / Ch04 / Special-purpose space] Why does the RFC 1918 middle block end at 172.31 instead of 172.255?
A: It is 172.16/12: 12 fixed bits leave 4 free bits in the second octet, covering 16 to 31 (2²⁰ addresses).
Extra: Block size is 2^(32 − n): 2²⁴ for 10/8, 2²⁰ for 172.16/12, 2¹⁶ for 192.168/16.

---

Q: [Networking / Ch04 / Special-purpose space] An organization plans 300 separate /24 subnets internally. Which RFC 1918 block fits, and which does not?
A: 10/8 (65,536 /24s) or 172.16/12 (4,096 /24s) fits. 192.168/16 holds only 256 /24s.
Extra: Number of /24s = 2^(24 − n) for a /n block.

---

Q: [Networking / Ch04 / Special-purpose space] A service listens only on 127.0.0.1. Why can't another machine reach it, and what is the fix?
A: Loopback traffic never leaves the host. Bind the service to 0.0.0.0 (or a specific interface address) instead.
Extra: Binding to 0.0.0.0 on a public interface also exposes it, so firewall appropriately.

---

Q: [Networking / Ch04 / Special-purpose space] What does 0.0.0.0 mean as a source address vs as a listen address?
A: As a source, "I have no address yet" (for example, a DHCP request). As a listen address, "all of my addresses."
Extra: Same bits, but the meaning depends on the role the address plays.

---

Q: [Networking / Ch04 / Special-purpose space] If private addresses work fine internally, why can't they reach the internet directly?
A: Internet routers do not route them, so they need NAT at the border to translate to a public address.
Extra: Private is not isolated: the limit is the border, not the inside.

---

Q: [Networking / Ch04 / Special-purpose space] Your router's WAN address is in 100.64/10. What does that imply for hosting a service?
A: A carrier NAT sits above you, so inbound connections and port forwarding from the internet will not reach your router.
Extra: Use an outbound tunnel or ask the ISP for a public address.

---

Q: [Networking / Ch04 / Special-purpose space] Which address range is multicast, how can you spot it in binary, and who receives it?
A: 224.0.0.0/4 (first bits 1110, so 224 to 239). It names a group, and only hosts that joined that group receive it.
Extra: Unlike broadcast, non-members are not interrupted.
