## eBay and Taobao: How a Leading Network Lost China

> **[Inference] This label covers the whole unit.** The dated events and figures with citations come from published sources. Explanations of *why* things happened, and forecasts, are interpretations that I cannot verify as proven causes. Examples marked **hypothetical** are invented for practice.

### Advance Organizer

**Where you are:** Chapter 6, on platforms and network effects. You need these ideas first:

| You already know | One-line refresher |
| --- | --- |
| Cross-side network effect | More buyers make a marketplace more useful to sellers, and the reverse. |
| Multi-homing and its cost | Using rival platforms at once, and what that takes in money or effort. |
| Leaky network (two apps, one dashboard) | A driver running two ride apps shows how users can slip easily between networks. |
| First is not forever (Friendster, AltaVista) | Arriving early does not by itself keep you ahead. |
| Local vs. global network (Uber, Airbnb) | A network only helps across the area where its users can actually serve each other. |

**The problem this unit solves:** a company leads a network market. Will the market pile up on that leader, or can a rival still get started?

You will learn three ideas in order: how a network **starts**, how it **runs away** from rivals, and **when** that runaway happens.

> [!question] Entry Prediction  
> A marketplace holds over 75% of its country's online consumer-to-consumer trade (people selling to people). A newcomer launches and charges sellers nothing. Which do you predict, and why?
>
> - A. The leader wins, because more users attract more users.
> - B. The newcomer wins, because free beats paid.
> - C. It depends. Name what it depends on.

> [!check]- Answer & Why  
> **C.** A ignores that users can leave, and that many future users have not chosen yet. B ignores that a free marketplace with nobody in it is still useless. It depends on how much a user gains from the crowd, how costly it is to use both, and whether the newcomer offers something some users want more.

### Concrete-to-Abstract Model

#### The case

