## Chapter 7 Synthesis: Transport Foundations: Ports, UDP, and Reliable-Delivery Principles

The chapter in one line: **ports get data to the right socket, UDP adds little beyond that, and reliability has to be built from ACKs, timers and sequence numbers, then made fast with windows.**

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    IP["IP: best-effort delivery to a host"] --> PORT["Ports: name an endpoint inside the host"]
    PORT --> DEMUX["Demultiplexing: match the packet to a socket"]
    DEMUX --> UDP["UDP: ports, length, checksum"]
    UDP --> DROP["Bad checksum: silent discard"]
    UDP --> GAP["No ACK, no ordering, no retransmission"]
    DROP --> FAIL["Failures: loss, corruption, duplication, reordering, delay"]
    GAP --> FAIL
    FAIL --> SILENCE["Sender hears nothing and cannot tell why"]
    SILENCE --> TIMER["Timer expires: retransmit"]
    TIMER --> DUP["Retransmission can create duplicates"]
    DUP --> SEQ["Sequence numbers, and re-ACK repeats"]
    SEQ --> SAW["Stop-and-wait: correct under its failure model"]
    SAW --> IDLE["Large RTT leaves the link mostly idle"]
    IDLE --> WIN["Sliding window: many unACKed packets"]
    WIN --> GBN["Go-Back-N: simple receiver, more resending"]
    WIN --> SR["Selective repeat: buffering receiver, less resending"]
