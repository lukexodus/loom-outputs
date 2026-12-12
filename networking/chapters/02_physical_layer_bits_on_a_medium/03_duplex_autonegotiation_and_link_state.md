## Duplex, autonegotiation, and link state

### Advance Organizer

The previous unit (ch02.it02) showed that a medium has limits: attenuation and noise cap how fast bits can be recovered by sampling. Before any useful bits flow, the two ends of a cable must also agree on how they will use the channel: how fast, and whether both may talk at once. This unit covers that agreement and the three-state life of the connection it creates. You already know state machines (states, events, transitions, timeouts as events), and you will use one here.

**Terminology note.** A *network interface* is the cable socket plus the electronics behind it (hardware people often say "port"). It is not the *port number* that names a process. In this unit, "port" never means the number.

**Problem this solves:** if two ends silently disagree about the rules, the cable can look fine while performance collapses. Applications get blamed for faults that live below them.

---

> [!question] Entry Prediction  
> Computer A's interface is forced to "100 Mbit/s, full duplex" and does not negotiate. Switch-side equipment B is left on "automatic." The link light is on. A small test message gets through, but copying a large file crawls at a small fraction of 100 Mbit/s and sometimes stalls. Commit to a guess: what could cause *this* pattern (works for small things, fails under load) when both ends clearly see a signal?
>
> > [!check]- Answer & Why  
> > The two ends probably disagree about duplex. A forced end does not announce its settings, so the automatic end can sense the *speed* from the signal but cannot learn the *duplex* from it. It typically falls back to the safe assumption, half duplex. One end then talks whenever it likes while the other politely takes turns. Light traffic rarely overlaps, so small tests pass. Heavy two-way traffic overlaps constantly, and the data is damaged and lost. The rest of this unit builds the mechanism behind this.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: two kinds of conversation

- **Walkie-talkie:** one shared channel. If both people press "talk" at once, neither is understood. You must take turns. This is **half duplex**: data can travel in either direction, but only one direction at a time.
- **Telephone:** each person has their own speaking path. Both can talk and be heard at the same time. This is **full duplex**: both directions at once.

Full duplex is physically possible only when each direction has its own channel. For example, copper Ethernet at 100 Mbit/s uses one wire pair for each direction. Fiber links typically use one glass strand for each direction.

#### Representational: what the ends negotiate

Rather than require a person to configure both ends correctly, Ethernet over twisted pair lets the two interfaces **autonegotiate**. Each end sends a short burst of signal pulses before any data, announcing its capabilities. Each then picks the best option both support.

| Mode | Speed | Duplex | Priority (higher wins) |
| --- | --- | --- | --- |
| A | 1000 Mbit/s | full | highest |
| B | 100 Mbit/s | full | ↓ |
| C | 100 Mbit/s | half | ↓ |
| D | 10 Mbit/s | full | ↓ |
| E | 10 Mbit/s | half | lowest |

(The real standard ranks a few more modes. This subset is enough for the unit.)

**Worked Example 1: negotiation.**

- End X advertises {1000 full, 100 full, 100 half, 10 full, 10 half}.
- End Y (an older device) advertises {100 full, 100 half, 10 half}.

1. Find the modes both ends advertise: {100 full, 100 half, 10 half}.
2. Pick the highest-priority mode in that set: **100 full**.
3. Both ends apply the same rule to the same two lists, so both reach the same answer without a third party deciding.

The key point is that the ends agree because each can see what the other *announced*.

> [!question] Faded Example 1  
> End P advertises {1000 full, 100 full}. End Q advertises {100 half, 10 half}. Assuming both advertise normally, what happens?
>
> > [!check]- Answer & Why  
> > The two lists share no mode, so there is nothing to agree on. The ends cannot reach a working configuration. The link does not come up properly and stays in the "negotiating, then down" part of the state machine below. Negotiation can only select from capabilities both sides announced.

#### Abstract: the invariant

> **Autonegotiation invariant:** a working, matched configuration requires that both ends choose from the same announced lists, or that both are configured identically by hand. If one end stops announcing, the other end must *guess*, and a wrong guess is silent.

---

### The link as a state machine

A *link* at the physical layer is the working signal path between two interfaces. Its life is a small state machine.

```mermaid
stateDiagram-v2
    [*] --> Down
    Down --> Negotiating: signal detected
    Negotiating --> Up: modes agreed
    Negotiating --> Down: no common mode or timeout
    Negotiating --> Down: signal lost
    Up --> Down: signal lost
```

| Current state | Event | Next state |
| --- | --- | --- |
| Down | signal detected | Negotiating |
| Negotiating | modes agreed | Up |
| Negotiating | no common mode, or timeout | Down |
| Negotiating | signal lost | Down |
| Up | signal lost | Down |

