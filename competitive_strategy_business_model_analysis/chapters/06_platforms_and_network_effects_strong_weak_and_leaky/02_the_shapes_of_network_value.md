## The Shapes of Network Value

### Advance Organizer

You already know two things this unit builds on:

- **Uber and Airbnb (the previous marketplace unit):** Uber's network is mostly *local*, because a new driver in one city does nothing for a rider in another, while an Airbnb listing can attract travellers from anywhere.
- **Why prices get pushed down:** when rivals can offer customers about the same benefit, competition pushes profit down toward the cost of capital, unless a barrier stops them.

A **network effect** means one more user changes how valuable a service is to other users. This unit asks **who** gains or loses, and **by how much**. The answer tells you whether a large network is a moat (a durable protection for profit) or only a large crowd.

> [!question] Entry Prediction  
> A ride app has 100 drivers near you, and its rival has 25. A year later the app has 1,600 and the rival has 400. The leader has four times as many drivers both times.
>
> From a rider's point of view, is the leader's advantage now **bigger, the same, or smaller**? Commit to an answer and a reason.

> [!check]- Answer & Why  
> **Smaller.** The first gap can mean the difference between a long wait and a moderate one. The second is the difference between two short waits. Riders feel minutes, not driver counts. The numbers below show this.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: waiting for a car

These numbers are invented to show the pattern. In this simple model, cars are spread around a zone, and **four times as many drivers halves the wait**. Suppose a rider would pay $0.20 to save one minute.

| Drivers nearby | Wait | Drivers added | Value of this step, per ride | Value per added driver |
| --- | --- | --- | --- | --- |
| 25 | 12 min | (start) | (start) | (start) |
| 100 | 6 min | 75 | $1.20 | $0.016 |
| 400 | 3 min | 300 | $0.60 | $0.002 |
| 1,600 | 1.5 min | 1,200 | $0.30 | $0.00025 |

Each step adds far more drivers than the one before, yet is worth half as much to the rider. This flattening is called **saturation**: more participants still arrive, but each one adds almost nothing.

Now compare leader and rival:

- **100 vs. 25 drivers:** the leader is worth $1.20 more per ride. A rival that is $0.50 cheaper still loses the rider.
- **1,600 vs. 400 drivers:** the leader is worth only $0.30 more. The same $0.50 discount now wins the rider.

#### Representational: the shape

**One user's view of network value (svg_diagram)**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 345" width="100%" role="img">  
<title>Shape of network value (svg_diagram)</title>  
<line x1="60" y1="290" x2="615" y2="290" stroke="currentColor" stroke-width="1.5" />  
<line x1="60" y1="290" x2="60" y2="25" stroke="currentColor" stroke-width="1.5" />  
<line x1="230" y1="290" x2="230" y2="55" stroke="currentColor" stroke-dasharray="3 5" opacity="0.5" />  
<line x1="450" y1="290" x2="450" y2="55" stroke="currentColor" stroke-dasharray="3 5" opacity="0.5" />  
<path d="M60 290 C100 160 170 100 300 90 C380 84 420 83 460 90 C520 101 560 130 600 170" fill="none" stroke="`#2f7ed8`" stroke-width="4" />  
<path d="M60 290 Q260 255 350 30" fill="none" stroke="`#d9534f`" stroke-width="3" stroke-dasharray="8 6" />  
<text x="360" y="35" font-size="14" fill="currentColor">Myth: keeps climbing</text>  
<text x="330" y="72" font-size="14" fill="currentColor">Possible real shape</text>  
<text x="145" y="312" font-size="13" text-anchor="middle" fill="currentColor">Steep: joiners matter</text>  
<text x="340" y="312" font-size="13" text-anchor="middle" fill="currentColor">Flat: saturation</text>  
<text x="535" y="312" font-size="13" text-anchor="middle" fill="currentColor">Crowding: negative</text>  
<text x="337" y="338" font-size="14" text-anchor="middle" fill="currentColor">Number of participants</text>  
<text x="22" y="160" font-size="14" text-anchor="middle" fill="currentColor" transform="rotate(-90 22 160)">Value to one user</text>  
</svg>

The downward tail is a **negative network effect**: an added participant makes the service *worse* for others. Not every network reaches this stage.

#### Representational: who feels the new arrival?

A **platform** often serves two groups, called **sides**, such as riders and drivers.

