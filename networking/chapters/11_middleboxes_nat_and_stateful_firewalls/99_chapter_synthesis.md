## Chapter 11 Synthesis: Middleboxes: NAT and Stateful Firewalls

This sheet ties the three units together. NAT and firewalls both keep a **remembered flow**. Diagnosis is the skill of working out which remembered flow a packet did or didn't match. Try the problems before opening the answers.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
  A["Private source address<br/>no route back"] --> B["Edge router substitutes<br/>its public address"]
  C["Many inside hosts<br/>one public IP"] --> D["Port must be rewritten<br/>and remembered"]
  B --> E["Translation row:<br/>protocol, inside IP:port,<br/>public IP:port, remote peer"]
  D --> E
  E --> F["Reply arrives: look up by<br/>protocol + public port,<br/>rewrite destination"]
  B --> I["Headers edited,<br/>payload not"]
  I --> J["Addresses typed inside data leak<br/>e.g. FTP data connection"]
  K["CGNAT: many customers<br/>behind one carrier address"] --> C
  K --> L["No inbound mappings you control<br/>shared budget of 65,536 ports"]
  G["Unsolicited packet:<br/>no row, no forward rule"] --> H["Not delivered inside<br/>NAT is not a security control"]
  L --> G

  M["Outbound NEW packet<br/>hits an ACCEPT rule"] --> N["Flow entry keyed by 5-tuple"]
  N --> O["Reply labeled ESTABLISHED<br/>allowed with no extra rule"]
  N --> R["Every packet either way<br/>resets the timer"]
  R --> S["Idle longer than T:<br/>entry expires"]
  S --> T["Connection stalls while both<br/>ends still think it is open"]
  P["Outside-originated NEW packet<br/>no allow rule matches"] --> Q["Default deny:<br/>DROP = slow timeout<br/>REJECT = fast refusal"]
  J --> P
  N -.->|"same idea: a remembered flow"| E

  U["Diagnose: capture on BOTH sides,<br/>match by sequence number"] --> V["Reply faster than ping time:<br/>injected RST or REJECT nearby"]
  U --> W["Worked until idle, then died:<br/>compare gap with timeout"]
  U --> X["Packet on one side only:<br/>dropped or created in between"]
  Q --> V
  T --> W
  H --> X