**Link flapping** is not a fourth state. It is the machine cycling Down → Negotiating → Up → Down repeatedly. Each trip through Down discards whatever was in flight. Each renegotiation takes time. It is on the order of a second or more for twisted pair, depending on hardware [Inference: exact time varies by device].

A flapping link usually comes from a marginal channel. In the language of ch02.it02, the signal-to-noise ratio hovers near the edge of what sampling can recover, so the signal keeps crossing the "lost" threshold.

> [!question] Faded Example 2  
> A link sits at Up, then Down, then Up again every ~20 seconds. Which transitions in the table fire in one cycle, and what do users experience?
>
> > [!check]- Answer & Why  
> > Each cycle runs Up → Down (signal lost), Down → Negotiating (signal detected), then Negotiating → Up (modes agreed). While the machine is outside Up, nothing is delivered, and data sent during that stretch is lost. Users see freezes every ~20 seconds that resolve by themselves. That is the "right thing arrives late" symptom signature, not "nothing arrives."

You can read the negotiated result from the operating system. On Linux, `ethtool eth0` prints something like this (illustrative):

```plaintext
Settings for eth0:
        Speed: 100Mb/s
        Duplex: Full
        Auto-negotiation: on
        Link detected: yes
```

---

### First-Principles Mechanism & Misconceptions

#### Why a duplex mismatch collapses throughput

Take the Entry Prediction setup. A is forced to 100 full and sends no announcements. B is on automatic.

**Worked Example 2: how the mismatch forms.**

1. B hears A's signal and measures its speed: 100 Mbit/s. B correctly matches the speed.
2. B hears no announcements, so it cannot learn A's duplex. The standard's fallback is to assume **half duplex**.
3. Now A believes "full" and B believes "half." Both interfaces report the link as Up, because each finished its own process.

**What each end does during traffic:**

| End | Rule it follows |
| --- | --- |
| A (full) | Send whenever there is data. The other direction is a separate channel, so there is nothing to wait for. |
| B (half) | Before sending, listen; defer if the other side is talking. If incoming signal arrives *while B is sending*, treat it as a clash, abort, wait, and retry. |

The formal rules for clashes belong to a later unit. For now, a **clash** means both ends put signal onto what B believes is a single shared channel at once.

4. During light, one-way traffic, overlaps are rare, so small tests (a ping and its reply) work.
5. During heavy traffic, even a one-way file copy produces a constant stream of small return messages in the other direction. They overlap with the data in flight.
6. A keeps transmitting through B's abort, so B's transmission is cut short. The receiver cannot use it and throws it away.
7. B often detects the clash **late**, after sending much of its message, and the wasted effort grows with load. Tools report these as *late collisions*, a standard hint of a duplex mismatch.
8. Higher layers see missing data, wait on timeouts, and resend. The resends add load, which causes more overlaps.

The result is throughput far below 100 Mbit/s. It is bursty and looks like a flaky application or an overloaded server. The fault is two layers below.

#### Misconception Refutation

**Misconception 1: "Full duplex means one transfer runs at twice the speed."**

- **Predict:** a 100 Mbit/s link goes from half to full duplex. A 100 MB download (800 Mbit) one way takes how long?
- **Refute:** transmission delay is $t = \text{size}/\text{rate}$, and the rate per direction is still 100 Mbit/s. So $t = 800 / 100 = 8$ s in both modes. Full duplex gave the download no extra speed.
- **Repair:** full duplex doubles the *total* capacity only when both directions are busy. A simultaneous 100 MB upload also finishes in 8 s. Full duplex moves 1600 Mbit in 8 s. Half duplex must share the one channel and needs 16 s. Per-direction rate stays fixed, and the four delays from ch01.it03 are unchanged.

**Misconception 2: "A lit link light means the link is healthy."**

- **Predict:** in the Entry Prediction, A and B both show Up. Is the link healthy?
- **Refute:** Up means each end finished its own process and sees signal. In Worked Example 2, both ends are Up and believe different duplex modes. Up says nothing about whether the two beliefs *match*, and it says nothing about how often the state machine is leaving Up.
- **Repair:** read "Up" as "negotiating finished and signal is present." Health requires matched modes *and* a stable state. A link that is Up 95% of the time still destroys a transfer.

> [!question] Misconception Check  
> Someone says: "We upgraded to full duplex, so our big nightly backup will finish in half the time." Is that justified?
>
> > [!check]- Answer & Why  
> > No, not for a one-direction backup. The data still crosses at the same per-direction rate, so $t = \text{size}/\text{rate}$ is unchanged. Full duplex helps only if traffic flows in both directions at the same time. The one real gain for a one-way transfer is that the small return messages no longer compete with the data for the channel.

