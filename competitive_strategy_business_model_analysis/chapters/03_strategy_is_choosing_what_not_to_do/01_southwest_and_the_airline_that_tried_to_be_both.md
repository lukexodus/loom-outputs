## Southwest and the Airline That Tried to Be Both

### Advance Organizer

**Where you are.** In *Better Looms, Same Margins*, improvements that every rival can copy ended up mostly benefiting customers. In *Leaks in the Bucket*, you saw why airlines struggle to keep profit: rivals are hard to tell apart, and pressure from several sides drains the money away.

**The puzzle.** Southwest did well for decades in that same hard industry, and its methods were on public display. Why couldn't a large, experienced airline copy them?

**What you will be able to do.** When an established company announces a "lite" or "express" version of itself, you will be able to predict what will break.

| Airline word | Plain meaning |
| --- | --- |
| Full-service carrier | An airline offering many destinations, connections, meals and first class |
| Hub | A big airport where many passengers change planes |
| Point-to-point | Flying people from A to B without organizing around connections |
| Turnaround | The time a plane sits at the gate between landing and leaving again |
| Travel agent commission | The fee an airline pays an agent for selling its ticket |
| Frequent-flier programme | Free trips and perks earned by flying one airline often |

> [!question] Entry Prediction  
> It is 1993. Continental, a full-service airline, watches Southwest grow. It launches "Continental Lite", with low fares, no meals, no first class, more frequent flights and faster turnarounds. Continental already has planes, gates, trained staff and a known name.
>
> Will Lite work? Commit to yes or no, and name **one specific thing** that will help or break it.