```

**How to read it:** the top cluster is NAT, the middle cluster is the firewall, and the bottom row is how you tell which one hurt you. The dotted line is the chapter's big idea: both devices only trust flows they saw begin.

### Side-by-Side Discrimination Table

| Pair | Use / read it as | How to tell them apart | Typical failure mode |
| --- | --- | --- | --- |
| **Stateless filter** vs **stateful tracker** | Stateless judges each packet alone from its header. Stateful also asks "does a remembered flow explain this packet?" | A stateless filter needs a separate rule for return traffic. A tracker lets replies through because the outbound ACCEPT created an entry. | Stateless: an extra source-port rule reopens a hole. Stateful: if the entry expires, later packets look NEW and get dropped. |
| **NAT row** vs **firewall flow entry** | A NAT row *rewrites* addresses and ports. A firewall entry *labels* a flow so a verdict can be reached. | The NAT row holds the public IP:port. The firewall entry holds the 5-tuple. Inbound NAT lookup uses (protocol, public port). | Both can be missing after an idle gap, and then the reply goes nowhere. |
| **NEW** vs **ESTABLISHED** vs **RELATED** | NEW could start a flow. ESTABLISHED is a flow seen both ways. RELATED is explained by a flow, such as an ICMP error quoting it. | Ask: did I see this flow begin, and has the other side answered? | An outside-originated NEW packet matches no allow rule, so default deny drops it. |
| **DROP** vs **REJECT** | DROP is silent. REJECT sends back an immediate refusal. | The client sees a slow timeout (DROP) or an immediate "refused" (REJECT). | Fast "refused" from a REJECT rule gets misread as "the server said no". |
| **Real server RST** vs **injected RST** | A real RST takes at least one round trip to the server. | Compare the arrival time with the ping time to the server, and check whether the far-side capture shows the SYN at all. | Blaming the server when a closer device answered. |
| **Rule drop** vs **idle expiry** | A rule drop fails from the first packet. Idle expiry works first, then dies after a quiet gap. | Does it ever work? Does the gap match the timeout $T$? | Fixing rules when the real fix is a keepalive shorter than $T$. |
| **NAT** vs **security control** | NAT happens to leave unsolicited packets undelivered because there is no row. A firewall *deliberately* allows or blocks. | Ask whether someone wrote a rule or it is just a side effect. | Trusting NAT as protection. A lenient router may forward stray packets, and a port-forward opens a door. |
| **Home NAT** vs **CGNAT** | Home NAT is a router you control. CGNAT is carrier gear shared by many customers. | Is your router's "public" address actually public, or does it sit in the carrier's range? | Port forwards on your router do nothing because the carrier NAT is in front. |
| **Broad rule above specific rule** | Rules are read top to bottom and the first match wins. | Look at the order, not just the content. | The broad ACCEPT *shadows* the specific DROP below it, which never fires. |
| **TCP vs UDP vs ping** | Protocol is part of the key because the port spaces are separate. Ping has no ports, so routers use the ICMP echo identifier. | Check which key the device uses for the protocol in question. | Assuming a TCP rule or row covers UDP. |

### Interleaved Practice Set

> [!question] **Problem 1: The game that dies at the pause menu**  
> A player on a home network (private address, router with NAT and a stateful firewall) is in a UDP game. If they pause for about 45 seconds, the game stops receiving anything from the server and never recovers. Quick pauses are fine. The router's UDP idle timeout is 30 seconds.  
> **(a)** What happened inside the router? **(b)** Why doesn't the server's next packet get through? **(c)** What would you capture to confirm it, and where? **(d)** What is the fix?

> [!check]- Answer & Why  
> **(a)** No packet crossed the router in either direction for 45 s, longer than $T = 30$ s, so $t_{expire} = t_{last} + T$ passed. The NAT row and firewall entry were removed. UDP never closes, so the timer is the only thing that cleans up state.  
> **(b)** The server still sends to the old public IP:port. With no row there is no inside host to choose, and the packet is NEW and outside-originated, so default deny drops it. Both ends still think the "connection" is open, which is the stall pattern.  
> **(c)** Capture on both sides. The far side (server end) should show packets leaving for the old public port after the gap. The near side (inside LAN) should show nothing arriving. Compare the idle gap with the device's timeout.  
> **(d)** Send a keepalive more often than $T$, for example every 15 s. A client that sends a fresh outbound packet will also create a new row, but likely with a different public port, so the server must learn the new one.

> [!question] **Problem 2: Two laptops, one public address**  
> Laptop A (192.168.1.10) and Laptop B (192.168.1.20) both open TCP connections from source port 50000 to 198.51.100.7:443. The router's public IP is 203.0.113.5. It picks public ports 40001 for A and 40002 for B.  
> **(a)** Why can't the router just keep port 50000 for both? **(b)** A reply from 198.51.100.7:443 arrives addressed to 203.0.113.5:40002. What does the router do? **(c)** Then a SYN from a *different* outside host, 198.51.100.99, arrives addressed to 203.0.113.5:40001. What happens, and what should you conclude about NAT as protection? **(d)** Besides addresses and ports, what else changes on every translated packet?

> [!check]- Answer & Why  
> **(a)** Both would share one public IP, and replies to port 50000 could not be told apart. The port must be rewritten and remembered per flow.  
> **(b)** Look up (TCP, 40002), find B's row, rewrite the destination to 192.168.1.20:50000, and forward it inside. A's connection is unaffected.  
> **(c)** The (protocol, port) lookup finds A's row, but the remote peer doesn't match. A strict router drops it, and a firewall sees a different 5-tuple, so it is NEW, outside-originated, and denied by default. A lenient router might still forward it. Router strictness varies, so NAT is **not** a security control. Deliberate allow-or-block rules do that job.  
> **(d)** TTL drops by 1, and the IP checksum and TCP checksum are recomputed. This is the intended exception to the rule that addresses and ports stay the same per hop.

> [!question] **Problem 3: "Connection refused" in 3 milliseconds**  
> From an office PC you run `ssh server`. You get "Connection refused" almost instantly, about 3 ms. `ping` to the same server takes 80 ms. The admin checks the server's log and finds nothing, and concludes "the client never sent anything." What is wrong with the reasoning, and what do you do next?

> [!check]- Answer & Why  
> A real answer from the server cannot arrive in 3 ms when the round trip is 80 ms, so something **closer** answered. That is an injected RST or a firewall REJECT rule. (A DROP would have produced a slow timeout, not a fast refusal.) The empty server log is also not proof that the client never sent. It only shows the packet didn't reach the server, which fits a middlebox consuming it.  
> Next steps: capture on **both** sides and match packets by sequence number (`tcpdump -nS`), not by address. If the SYN leaves the near side but never appears on the far side, and an RST appears near-side only, the device in between created that RST. A single capture can't tell you where the packet died.

> [!question] **Problem 4: FTP that logs in but won't list**  
> A user behind a NAT router with a default-deny stateful firewall connects to an FTP server (198.51.100.7:21) in active mode. Login works. The `ls` command hangs. In the capture on the inside, the client's control message reads `PORT 192,168,1,10,195,80`.  
> **(a)** What port does that PORT command announce? **(b)** Why does the data connection fail? **(c)** What would the far-side capture show for the same PORT message? **(d)** Name two fixes.

> [!check]- Answer & Why  
> **(a)** $195 \times 256 + 80 = 50000$, so the client is saying "connect back to me at 192.168.1.10, port 50000."  
> **(b)** NAT edits *headers*, not payload, so the private address typed inside the data leaks through. The server tries to reach an unroutable private address. Even if it used the public IP, its inbound SYN is outside-originated and NEW, with no row and no allow rule, so default deny drops it.  
> **(c)** The same text, `192,168,1,10,195,80`, unchanged. The invariant "every near-side packet appears on the far side, rewritten if NAT" holds for headers only. That unchanged payload is your evidence.  
> **(d)** Use **passive mode**, where the client opens both connections outbound, so both match NEW-then-ESTABLISHED. Alternatively, use a helper on the router that rewrites the payload and marks the data connection RELATED so it is allowed.

### Novel Transfer Challenge

> [!question] **The camera that goes deaf overnight**  
> You buy a home camera and want to watch it from your phone while travelling. Your ISP puts many customers behind one shared carrier address (CGNAT). You try a port forward on your own router to the camera, and it never works.  
> The camera maker's app does work, because the camera opens an outbound connection to the maker's cloud server, and your phone talks to the cloud. It runs fine all evening, but each morning the app shows "camera offline" until the camera is rebooted.  
> **(a)** Why does your port forward fail? **(b)** Why does the cloud design work at all? **(c)** Give a likely cause of the overnight failure and say how you would test it. **(d)** If your ISP offered IPv6, would that mean anyone could now reach the camera? Explain.

> [!check]- Answer & Why  
> **(a)** CGNAT means you don't control the device that holds the public address. A forward on *your* router only affects the inside of your own network, and the carrier's NAT has no row for unsolicited inbound traffic, so it is not delivered.  
> **(b)** The camera's outbound connection is an outbound NEW packet that gets ACCEPTed, creating a NAT row and a firewall entry. The cloud's packets back to the camera then match as replies (ESTABLISHED). The phone never needs to reach the camera directly.  
> **(c)** Overnight there is little traffic, so the connection sits idle longer than some device's timeout $T$ (the home router or the carrier NAT). The entry expires, but neither the camera nor the cloud sent a FIN or RST, so both still think it is open. The cloud's later messages arrive with no matching entry and are dropped. That is the "stall while both ends think it is open" pattern. To test it, capture on both sides of the suspect device. Check whether the last packet before "offline" was longer than a plausible timeout ago, and whether cloud packets after the gap show up on the far side only. Then try keepalives at intervals shorter than the shortest timeout on the path, and have the camera reconnect when it notices silence.  
> **(d)** No. IPv6 has enough addresses that translation is normally unnecessary, so CGNAT-style address sharing goes away. But a stateful firewall with default deny still drops outside-originated NEW packets, so unsolicited traffic is still blocked until someone writes a deliberate allow rule. This shows the chapter's key distinction. NAT's blocking was a side effect, and a firewall's blocking is a policy.
