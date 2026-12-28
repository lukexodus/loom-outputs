## Leaky Networks: Two Apps on One Dashboard

### Advance Organizer

A **network effect** means a product becomes more useful to each user as more people use it. In the last unit, *The Shapes of Network Value*, you saw that this value can be local or global, can flow within one side or across two sides, and can level off.

This unit asks the next question: **can the platform keep any of that value?**

A platform usually earns a **commission**, which is its cut of each sale. A 20% commission on a $100 job is $20. A huge network can still struggle to protect that $20 if it "leaks."

| You already know | This unit adds |
| --- | --- |
| Why more users can create more value | How users get that value from a rival too |
| Why switching costs keep unhappy customers | Why someone can stay signed up and still take business elsewhere |
| Value capture: who keeps the money | How two users can cut the platform out |

> [!question] Entry Prediction  
> Three apps each take 20%. Which will have trouble keeping that rate, and how would the money escape?
>
> - **A:** A ride app. Most drivers and riders also have a rival ride app.
> - **B:** A cleaning app. The same cleaner visits the same home every week.
> - **C:** A short-stay app. Travelers usually book a different host in a different city each time.
>
> Write down your ranking and one reason for each before reading on.

> [!check]- Answer & Why  
> **A and B are both exposed, through different routes.** In A, people can use the rival without quitting the first app. In B, the client and cleaner no longer need an app to find each other.
>
> **C is better protected against direct repeat deals**, because the next trip usually needs a new stranger. Its hosts may still list the same room on rival apps, so C is not leak-proof.

---

### Intuition to Formalism

#### Concrete: a car and a doorstep

A driver waits in a parked car. Two phones sit on the dashboard, each running a different ride app. Whichever offers the better ride gets the driver.

Across town, a cleaner finishes her third visit to the same flat. At the door, she and the client swap phone numbers. Next week's booking happens by text, and the cleaning app never hears about it.

<!-- tapestry-visual:start id=ch06.it03.v1 -->
![A parked driver watches two ride-app phones on the dashboard. Beside this, a cleaner and client exchange numbers at a door while a booking app sits unused.](Attachments/ch06_it03_v1.jpg)
*Left: one driver, two rival apps. Right: a match that no longer needs its matchmaker.*
<!-- tapestry-visual:end id=ch06.it03.v1 -->

The picture shows the two leaks:

- **Ride app A and Ride app B:** this is **multi-homing**, meaning a user uses two or more rival platforms during the same period.
- **Numbers swapped directly, booking app ignored:** this is **disintermediation**, meaning two sides who met through a middleman then deal without it.

The third idea is **multi-homing cost**: the extra money, time, hassle, or lost rewards involved in using a second platform *as well as* the first.

#### Worked Example 1: the second app

A ride costs $20. App A takes 25%. A rival, App B, arrives and takes 15%.

| Step | Calculation | Why it matters |
| --- | --- | --- |
| 1. Driver's pay on A | $20 − $5 = $15 | This is the current deal |
| 2. Driver's pay on B | $20 − $3 = $17 | B offers $2 more per ride |
| 3. Cost of adding B | A download and a few taps | Multi-homing cost is very low |
| 4. Driver's choice | Keep both and favor B | No need to give up A's riders |
| 5. Pressure on A | Cut its rate or offer something extra | Otherwise B takes rides one at a time |

This differs from a **switching cost**, which is what you pay to *leave* one provider for another. A multi-homing cost is what you pay to *keep both*. A rival does not need the driver to quit A. It only needs to win the next ride.

#### Worked Example 2: the swapped number

A weekly clean costs $100. The app takes $20, so the cleaner receives $80.

1. **Find the money at stake.** Over 50 visits, the app collects 50 × $20 = $1,000.
2. **Offer a direct deal.** The client pays $90 straight to the cleaner. The client saves $10 and the cleaner earns $10 more.
3. **Count what they give up.** The app may handle payments, cover damage, or send a backup cleaner. Suppose this is worth $5 per visit to the two of them combined.
4. **Compare.** They save $20 in commission and lose $5 of service, so they gain $15 together. Going direct pays.

The causal point is that the app's hardest job, finding a trustworthy match, is already done. From then on, the commission must be justified by what the app *keeps doing*.

#### Representational: two exits

```mermaid
flowchart TD
    P["Platform charges a commission"] --> Q1{"Is a rival cheap to use alongside?"}
    Q1 -->|Yes| M["Multi-homing: each sale is contested"]
    P --> Q2{"Can a matched pair carry on alone?"}
    Q2 -->|Yes| D["Disintermediation: repeat sales leave"]
    M --> R["Pressure on commission"]
    D --> R
```

#### Abstract: the invariant rule