---

### Contrasting Cases

| Case | A's setting | B's setting | Outcome | Why |
| --- | --- | --- | --- | --- |
| 1. Both automatic | auto | auto | 100 full, healthy | Both announce, both pick from the same lists |
| 2. Both forced the same | 100 full (forced) | 100 full (forced) | 100 full, healthy | No announcements, but identical hand configuration |
| 3. One forced, one automatic | 100 full (forced) | auto | Link Up, but duplex mismatch | B guesses half; it cannot learn A's duplex |
| **Non-example:** flapping | auto | auto, marginal cable | Repeated Down/Up cycles | Modes match when Up; the signal itself is unstable |
| **Non-example:** slow but correct | auto | auto, only 10 Mbit/s supported | 10 half, steady | Genuinely low rate, not a fault |

Cases 3 and the first non-example both feel like "the network is slow." They differ in the state machine:

- In case 3 the link stays Up and the cause is a hidden disagreement.
- In flapping the link keeps leaving Up and the cause is signal instability.

A discriminating test: check whether the negotiated duplex matches at both ends (with `ethtool` or the equivalent), and watch whether the state stays Up.

---

### Exit Check (Unassisted Production)

> [!question] Mechanism recall  
> In your own words: why can an automatic end detect the *speed* of a forced partner but not its *duplex*, and what does it do about it?
>
> > [!check]- Answer & Why  
> > Speed can be measured from the signal itself, but duplex is a rule about how the partner behaves, and a forced end sends no announcement describing it. With nothing to read, the automatic end falls back to half duplex, the safe default. If the partner is actually full duplex, the two ends now disagree silently.

> [!question] Discrimination  
> Symptom 1: pings succeed, but a large two-way transfer runs at a small fraction of line rate; both ends show Up continuously. Symptom 2: every ~30 seconds all traffic freezes for a few seconds and then resumes. Which symptom fits a duplex mismatch and which fits flapping? Name the evidence.
>
> > [!check]- Answer & Why  
> > Symptom 1 fits a duplex mismatch: the state stays Up, and the damage appears only under heavy overlap. Symptom 2 fits flapping: the periodic freeze matches the machine leaving Up, renegotiating, and returning. The discriminating evidence is whether the state *stays Up* (mismatch) or *repeatedly leaves Up* (flapping).

> [!question] Novel transfer  
> A 1000 Mbit/s link carries a 1.5 GB (12,000 Mbit) upload while a 3 GB (24,000 Mbit) download runs at the same time, both at full rate. (a) How long does each take in full duplex? (b) How long would the pair take if the link were half duplex, ignoring clash losses?
>
> > [!check]- Answer & Why  
> > (a) Upload: $12{,}000 / 1000 = 12$ s. Download: $24{,}000 / 1000 = 24$ s. They run in separate directions, so the total elapsed time is the longer one: 24 s. (b) Half duplex shares one channel, so the totals add: $(12{,}000 + 24{,}000)/1000 = 36$ s. Full duplex helps here because both directions are busy, which is the condition for its benefit.

> [!question] Spiral link (ch01.it03: four delays)  
> Switching a link from half to full duplex at the same speed changes which of transmission, propagation, processing, and queuing delay for a single 1500-byte message sent alone?
>
> > [!check]- Answer & Why  
> > None of the first three. Transmission delay is size/rate (12,000 bits at the same rate gives the same time), propagation depends on distance and signal speed, and processing is unchanged. Only waiting caused by *sharing* the channel with opposite-direction traffic would shrink, and a message sent alone has none. Duplex changes who must wait for whom, not how fast bits are sent.

---

### Retention Anchors

**Primitives**

- Half duplex: one direction at a time on a shared channel. Full duplex: both directions at once, each on its own channel.
- Autonegotiation: ends announce capabilities before data and pick the highest-priority common mode.
- Link states: Down → Negotiating → Up. Flapping is the cycle repeating.

**Causal edges**

- Forced end sends no announcement → partner cannot learn duplex → partner guesses half → mismatch.
- Mismatch + two-way traffic → clashes and late detection → lost data → higher-layer timeouts and resends → throughput collapse that looks like a software fault.
- Marginal signal-to-noise ratio → signal repeatedly lost → state machine cycles → periodic freezes.

**Refuted misconceptions**

- Full duplex does not double one flow's speed; it removes sharing between directions. $t = \text{size}/\text{rate}$ per direction is unchanged.
- "Up" means signal present and negotiation finished at each end. It does not mean matched modes or a stable link.
