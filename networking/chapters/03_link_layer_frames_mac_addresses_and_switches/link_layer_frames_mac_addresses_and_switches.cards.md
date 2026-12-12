---
deck: Learning::networking
tags: [weave, ch03]
status: draft
---

Q: [Ch3 / Framing] Why does a receiver need a start-of-frame delimiter if the preamble has already locked its clock?
A: Clock lock gives bit timing, but not which bit begins the frame. The SFD marks that exact boundary.
Extra: The receiver may join partway through the preamble, so counting preamble bits isn't reliable.

---

Q: [Ch3 / Framing: Sizes] An application hands down 1 byte of payload for an untagged Ethernet frame. How many padding bytes are added?
A: 45 bytes.
Extra: The 64 B minimum minus 18 B of header and FCS requires at least 46 B of payload.

---

Q: [Ch3 / Framing: Wire time] How long does a minimum-size frame occupy a 100 Mbit/s link, including preamble, SFD and gap?
A: 6.72 µs, from (8 + 64 + 12) × 8 = 672 bits.
Extra: The preamble, SFD and gap consume link time even though they aren't counted in the frame size.

---

Q: [Ch3 / Frame vs Packet] A packet crosses two routers. Why do its source and destination MAC addresses change along the way?
A: A MAC header serves only one link, so each router removes the old frame and builds a new one.
Extra: IP addresses normally stay end to end, with NAT as a common exception.

---

Q: [Ch3 / Ethernet header] A NIC has accepted a frame. Which header field decides which protocol code receives the payload?
A: EtherType.
Extra: Destination MAC decides acceptance. EtherType decides dispatch, for example `0x0800` to IPv4 and `0x0806` to ARP.

---

Q: [Ch3 / MAC flags] What do the flags in a MAC beginning `da:` tell you?
A: It is a unicast, locally administered address.
Extra: `0xda & 0x01 = 0` means unicast, and `0xda & 0x02 ≠ 0` means locally administered, so a vendor lookup is meaningless.

---

Q: [Ch3 / MAC identity] Why is a source MAC address weak proof of which device sent a frame?
A: It is software-supplied bytes that the sender can change or fake.
Extra: A MAC is a location label on the link, not an authenticated identity.

---

Q: [Ch3 / CRC: Sender] Using textbook CRC with generator `1011`, what remainder is attached to message `1101`?
A: `001`
Extra: Divide `1101000` by XOR. Three zeros are appended because the generator has degree 3.

---

Q: [Ch3 / CRC: Response] A switch finds a bad FCS on a received Ethernet frame. What recovery does the link layer perform?
A: None. It drops the frame, and any retransmission is left to a higher layer.
Extra: This applies to wired Ethernet. Wi-Fi does retry at the link layer when no ACK arrives.

---

Q: [Ch3 / CRC vs Authentication] Why can an attacker alter a frame and still have it pass the CRC check?
A: CRC uses no secret, so the attacker can recompute a valid FCS.
Extra: CRC detects accidental damage. Detecting deliberate tampering needs cryptographic authentication.

---

Q: [Ch3 / CSMA/CD] Why must a half-duplex Ethernet sender still be transmitting when news of a distant collision returns?
A: Otherwise it could not associate the collision with its frame and would not retransmit it.
Extra: The 512-bit minimum transmission covers the permitted round-trip collision window.

---

Q: [Ch3 / Domains: Switch vs Router] A broadcast reaches a switch and then a router interface. Which device keeps it from reaching the next network?
A: The router.
Extra: A switch splits collision domains but floods broadcasts within the VLAN.

---

Q: [Ch3 / Duplex] A supposedly point-to-point switched link shows late collisions. What configuration fault should you suspect?
A: A duplex mismatch.
Extra: The half-duplex end reads the other end's simultaneous transmission as a collision, while the full-duplex end often records FCS errors or runts.

---

Q: [Ch3 / Switch learning] Why does a switch build its MAC table from source addresses rather than destination addresses?
A: The source proves where that address was just seen: behind the arrival port.
Extra: A destination says where the sender wants the frame to go, not where that device is.