**A platform's commission is under pressure to the extent that either side can get the same result for less somewhere else.** Run two tests:

1. **Rival test:** Is the gain from also using a rival bigger than the multi-homing cost?
2. **Direct test:** For a repeat deal, is the commission $c$ bigger than the value $v$ of the platform's ongoing service? If $c > v$, the pair has a money reason to bypass it.

The direct test matters only if the same two people want to deal again and can reach each other.

---

### First-Principles Mechanism & Misconceptions

#### Why size alone does not protect the commission

Recall **added value**: what would be lost if one player disappeared. If a rival app can reach the same drivers and riders, losing the first app destroys little. Its added value is small, which limits what it can capture.

A local network that **saturates** makes this worse. Once a rider can get a car in a few minutes, more drivers add little. A smaller rival may only need to be "quick enough," not the biggest.

#### Misconception 1: "Platform users stick to one platform"

> [!question] Predict  
> A ride app has the most drivers in a city. A smaller rival offers lower fares. Must riders choose one app and stay with it?

> [!check]- Answer & Why  
> **Refute:** No. A rider can check both apps before every trip, and a driver can run both while waiting.
>
> **Repair:** Do not count downloads as loyalty. Ask how much of each user's *business* you get, and what it costs them to give some of it to a rival.

Researchers studying US ride-hailing describe heavy multi-homing by both drivers and riders, with the two firms competing on every ride. They report that Lyft lost share in 2015 after declining to match an Uber price cut. [bpb-us-e1.wpmucdn.com](https://bpb-us-e1.wpmucdn.com/sites.mit.edu/dist/e/1448/files/2025/02/valderrama22.pdf)

#### Misconception 2: "After the match, the platform keeps earning"

> [!question] Predict  
> An app introduces a family to an excellent weekly cleaner. Is this a secure stream of 50 commissions a year?

> [!check]- Answer & Why  
> **Refute:** No. A better match can make leaving *more* attractive, because the family now wants that particular person and will keep seeing them.
>
> **Repair:** Forecast repeat commission only after asking what the app still does for both sides on visit two, ten, and fifty.

#### Boundary: sometimes one side pays anyway

|  | Buyers use several | Buyers stick to one |
| --- | --- | --- |
| **Sellers use several** | Strongest pressure on commission | Platform can charge sellers, who need it to reach its buyers |
| **Sellers stick to one** | Platform can charge buyers, who need it to reach its sellers | Rivals fight to sign up both sides, then have more room with members who stay |

For example, most people carry one kind of phone. App makers who want to reach both kinds must deal with both main app stores. So "sellers multi-home" does **not** automatically mean low commissions.

#### What breaks a model, and how it fights back

| Attack or defense | How it works | The trade-off or limit |
| --- | --- | --- |
| Rival attacks with a lower commission | Wins business from multi-homers | Incumbent may match it |
| Rival sells booking software for a flat fee | Helps sellers keep their regular clients | Does little to find them new ones |
| Platform raises $v$ | Adds payment protection, insurance, backup help | These cost money |
| Platform lowers the rate on repeat deals | Shrinks the gain from bypassing | Gives up revenue |
| Platform rewards loyalty | Splitting business forfeits a bonus | Rival can fund its own bonus |
| Platform restricts direct deals | Uses rules, fees, or account bans | Hard to detect; may annoy users |

The freelancing site Upwork shows the last defense. Clients can take a freelancer off the site for a fee, listed as 13.5% of estimated yearly earnings, with a much smaller fee after two years. Doing so without paying can get an account permanently suspended. [support.upwork.com](https://support.upwork.com/hc/en-us/articles/360043723533)

Two traps remain. **A head start is not enough:** Sidecar was an early app for rides in private cars, yet ended its ride service in 2015. **A well-run app is not enough either:** smoother booking is operational effectiveness, which rivals may copy. It protects the commission only if it leaves users something they cannot easily get elsewhere.

---

### Contrasting Cases

#### Pair from Chapter 1: Airbnb and Homejoy

Both matched strangers for a service involving a home. The repeat pattern differs.

- **Airbnb:** A traveler's next trip often needs a different host. Payment handling and reviews matter again each time, so direct dealing is less attractive. Regular stays with one host are more exposed.
- **Homejoy:** Home cleaning often repeats with the same person. Analyses of its 2015 shutdown include cleaners arranging work directly with clients, alongside weak customer retention and rivals. It also faced lawsuits over how it classified cleaners. [d3.harvard.edu](https://d3.harvard.edu/platform-digit/submission/homejoy-a-silicon-valley-darlings-path-to-the-grave/index.html)

Homejoy therefore does **not** prove that leakage alone kills a company. A low return rate by itself cannot tell you whether customers disliked the service, stopped needing it, or went direct.

#### Side by side

| Case | Rival used alongside? | Match carries on directly? | Forecast |
| --- | --- | --- | --- |
| Ride-hailing | Easy | Usually unattractive: riders need whoever is nearby now | Pressure mainly from multi-homing |
| Regular home cleaning | Possible | Easy and rewarding | Strong pressure from disintermediation |
| One-off stays | Hosts can list on several sites | Less likely | Some rival pressure, less bypass |
| Phone app stores | Users usually stay with one phone | Depends on store rules and law | More room to charge app makers |
| **Non-example:** rider deletes A and uses only B | No | Not involved | This is switching, not multi-homing |

"Leaky" means **under pressure**, not **doomed**. Uber has reported profits in recent years despite multi-homing. To forecast profit, you still need costs, scale, and rivalry.

#### Faded Example: the tutoring app

A weekly tutoring session costs $40. The app takes 25\%. A family and tutor meet 40 times a year. They value the app's ongoing services at $3 per session.

**Step 1 (given):** Commission per session is $0.25 \times 40 = \$10$.

> [!question] Step 2  
> How much do the family and tutor gain together per year by going direct?

> [!check]- Answer & Why  
> Each session, they save $10 and give up $3 of service, for a net $7. Over a year, $40 \times \$7 = \$280$. The $3 must be subtracted because bypassing the app is not free.

> [!question] Step 3  
> What is the highest commission rate on repeat sessions that removes the money reason to leave?

> [!check]- Answer & Why  
> Set $c = v$, so $c = \$3$. The rate is $3 \div 40 = 7.5\%$. At or below this rate, the saved commission is no larger than the service they would lose. Habit and trust could keep some pairs even at a higher rate.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain the two ways a commission leaks. Which one can happen even if nobody ever deals directly?

> [!check]- Answer & Why  
> **Multi-homing:** users spread business across rival platforms. **Disintermediation:** matched sides deal without the platform. Multi-homing can happen while every sale still goes through *some* platform. It pressures the rate because each platform must compete for the sale.

> [!question] 2. Discrimination  
> Classify each:
>
> - (a) A restaurant takes orders from two delivery apps.
> - (b) A client texts a photographer she first found on a booking app and pays him directly.
> - (c) A user cancels one music service and joins another.
> - (d) A shopper buys bread from two ordinary bakeries.

> [!check]- Answer & Why
>
> - (a) **Multi-homing:** two rival platforms are used in the same period.
> - (b) **Disintermediation:** the matchmaker is cut from a later deal.
> - (c) **Switching:** one provider replaces another.
> - (d) **Neither:** the bakeries are sellers, not platforms matching two sides.

> [!question] 3. Novel transfer  
> An app matches small factories with truck owners. It takes 18% of a $1,000 load. The same factory ships the same route weekly. The app's payment guarantee and tracking are worth $60 per load to the pair. Truck owners can easily use several apps.
>
> Judge the commission. Name one rival counter-move and one platform response.

> [!check]- Answer & Why  
> The commission is $180 and the ongoing service is worth $60, so a direct deal gains the pair $120 per load, or $52 \times \$120 = \$6{,}240$ a year. Easy multi-homing adds a second source of pressure.
>
> **Rival move:** offer a lower rate, or flat-fee software for managing regular routes. **Platform response:** charge no more than 6% on repeat loads, or add services that make $v$ larger. The current 18% looks hard to hold on repeat business. A first-time match could justify a higher fee.

> [!question] 4. Spiral link  
> A founder says, "Our drivers have built up ratings on our app, so switching costs protect our commission." What is missing? Connect your answer to the Airbnb and Homejoy contrast.

> [!check]- Answer & Why  
> A rating that cannot be moved may raise the cost of **leaving**, but drivers can keep it and still use a rival. The founder must also measure the multi-homing cost. A loyalty reward lost when work is split would matter more.
>
> The founder should also test direct dealing. Airbnb's typical new trip often needs a new match, while a regular cleaning relationship does not. A network's size alone answers neither question.

---

### Retention Anchors

**Primitives**

- **Multi-homing:** using rival platforms in the same period.
- **Multi-homing cost:** the extra burden of using another one too.
- **Disintermediation:** matched sides cut out the middleman.

**Causal edges**

- Low multi-homing cost → sales are easier for rivals to win → commission pressure.
- Repeat pair + easy contact + $c > v$ → reason to deal directly.
- One side sticks to one platform → the other side may have to pay to reach it.

**Refuted misconceptions**

- "Users stick to one platform." Many can use several.
- "One match secures all later commissions." Later deals must still be earned.
- "A big or early network is automatically a moat." First check both exits.

**One-line test:** *Can they use another app too, or skip the app next time?*