> [!check]- Answer & Why  
> It failed. Lite launched in October 1993 and Continental folded it in 1995.  
> [flightglobal](https://www.flightglobal.com/altered-images/9368.article)[en.wikipedia.com](https://en.wikipedia.com/wiki/Continental_Lite)  
> If you said "it has more resources, so it should win", notice the catch: those resources were set up to run a *different* kind of airline. A strong prediction names something both businesses must share but need in two different ways.

---

### Intuition to Formalism (Concreteness Fading)

#### Stage 1, concrete: one plane at one gate

Michael Porter's 1996 account describes a Southwest that turned planes around in 15 minutes and offered no meals, assigned seats, bag transfers to other airlines or premium classes. It flew only Boeing 737s and steered customers away from travel agents. [vumc](https://www.vumc.org/faculty/sites/vumc.org.faculty/files/public_files/What%20is%20Strategy.pdf)

A plane earns revenue when it flies, not while it waits. The worked example below shows why minutes matter.

**Worked Example (illustrative numbers, not airline data)**

Each plane has a 900-minute working day. Each flight lasts 60 minutes. A route network needs 36 flights a day. A plane costs $30 million, and both airlines earn $9 million operating profit a year.

| Step | Fast-turn airline | Slow-turn airline | Why this step |
| --- | --- | --- | --- |
| Turnaround | 15 min | 40 min | This is the operating choice being tested |
| Time per flight | $60+15=75$ | $60+40=100$ | Each flight uses up flying *and* waiting time |
| Flights per plane per day | $900/75=12$ | $900/100=9$ | Less waiting means more flights to sell |
| Planes needed | $36/12=3$ | $36/9=4$ | The same schedule needs more or fewer planes |
| Invested capital | $90 million | $120 million | Each extra plane ties up money |
| Return on capital | $9/90=10\%$ | $9/120=7.5\%$ | Same profit spread over more money invested |

If the cost of capital is 8%, the first airline creates value and the second does not. Giving both the same profit is also generous to the slow airline, which has a fourth plane to fuel and crew.

#### Stage 2, representational: the web behind the fast turnaround

You cannot get a 15-minute turnaround by ordering staff to hurry. Many other choices make it possible.

```mermaid
graph LR
    A["No meals"] --> T["Fast turnaround"]
    B["No assigned seats"] --> T
    C["No bag transfers"] --> T
    D["Uncrowded airports"] --> T
    E["One plane type"] --> T
    F["Well-paid, flexible gate crews"] --> T
    T --> G["More flights per plane"]
    G --> H["Frequent departures"]
    G --> I["Low fares are affordable"]
    H --> J["Travelers choose it"]
    I --> J
```

*A simplified map of Southwest in the mid-1990s.*

- An **activity system** is the set of things a company does, and refuses to do, to deliver its offer, together with the links between them.
- **Fit** means those activities help each other: one makes another cheaper, faster or more valuable to customers.

Fit also makes copying harder. Suppose a rival has a 90% chance of getting any one activity right, and the chances are independent (a simplification). Its chance of getting all ten right is $0.9^{10} \approx 35\%$.

#### Stage 3, abstract: the two ideas that predict failure

A **trade-off** exists when more of one thing forces you to have less of another, or to do it worse. Serving meals adds work at the gate, so you cannot offer full meal service and also strip that work out of the turnaround.

| Source of a trade-off | What it sounds like |
| --- | --- |
| Activities clash | "This equipment, training or schedule suits one job and hampers the other." |
| Reputation clashes | "Customers no longer know what our name promises." |
| Management priorities clash | "Staff do not know which rule applies today." |

**Straddling** means trying to gain the benefits of another company's position while keeping your own, by bolting new features onto your existing operation.

Here is what that did to Continental. It kept travel agents, its mixed fleet, baggage checking and seat assignments because it was still a full-service airline elsewhere. [vumc](https://www.vumc.org/faculty/sites/vumc.org.faculty/files/public_files/What%20is%20Strategy.pdf)

| Shared activity | What Lite needed | What the main airline needed | What happened |
| --- | --- | --- | --- |
| Gates and schedules | Quick turns, little congestion | Hubs, connections, bag transfers | Delays at crowded hubs and slow baggage handling |
| Travel agents | No costly commissions on cheap fares | Agents to keep selling tickets | Commissions cut on all flights, angering agents |
| Frequent-flier rewards | Lean rewards to match low fares | Generous rewards for loyal full-fare flyers | Rewards reduced for everyone, angering full-service customers [vumc](https://www.vumc.org/faculty/sites/vumc.org.faculty/files/public_files/What%20is%20Strategy.pdf) |

Porter reports that Continental lost hundreds of millions of dollars and its chief executive lost his job. [vumc](https://www.vumc.org/faculty/sites/vumc.org.faculty/files/public_files/What%20is%20Strategy.pdf)

```mermaid
graph TD
    S["One shared activity"] --> N["New unit needs setting X"]
    S --> O["Old business needs setting Y"]
    N --> Q{"Can both be run without loss?"}
    O --> Q
    Q -->|Yes| OK["No trade-off here"]
    Q -->|No| C1["Choose X: old business suffers"]
    Q -->|No| C2["Choose Y: new unit suffers"]
    Q -->|No| C3["Split or compromise: extra cost or both suffer"]
```

> **The invariant rule.** Visible features deliver their benefit only with the activities that support them. Where an old and a new business need one shared activity set two incompatible ways, the straddler pays for it.

**Four steps for any pitch:**

1. List what is being copied.
2. List what is being kept from the old business.
3. For each shared item, ask what setting each side needs.
4. Where the settings clash, say who gets hurt and how.

#### Faded Example

> [!question] Your turn  
> Keep the 900-minute day, 60-minute flights, $30 million planes and a 15-minute turn for the focused airline. A straddler copies "no meals" but keeps bag transfers, so its turn takes **30 minutes**. The schedule now needs **60 flights a day**, and both airlines earn $15 million a year.
>
> Find flights per plane, planes needed and return on capital for each. Then say why copying "no meals" was not enough.

> [!check]- Answer & Why
>
|  | Focused | Straddler |
| --- | --- | --- |
| Flights per plane | $900/75=12$ | $900/90=10$ |
| Planes needed | $60/12=5$ | $60/10=6$ |
| Invested capital | $150 million | $180 million |
| Return on capital | $15/150=10\%$ | $15/180\approx8.3\%$ |
>
> **Why:** removing meals saved some time, but the kept activity (bag transfers) still held the plane at the gate. The straddler gave up something customers liked and still did not get the full benefit.

---

### First-Principles Mechanism & Misconceptions

**Why not simply do both?** A gate agent, a commission rate or a rewards programme often has to follow one rule at a time. If two businesses need different rules, management must pick one, compromise, or pay to run two. Each choice costs something.

**Why does this protect Southwest?** Apply the benefit-and-barrier test. The *benefit* is frequent, cheap flights. The *barrier* is that an established rival must damage part of its own business to copy the whole system. The rival can see the system clearly and still be unable to run it.

#### Misconception: "Copying the winner's visible features copies its strategy"

> [!question] Predict  
> A rival copies five of a winner's eight visible features. Should it expect about five-eighths of the benefit?

> [!check]- Refute and Repair  
> **Refute:** No. Benefits come from links between activities, so they do not add up feature by feature. Porter argues that copying only some of a system can gain little and may even lower performance.  
> [vumc](https://www.vumc.org/faculty/sites/vumc.org.faculty/files/public_files/What%20is%20Strategy.pdf)  
> **Repair:** Ask "What must a company *give up* to make this feature work, and has the copier given it up?" Features are what you see. Strategy includes the choices behind them and the things the company refuses to do.

**Caution about the evidence.** One famous pair is not a controlled experiment. A 1995 trade report also blamed Lite's losses on very rapid expansion, tough direct rivals, pricing trouble and poor market choices. Straddling is a strong part of the explanation, not proof of the only cause. [flightglobal](https://www.flightglobal.com/altered-images/9368.article)

#### Where the model stops

| Situation | What changes |
| --- | --- |
| The company is badly run today | It may improve quality and cost together, because fixing waste needs no trade-off |
| New technology arrives | An old clash may shrink or disappear |
| The new unit shares nothing | Fewer collisions, but it must still build its own fit and beat rivals |
| The imitator is a brand-new firm | It has no old system to damage, though achieving fit is still hard |

**Southwest is no longer the 1990s airline.** It brought in bag fees on most fares during 2025 and began assigned and extra-legroom seating on January 27, 2026. In September 2026, its finance chief said the two changes together added more than $2 billion a year in operating profit. [sec](https://www.sec.gov/Archives/edgar/data/92380/000009238026000004/luv-20251231.htm)[simpleflying](https://simpleflying.com/how-much-revenue-southwest-airlines-now-makes-charging-seats-bag/)

So a choice that once fit well is not right forever. [Inference] This looks more like changing the whole airline's position than bolting a second airline onto it. The longer-run effect on turnarounds, loyalty and how distinct Southwest remains cannot be judged from that profit figure alone.

#### Three neighbouring traps

| Tempting claim | Why it fails |
| --- | --- |
| "Running well is a strategy" | Quick service that any rival can adopt tends to pass to customers. Ask what rivals *cannot* adopt without giving something up. |
| "Being first lasts" | Pacific Southwest Airlines ran a low-fare model that Southwest learned from, yet was later bought by USAir. Arriving early is not itself a barrier. |
| "Network effects always protect" | A *network effect* means each added user makes a service more useful to others. If users can easily run two rival apps at once, a newcomer can still win them. |

---

### Contrasting Cases

**Real cases**

| Case | Choice | Reading |
| --- | --- | --- |
| Southwest, mid-1990s | Refused meals, assigned seats and transfers | Trade-offs support a fitted system |
| Continental Lite | Added low-fare features while keeping the old airline | Straddling |
| IKEA vs. a typical furniture store | IKEA shoppers serve themselves, carry goods home and assemble them; the typical store offers more help and customization | Two coherent systems; less service supports lower cost at IKEA |
| Neutrogena soap | Its original position gave up deodorants, supermarket volume and price promotions to keep a medical image | Saying no protected the position |
| Non-example: an airline buys a faster bag scanner | Does the same job better, and rivals can buy it too | Operational effectiveness, with no trade-off shown [vumc](https://www.vumc.org/faculty/sites/vumc.org.faculty/files/public_files/What%20is%20Strategy.pdf) |

**Invented cases, to practise beyond airlines**

| Pair | Focused company | Straddler | Predicted collision |
| --- | --- | --- | --- |
| Direct-to-consumer (selling straight to shoppers) | A new brand sells one cookware set online only | An old cookware maker adds a cheap online line and keeps selling through department stores | Stores resent being undercut; one brand now promises both "premium" and "bargain" |
| Platform (an app connecting two groups) | A cleaning app checks every cleaner before listing them | An open listings app adds a "checked" tier beside unchecked listings | Customers may not know what the app's name guarantees; support staff run two rulebooks |

These are predictions to test, not observed results.

---

### Exit Check (Unassisted Production)

Answer each one before opening it.

> [!question] 1. Mechanism recall  
> Explain in two or three sentences how having no assigned seats can raise return on capital. Name each link.

> [!check]- Answer & Why  
> Boarding without assigned seats was one support for a faster turnaround. Faster turns allow more flights per plane, so fewer planes (less invested capital) can fly a schedule. The same profit on less capital is a higher return.
>
> **Why it matters:** the feature is valuable because of what it is connected to. It also has a downside, since some customers want a chosen seat.

> [!question] 2. Discrimination  
> Which of these is straddling?
>
> - **A.** A delivery firm installs better route software across all its vans.
> - **B.** An advice-led cosmetics shop adds a discount grab-and-go aisle, using the same floor and staff.
> - **C.** A full-service restaurant closes completely and reopens as a takeaway counter.

> [!check]- Answer & Why  
> **B.** It keeps the old position and grafts a conflicting one onto shared space and staff. Is each worker there to advise slowly or restock cheaply?
>
> **A** is operational effectiveness: the same work done better. **C** gives up the old position, so it is switching positions. It may be risky, but it is not running both at once.

> [!question] 3. Novel transfer  
> "FullHouse Fitness" charges $70 a month for classes, towels, personal coaching and uncrowded rooms. To fight a $15 no-frills chain, it announces "FullHouse Go": $15, no towels, no coaching, **same buildings, same staff, same equipment**.
>
> Predict two things that break, and name one fact that would change your forecast.

> [!check]- Answer & Why  
> Strong predictions trace a shared activity:
>
> - **Floor and equipment:** the low price needs many members per room, but $70 members are paying partly for space. Crowding hurts them.
> - **Staff:** the same people must give attention to some members and withhold it from others, which invites friction and unclear rules.
> - **Price and reputation:** some $70 members may decide the cheaper tier is enough, and Go still carries full-service building costs.
>
> **What would change the forecast:** evidence that the buildings sit nearly empty at certain hours and Go is limited to those hours. Crowding would then be much less of a clash. You would still need to check whether $15 covers Go's added costs and whether members switch down.

> [!question] 4. Spiral link  
> Suppose Continental and every other airline drop meals and save the same amount. Who is likely to end up with the saving, and why did airline conditions make Lite's mistakes especially dangerous?

> [!check]- Answer & Why  
> A saving every rival can copy gives no airline a strategic difference. With intense rivalry and similar offers, much of it is likely to pass to customers through lower fares (*Better Looms*).
>
> In an industry where profit already leaks away (*Leaks in the Bucket*), there is little cushion to absorb delays, extra planes or lost loyal customers. A straddling penalty can turn a thin profit into a loss.

---

### Retention Anchors

**Primitives**

- **Activity system:** what a company does and refuses to do, and how those choices connect.
- **Fit:** activities that make each other cheaper or more valuable.
- **Trade-off:** more of one forces less, or worse, of another.
- **Straddling:** keeping the old position while grafting on the benefits of a new one.

**Causal edges**

- Fit → more links a copier must reproduce → harder imitation
- Trade-off → copying damages the rival's existing business → a barrier
- Straddling → shared activity pulled two ways → delay, extra cost or compromise

**Refuted**

- "Copy the features and you copy the strategy." Check what was given up.
- "Excellent execution is enough." Copyable gains tend to leak to customers.
- "First" or "networked" means safe. Name the actual barrier.

**One question to carry forward:** *What would the copier have to stop doing?*