---

Q: [Ch3 / Filter vs Flood] Hosts A and B share a hub on switch port 1, and the switch knows both. A sends to B. What does the switch do?
A: It filters the frame, forwarding it nowhere.
Extra: The destination is on the arrival port, and the hub has already delivered the signal to B.

---

Q: [Ch3 / Table aging] Why is it safe for a switch to forget an old MAC table entry?
A: An unknown destination is flooded, so the frame can still reach the host.
Extra: The cost is temporary extra traffic until the switch sees that source again.

---

Q: [Ch3 / VLAN boundary] Two hosts on one switch are in different VLANs. What kind of device is needed for IP traffic between them?
A: A layer-3 device, such as a router or layer-3 switch.
Extra: Each VLAN is a separate broadcast domain, even on shared hardware.

---

Q: [Ch3 / 802.1Q decoding] A frame has `81 00 a0 14` at offsets 12–15. What is its VLAN ID?
A: 20
Extra: Only the low 12 bits of `0xa014` hold the VLAN ID. The upper bits carry priority and drop eligibility.

---

Q: [Ch3 / Access vs Trunk] Why does a link carrying several VLANs between switches normally add tags?
A: The receiving switch needs to know which VLAN each frame belongs to.
Extra: An access port serves one VLAN and normally faces a host untagged. A trunk may also carry one untagged native VLAN.

---

Q: [Ch3 / Broadcast storm] Why can a broadcast frame circulate indefinitely in a switched loop, unlike a looping IP packet?
A: Ethernet has no TTL to expire it.
Extra: Switches forwarding at layer 2 don't decrement the IP TTL, and flooding can multiply the copies.

---

Q: [Ch3 / Spanning tree] Four switches are fully meshed with six links. How many links remain active in one spanning tree?
A: 3
Extra: A tree connecting N switches has N−1 links. The redundant links are held as standby.

---

Q: [Ch3 / Wi-Fi ACK] Why does a Wi-Fi sender rely on an ACK instead of detecting collisions while transmitting?
A: Its own transmission overwhelms incoming signals, and it can't observe conditions at the receiver.
Extra: A missing ACK shows that success wasn't confirmed, not why. The data or the ACK may have been lost.

---

Q: [Ch3 / Wi-Fi rate] Why can lowering the Wi-Fi data rate increase throughput on a noisy link?
A: A sufficiently higher success probability can outweigh sending fewer bits per second.
Extra: As a rough model, effective throughput follows rate × success probability, before protocol overhead.

---

Q: [Ch3 / RSSI vs SNR] A client shows a strong signal but has many retries. Why is that possible?
A: Noise or interference can be high, or the channel or reverse direction can be poor.
Extra: RSSI measures received signal strength, not overall link quality.

---

Q: [Ch3 / Association vs IP] A laptop is associated with an AP but has no IP address. What has succeeded?
A: Link-layer joining to the AP.
Extra: IP configuration is a later, separate step, such as DHCP.

---

Q: [Ch3 / Diagnosis: VLAN] Two hosts meant to share an IP subnet have green link lights, but ARP requests from one never reach the other. What should you check first?
A: VLAN membership on their access ports and any trunks between them.
Extra: A green light says nothing about whether both ports are in the same broadcast domain.

---

Q: [Ch3 / Diagnosis: Loop vs Duplicate MAC] One MAC moves between switch ports. What accompanying symptom points to a loop rather than only a duplicate address?
A: A surge of repeated broadcast traffic, often with many MAC addresses flapping.
Extra: A duplicate MAC usually affects one address and needn't produce a broadcast storm.

---

Q: [Ch3 / Diagnosis: Capture point] A host's capture doesn't show unicast traffic between two other switched hosts. Why isn't that evidence the traffic is absent?
A: The switch normally doesn't send that traffic to the capturing host's port.
Extra: Capture on an endpoint, a mirrored port or a network tap.