```

### Side-by-Side Discrimination Table

| Confusable pair | First concept | Second concept | Failure if you mix them up |
| --- | --- | --- | --- |
| **Port vs socket** | Port: a 16-bit number in the header | Socket: a kernel endpoint with addresses and ports | Thinking one server port can serve only one client |
| **Well-known vs ephemeral port** | Fixed, so clients can find a service | Temporary, so each conversation gets a unique key | Running out of client ports when one destination is fixed |
| **Connection-style server vs unconnected UDP server** | A listener plus one socket per conversation | One socket receives from everyone; `recvfrom` reports the sender | Waiting for a per-client UDP socket that never appears |
| **IPv4 header checksum vs UDP checksum** | Covers the IP header only; recomputed at each hop | Covers UDP header, payload and pseudo-header, end to end | Assuming the IP checksum protects your data |
| **Detection vs recovery** | Checksum: notices many errors, then discards | Timer and resend: gets the data there | Expecting UDP to repair or resend a damaged datagram |
| **`sendto` returned vs ACK vs application reply** | `sendto`: handed to the kernel. ACK: the receiving transport logic got it | Application reply: the action was carried out (if it says so) | Reporting "done" when nothing has happened yet |
| **Timer vs sequence number** | Timer: decides *when* to resend | Sequence number: identifies *what* was resent | Performing the same action twice |
| **Stop-and-wait vs pipelining** | Simple; fine when $\text{RTT}$ is small compared with $L/R$ | Needed when $\text{RTT}$ is large compared with $L/R$ | Buying a faster link that stays idle |
| **Go-Back-N vs selective repeat** | Saves receiver memory; resends from the loss onward | Saves bandwidth; receiver buffers up to $W$ packets | Tracing a loss with the wrong resend rule |
| **Sequence space for GBN vs SR** (no reordering) | GBN needs at least $W+1$ numbers | SR needs at least $2W$ numbers | Accepting an old packet as a new one |

### Interleaved Practice Set

> [!question] 1. Same port, two clients, one missing reply  
> A UDP server uses one unconnected socket on port 5300. Clients `10.0.0.5:51000` and `10.0.0.6:51000` each send a request.
>
> 1. Do the two clients collide?
> 2. The first client hears nothing and resends. What could have happened?
> 3. What must the request carry so that the server does not act twice?

> [!check]- Answer & Why
>
> 1. **No.** Both datagrams reach the same socket, but `recvfrom` reports different source IP addresses, so the server can reply to each correctly.
> 2. The request was lost or discarded, the reply was lost or discarded, or something is just slow. The client cannot tell which.
> 3. A **request ID** that stays the same across retries. The server records it together with the client's identity, and on a repeat it resends the reply without redoing the action.

> [!question] 2. The oversized reading  
> A sensor sends 3000 bytes of data in one UDP datagram over IPv4 with a 1500-byte MTU and a 20-byte IP header. Each packet on the wire is lost independently with probability 2%.
>
> 1. What value is in the UDP length field?
> 2. How many IP fragments are sent?
> 3. What is the chance the datagram arrives?
> 4. What does the receiving application get if one fragment is lost?

> [!check]- Answer & Why
>
> 1. $3000 + 8 = 3008$.
> 2. Each fragment carries up to $1500 - 20 = 1480$ bytes of IP payload. $3008 = 1480 + 1480 + 48$, so **3 fragments**.
> 3. All three must survive: $0.98^3 \approx 94.1\%$.
> 4. **Nothing.** UDP delivers a whole datagram or none of it.
>
> A better design sends three smaller datagrams (at most 1472 data bytes each), each with a sequence number. The chance that all arrive on the first try is about the same, but now only the missing piece needs resending.

> [!question] 3. The disappointing upgrade  
> A file tool runs over UDP with its own sliding window. $R = 10$ Mbps, $\text{RTT} = 100$ ms, $L = 1250$ bytes, $W = 20$. Assume no loss.
>
> 1. What is the utilization?
> 2. The link is upgraded to 100 Mbps. What happens to throughput?
> 3. What window would fill the original 10 Mbps link?

> [!check]- Answer & Why
>
> 1. $L = 10{,}000$ bits, so $L/R = 1$ ms. Utilization is $W$ times the stop-and-wait value (capped at 1): $U = 20 \times \frac{1}{101} \approx 19.8\%$.
> 2. It barely moves. Before: $200{,}000 \text{ bits} / 101 \text{ ms} \approx 1.98$ Mbps. After: $200{,}000 / 100.1 \text{ ms} \approx 2.00$ Mbps. The window and RTT are the limit, not the link.
> 3. $W = \frac{\text{RTT}}{L/R} + 1 = 100 + 1 = 101$ packets.

> [!question] 4. One bad checksum, two protocols  
> $W = 4$. The sender transmits packets 0, 1, 2 and 3. Packet 1 is discarded because of a bad checksum. The ACK for 0 arrives, and the sender transmits packet 4. Packets 2, 3 and 4 arrive intact, and no ACKs are lost.
>
> When packet 1's timer expires, what has the receiver done, and what is resent under GBN and under SR?

> [!check]- Answer & Why  
> To the sender, a checksum discard looks exactly like loss.
>
|  | GBN | SR |
| --- | --- | --- |
| Receiver with 2, 3, 4 | Discards them and re-ACKs 0 | Buffers them and ACKs each |
| Sender resends | 1, 2, 3, 4 | 1 only |
| After packet 1 arrives | Delivers it, then needs 2, 3, 4 to arrive again | Delivers 1, 2, 3, 4 in order |
>
> In both, the window is stuck at 1–4 until packet 1 is acknowledged, so packet 5 cannot be sent.

### Novel Transfer Challenge

> [!question] The remote pumping station  
> A controller talks to a water pump over a satellite link using UDP: $\text{RTT} = 600$ ms, $R = 1$ Mbps. Assume the link can lose packets but does not reorder them.
>
> **Part A.** The controller sends "add 50 litres" with sequence number 0. The pump runs, but the reply is lost. The controller restarts, gets a new ephemeral port, and resends the command. The pump identifies duplicates by (source IP, source port, sequence number). What goes wrong, and how would you fix it?
>
> **Part B.** The station must then upload 1000 log records, one 1000-byte packet each. Compare stop-and-wait with a full window, choose GBN or SR, and give a safe sequence number size in bits.

> [!check]- Answer & Why  
> **Part A: the pump adds 100 litres.** The new source port makes the retry look like a new conversation. A port identifies an endpoint for now, not a device or a command.
>
> - Give each command a unique ID tied to a stable device ID.
> - The controller saves the ID *before* first sending, so a restart reuses it.
> - The pump keeps a lasting record of commands it has carried out.
> - The reply should report the pump's result. A bare receipt ACK does not show that water moved.
>
> Restarting a counter at 0 is also risky: if the port happened to stay the same, a genuinely new command could be ignored as a repeat.
>
> **Part B** (ignoring header overhead and transmission time of ACKs):
>
> - $L/R = 8000 / 10^6 = 8$ ms.
> - **Stop-and-wait:** $U = 8/608 \approx 1.3\%$. The upload takes $1000 \times 0.608 = 608$ s, about 10 minutes.
> - **Full window:** $W = 600/8 + 1 = 76$. With no loss, the upload takes about $1000 \times 8 \text{ ms} + 600 \text{ ms} = 8.6$ s.
> - **Choose SR.** One loss under GBN can force up to 76 packets to be resent. SR resends the missing one, at the cost of about 76 kB of receiver buffer.
> - **Sequence numbers:** SR needs at least $2 \times 76 = 152$, so **8 bits** (256 values) is enough.