eBay entered China by buying a local leader, EachNet. It completed the purchase in 2003, when the site held about 90 percent market share. Other sources give lower figures, partly because share can be measured in different ways. [infoworld](https://www.infoworld.com/article/2659320/techology-business/foreign-internet-firms-struggle-in-china.html)

Alibaba launched Taobao that same year. The two offers differed:

- eBay charged fees on listings and commissions on transactions. A listing fee is paid to post an item; a commission is a cut of each sale. [knowledge.insead.edu](https://knowledge.insead.edu/strategy/what-war-between-alibaba-and-tencent-says-about-strategy)
- Taobao listed for free and let buyers and sellers message each other.
- Taobao added Alipay, an **escrow** service: payment sat in a secure account until buyers received their purchase and were satisfied. [knowledge.insead.edu](https://knowledge.insead.edu/strategy/what-war-between-alibaba-and-tencent-says-about-strategy)

One source reports that between 2003 and 2005, Taobao's share grew from 8% to 59%, while eBay China's fell from 79% to 36%. In December 2006, eBay moved its China business into a joint venture with politically well-connected Tom Online. By mid-2007, another measure showed eBay at 7 percent and Taobao at 82 percent. [www.wikipedia.org +2](https://www.wikipedia.org/wiki/Taobao)

#### Why did it happen? Several explanations compete

| Explanation | Evidence |
| --- | --- |
| Price | Taobao was free; eBay was not. |
| Trust and fit | Chat and escrow helped strangers deal with each other. |
| Site disruption | EachNet's founder blames its decision to move its technology platform from China to the US, after which the service was slow. |
| Price was overrated | One research firm's surveys found eBay's listings fees were not one of the top five reasons users preferred Taobao. [globaltimes](https://www.globaltimes.cn/content/455952.shtml)[wharton.upenn.edu](https://knowledge.wharton.upenn.edu/?p=6022) |

[Inference] These probably worked together. One historical case cannot isolate which mattered most, so "Taobao won because it was free" is too simple.

#### Idea 1: The cold-start problem

**Concrete (hypothetical):** you open a weekend flea market. Sellers ask, "How many shoppers come?" Shoppers ask, "How many stalls are there?" Both answers are zero.

**The cold-start problem:** a new network is worth little to each group until enough of the other group is already there, so neither has a reason to join first.

| Way to get started | Flea market version (hypothetical) |
| --- | --- |
| **Subsidize** one side (charge it nothing, or pay it) | Free stalls for sellers |
| **Start small and dense** | One neighborhood, only used books |
| **Be useful with no crowd** | Give sellers a free tool that tracks their stock |
| **Supply one side yourself** | Run the first ten stalls with your own goods |

Free listings were Taobao's subsidy. Chat and escrow made each trade safer, which gave people a reason to choose it while it was still the smaller site.

> [!question] Checkpoint 1  
> A new dog-walking app spends all its money on ads to dog owners. It has almost no walkers. What goes wrong?

> [!check]- Answer & Why  
> Owners arrive, find nobody to book, and leave. The ads bought one side of a two-sided network. The app must first secure walkers, ideally in one small area, so that the first owners get a booking.

#### Idea 2: Market tipping

**Concrete (hypothetical):** your flea market and a rival each draw some shoppers. One week yours gets noticeably busier. Sellers move to you, so shoppers find more there, so more sellers move.

**Market tipping:** a lead starts feeding itself, and new or switching users increasingly choose the same platform.

```mermaid
flowchart LR
    A[More buyers] --> B[Selling here is worth more]
    B --> C[More sellers]
    C --> D[Buying here is worth more]
    D --> A
    E[Entry tactic: free listings, trust tools] --> C
    E --> A
```

The loop does not care who arrived first. It rewards whoever keeps it turning. A leader's users are **today's** users. [Inference] In a young, fast-growing market like China's then, users who had not yet joined could tip it the other way.

#### Idea 3: Winner-take-most conditions

**Winner-take-most** means one platform ends up with the large majority, while others may survive with small shares. A standard framework says this is likely when three things hold together: strong network effects, a cost to multi-homing, and little demand for differentiated features (special things only some users want). [questromworld.bu.edu](https://questromworld.bu.edu/platformstrategy/wp-content/uploads/sites/49/2025/07/PlatStrat2025_paper_129.pdf)

```mermaid
flowchart TD
    Q1{Does a bigger crowd keep adding a lot of value?}
    Q1 -- No --> S[Several platforms likely]
    Q1 -- Yes --> Q2{Is using two platforms costly?}
    Q2 -- No --> S
    Q2 -- Yes --> Q3{Do groups want clearly different things?}
    Q3 -- Yes --> S
    Q3 -- No --> W[Winner-take-most likely]
```

Treat this as a forecasting guide. Real answers come in degrees.

#### Contrast pairs

**Same company, different country.** In Japan, Yahoo's auction site was already ahead when eBay arrived; an eBay executive recalled it having 500,000 listings. eBay closed its site in 2002 after failing to catch Yahoo Japan, which also is the country's largest portal (a popular front-page website). [Inference] In Japan the early leader held; in China it did not. A head start matters only if it is converted into a loop that rivals cannot interrupt. [stvp.stanford.edu](https://stvp.stanford.edu/wp-content/uploads/sites/3/2024/09/ebay-vs-yahoo-in-japan-what-would-you-do-differently-transcript.pdf)[informationweek](https://www.informationweek.com/it-sectors/ebay-to-offer-listings-through-yahoo-japan)

**Different kind of market.** [Unverified] From background knowledge not checked for this unit: in US ride-hailing, Uber and Lyft have both continued operating. [Inference] The diagram suggests why. A rider gains little once cars arrive quickly (saturation), the network is local, and both riders and drivers can run two apps cheaply.

**The invariant (the rule that stays true across cases):** a user picks the platform that is worth more **to that user**, counting the crowd, the price, the features, and the cost of switching. Crowd size is only one term.

### Worked -> Faded Practice + Misconception Repair

#### Worked example (hypothetical numbers)

A seller compares two sites each month. Each buyer on a site is worth $0.10 to her.

|  | Old site | New site |
| --- | --- | --- |
| Buyers | 800 | 200 |
| Crowd value | $80 | $20 |
| Fee | −$30 | $0 |
| Value of chat and escrow | $0 | +$40 |
| **Net value** | **$50** | **$60** |

**Step 1, value the crowd.** $800 \times 0.10 = 80$ and $200 \times 0.10 = 20$. *Why:* this isolates the network effect.

**Step 2, add price and features.** Old: $80 - 30 = 50$. New: $20 + 40 = 60$. *Why:* users respond to the whole package.

**Step 3, compare.** She picks New, despite it having a quarter of the buyers.

**Step 4, find the largest gap New can survive.** With $B$ for buyers, New wins while:

$$
0.10B_{new} + 40 > 0.10B_{old} - 30
$$

This simplifies to $B_{old} - B_{new} < 700$. *Why:* it shows how much protection the old site's crowd really gives.

**Step 5, check the loop.** If sellers move, New becomes more useful to buyers. If buyers follow, the gap shrinks and New's case strengthens.

This simple model assumes every extra buyer is worth the same and that she picks only one site. Saturation or cheap multi-homing would change the answer.

> [!question] Faded step  
> Later, Old has 700 buyers and New has 500. Old now cuts its fee to $0. Which site does the seller pick? How few buyers could New have and still match Old?

> [!check]- Answer & Why  
> Old is worth $0.10 \times 700 = 70$. New is worth $0.10 \times 500 + 40 = 90$. She picks **New**.
>
> To match: $0.10B + 40 = 70$, so $B = 300$.
>
> **Why:** the fee cut removes Old's price handicap but not New's feature lead. A response that arrives after the crowd gap has narrowed can be too late. In the real case, one account says that even after eBay offered free listings in early 2006, they still lost customers to Taobao. [wharton.upenn.edu](https://knowledge.wharton.upenn.edu/article/ebays-deal-with-tom-online-offers-some-timely-lessons-for-managers-of-global-online-companies/)

#### Misconception repair

**"The platform with the most users has already won."** EachNet had a large lead and lost it. A lead protects you only as far as the crowd's value exceeds what a rival offers in price, features and trust. Users still to come count too.

**"Every network market ends with one winner."** Cheap multi-homing, early saturation, local reach or distinct user tastes can each leave room for several platforms.

**"Network effects make a moat automatically."** Apply the benefit-and-barrier test. The crowd gives a benefit. A barrier exists only if rivals cannot cheaply pull that crowd away.

**"Run the operation better and you win."** Reliable service matters, as the migration complaint shows. But Taobao also made **different choices**. [Inference] For eBay, matching free listings meant giving up fee income it relied on elsewhere, which resembles counter-positioning.

**Winning users is not the same as capturing value.** Taobao gave up listing fees to build its crowd. A later account reports that it remained free to use, but vendors pay to advertise on the site. Always ask both questions: who gets the users, and who eventually gets paid? [VICE](https://news.vice.com/article/biggest-ipo-ever-alibaba-sells-out)

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> In four sentences or fewer, explain how a smaller platform can overtake a larger one that has real network effects. Use "cold start" and "tipping."

> [!check]- Answer & Why  
> A strong answer: "The newcomer gets past the cold start by making joining attractive before it has a crowd, for example with free listings and trust tools. Users who value that package join, especially those not yet committed to the leader. Their arrival makes the newcomer more useful to the other side. If that loop strengthens enough, the market tips toward the newcomer."
>
> **Why it works:** it names a reason to join *before* the crowd exists, then the loop that takes over.

> [!question] 2. Judge a new pitch (hypothetical)  
> "LeadCo has 70% of online house-cleaner bookings in one city. We will take over the whole country by being bigger." Households usually keep one trusted cleaner, can pay that cleaner directly after meeting, and cleaners list on several apps for free. LeadCo takes 20% of each booking.
>
> Decide: (a) Will the market tip? (b) How could a rival start? (c) Is there a durable moat, and where does value go?

> [!check]- Answer & Why  
> **(a) Winner-take-most looks unlikely.** Cleaners multi-home for free. The network is local, so size in one city does little in another. Once a household has a cleaner it likes, extra choice adds little.
>
> **(b) A plausible entry:** pick one neighborhood, charge cleaners a much lower cut, and offer something useful without a crowd, such as free scheduling and payment tools for their existing clients. This gets cleaners in first, which answers the cold start.
>
> **(c) The moat looks weak.** Disintermediation (dealing directly, skipping the app) lets both sides avoid the 20%. [Inference] Much of the value would likely stay with households and with cleaners who have trusted relationships. Insurance, guarantees or fast replacement cleaners could raise the platform's added value, but you would need retention evidence to show it.
>
> **Why:** you tested what keeps each side on the platform instead of accepting "bigger" as the answer.

### Retention Anchors

**Core ideas**

| Term | Meaning | Question to ask |
| --- | --- | --- |
| Cold-start problem | Neither side joins until the other is there. | Why would the *first* user join? |
| Market tipping | A lead begins feeding itself. | Is the loop speeding up, and for whom? |
| Winner-take-most conditions | Strong effects, costly multi-homing, little demand for difference. | Which condition is weak? |

**Causal chain:** reason to join early → one side arrives → the other side gains value → the loop strengthens → tipping, **if** the three conditions hold.

**Boundary conditions**

- A local network tips locally, if at all.
- A current lead says less when most users have not yet chosen.
- Saturation and cheap multi-homing weaken the loop.
- A tipped market can still earn little if the winner cannot charge without losing users.

**Next:** in the following unit, you will grade a network-effect pitch yourself.