```mermaid
flowchart LR
    D["One more driver"] -->|"cross-side, gain"| R["Riders: shorter wait"]
    D -->|"same-side, loss"| OD["Other drivers: fewer trips each"]
    U["One more rider"] -->|"cross-side, gain"| DR["Drivers: less idle time"]
    U -->|"same-side, loss"| OR["Other riders: more competition for cars"]
```

- A **same-side network effect** is a change in value for others on the *same* side as the newcomer.
- A **cross-side network effect** is a change in value for people on the *other* side.

Either kind can be positive or negative. The ride example shows one pattern, not a law for all platforms.

#### Abstract: the invariant rule

Let $V(n)$ be the value one user gets when the network has $n$ relevant participants.

$$
\text{Leader's network edge} = V(n_{\text{leader}}) - V(n_{\text{rival}})
$$

**Judge the gap in value, not the gap in user counts.** If the two services are otherwise equal and switching is free, a rival can win a customer with a price discount larger than this edge.

### First-Principles Mechanism & Misconceptions

#### Why gains flatten

A rider needs *one* car, soon. The first few drivers cover empty streets. Later drivers mostly cover streets that already have a car nearby. The wait also cannot fall below zero, so there is less and less left to improve.

The curve depends on **what the user is asking the network to do**:

- "Get me any acceptable car" tends to saturate early.
- "Find this kind of home, in this neighbourhood, on these dates, at this price" can keep improving much longer, because variety still helps.

Losses come from something **shared and limited**: trips, attention, space in search results, or trust. If extra riders attract enough extra drivers, the gain can offset the crowding.

#### Worked example: 100 more drivers in a busy zone

The zone has 400 drivers and 800 ride requests per hour. Assume requests stay the same.

1. **Name who joined.** Drivers joined. This fixes what "same side" means: other drivers.
2. **Check the other side.** The wait falls from 3 minutes to about 2.7, because cars are a little closer. This is a positive cross-side effect.
3. **Price that gain.** About 0.3 minutes at $0.20 per minute is roughly $0.06 per ride. The network is near saturation for riders.
4. **Check the same side.** Trips per driver per hour fall from $800/400 = 2$ to $800/500 = 1.6$, because the same requests are split more ways. This is a negative same-side effect.
5. **Give the verdict.** Riders gain very little while drivers lose a fifth of their trips. This growth does little to strengthen the platform and may push drivers away.

#### Faded example: your turn

> [!question] 1,000 more men join a dating app  
> Men already outnumber women two to one. Step 1 is done: the newcomers are men, so "same side" means other men.
>
> 2. What happens to women, and which kind of effect is it?
> 3. What happens to other men, and which kind of effect is it?
> 4. What is your verdict on this growth, and what could a smaller rival do?

> [!check]- Answer & Why  
> 2. **Cross-side.** Women get more choice, but that gain is probably near saturation. If their inboxes flood with messages, the effect turns negative, because their attention is limited.  
> 3. **Same-side, negative.** More men compete for the same replies.  
> 4. **The user count rises while value may fall for both sides.** A smaller rival could limit messages or screen members. It would offer less quantity but a better experience, which matters once quantity has stopped helping.

#### Misconception: "Network value keeps rising steeply"

> [!question] Predict  
> A founder says: "We have 100 times our early user count, so each user can reach far more people. Our value and our moat have exploded." What is wrong?

> [!check]- Answer & Why  
> **Refute.** A related rule of thumb, often called *Metcalfe's law*, says network value grows roughly with the square of users. It comes from counting possible pairs: 10 users make 45 pairs, while 1,000 users make 499,500. But a possible connection is not a useful one. You do not want to message most strangers.
>
> **Repair.** Ask how many *relevant* participants one user needs, and how much one more would add now. A network can grow enormously while the typical user's experience barely changes.

The same repair answers two related claims:

- **"Network effects protect us automatically."** They protect only while the leader's value gap is large enough to matter.
- **"We were first, so we will stay ahead."** An early lead fades if a follower can also reach the flat part of the curve.

### Contrasting Cases

|  | Ride-hail (Uber, Lyft) | Home rental (Airbnb) | Messaging app | **Non-example:** Casper mattresses |
| --- | --- | --- | --- | --- |
| What the user wants | A car soon | A suitable stay | To reach particular people | A good mattress |
| Does another participant help? | Yes, through the other side | Yes, through the other side | Yes, on the same side, if you want to reach them | Another buyer does not improve your mattress |
| Where gains flatten | Early within a zone | Typically later, since variety matters | Once the people you care about are there | No network curve to draw |
| Main crowding risk | Too many drivers or riders for the other side | Hosts competing for guests | Spam | Not a network effect |

**Platform pair.** Uber and Lyft lost money for years while spending heavily to attract riders and drivers. Both later became profitable. Airbnb has generally earned higher operating margins (operating profit as a share of revenue) than either. `[Inference]` Differences in network shape and reach help explain this, but cost structure, business mix and management also matter. One comparison cannot isolate the cause.

**Popularity versus network.** Casper, which built its name selling mattresses directly to consumers online, struggled with losses and was taken private in 2022 far below its earlier private valuation. Many customers did not create a network effect. Smoother delivery or better advertising might improve operations, but rivals could copy much of it.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain why going from 400 to 1,600 drivers is worth less to a rider than going from 25 to 100.

> [!check]- Answer & Why  
> At 25 drivers, waits are long and there is much to improve. At 400, a car is already close, so extra drivers mostly cover ground that is already covered. In the model, the first step saves 6 minutes and the later step saves 1.5, despite adding far more drivers. That is saturation.

> [!question] 2. Discrimination  
> Classify each as same-side or cross-side, and as positive or negative. One may be neither.
>
> a. Another seller lists an identical phone case, burying existing sellers' listings.  
> b. Another player joins an online game, so other players find matches faster.  
> c. Another app maker joins a phone's app store, giving phone owners more choice.  
> d. Another advertiser joins a free video service, so viewers see more ads.  
> e. Another customer buys the same brand of toothbrush.

> [!check]- Answer & Why  
> a. **Same-side, negative:** sellers compete for limited attention.  
> b. **Same-side, positive:** players help other players. It can saturate once matches start almost instantly.  
> c. **Cross-side, positive:** an app maker helps phone owners.  
> d. **Cross-side, negative:** an advertiser makes viewing worse. Ad money could fund better content, but that is a separate, indirect effect.  
> e. **Neither:** the purchase does not change the toothbrush's value to others.

> [!question] 3. Novel transfer  
> A dog-walking platform says: "We have 600 walkers in this district and our rival has 150. Network effects make us untouchable."
>
> It fills 98% of requests within an hour, and the rival fills 96%. A failed request costs an owner about $10 in hassle. A walk costs the owner $1 less on the rival's service. Assume everything else is equal and switching is free.
>
> Is there a moat? Where does value go? What could the rival do?

> [!check]- Answer & Why  
> **The network moat is weak at this size.** The leader avoids 2 more failures per 100 requests, worth $0.02 \times 10$, or $0.20 per request. The rival's $1 discount is larger, so the owner is better off with the rival by $0.80 on average.
>
> **Value goes increasingly to customers** if the leader must cut prices to respond. Walkers may also gain if the platforms compete by taking a smaller cut of each payment.
>
> **Counter-moves:** the rival can keep prices low, or offer walkers more walks each by not oversupplying. Four times as many walkers may mean more competition among the leader's walkers.
>
> **What could change the verdict:** evidence of switching costs, a trusted brand, a cost advantage, or owners needing a much rarer kind of walker (so that extra variety still matters).

> [!question] 4. Spiral link: why prices get pushed down  
> Two platforms have both reached the flat part of the curve. One started three years earlier and has far more users. What should you expect for prices and profit, and why?

> [!check]- Answer & Why  
> Expect **pressure on prices and profit**. The larger platform adds little value beyond what its rival offers, which limits the premium it can charge. Its early start does not remove that limit. Returns can be pushed toward the cost of capital unless something else blocks imitation or keeps customers, such as switching costs, brand or a cost advantage. Saturation alone does not prove that profit will vanish.

### Retention Anchors

**Primitives**

- **Same-side effect:** a newcomer changes value for others on the same side.
- **Cross-side effect:** a newcomer changes value for the other side.
- **Saturation:** the next participant adds almost no value.
- **Negative network effect:** the next participant reduces value for others.

**Causal edges**

- Need already well served → saturation → smaller value gap between leader and rival.
- Smaller value gap → less room to charge more → a weaker network moat.
- More participants sharing something limited → crowding → negative effect.

**Refuted misconceptions**

- More possible connections does not mean equally more useful value.
- A larger network or an earlier start does not guarantee a moat.

**One question to carry forward:** *If one more user joins today, who is better off, who is worse off, and by enough to matter?*
