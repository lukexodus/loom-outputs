## War-Game the Reply: Able, Willing, Fast Enough?

### Advance Organizer

**Goal.** Given an attack on a business, play two rounds (attack, reply, counter-reply) and say which reply is **likely**, not merely possible.

**You already have:**

- **Head-on attacks** (Teams and Slack, Stories and Snapchat, Diapers.com): a strong rival goes straight at your customers.
- **Flank attacks** (Craigslist, minimills): an attacker starts where the defender has little reason to fight.
- **Contribution per unit:** price minus variable cost.

**Use this procedure when** someone says "we will do X and win", and at least one rival stands to lose from X.

The four new ideas:

| Idea | Plain question |
| --- | --- |
| **Capability to respond** | *Can* they make this reply (money, skills, assets, access to customers)? |
| **Incentive to respond** | Do they come out *better* by replying than by not? |
| **Response speed** | Does a working reply arrive *before* the customers are hard to win back? |
| **Second-round counter-move** | What does the attacker do next, and does the defender's answer change? |

> [!question] Entry Prediction  
> A market leader sells 100,000 subscriptions at $20 a month, with a variable cost of $8 each. A newcomer offers much the same thing for $14. If the leader does nothing, 10\% of its customers leave. The leader has plenty of cash and could cut to $14 tomorrow. **Will it?**

> [!check]- Answer & Why  
> **Probably not yet.**
>
> - Do nothing: $90{,}000 \times 12 = 1{,}080{,}000$ in monthly contribution.
> - Match the price (assume nobody leaves): $100{,}000 \times 6 = 600{,}000$.
>
> Matching gives up half the contribution on **every** customer to save the 10% who would leave. The leader is able to reply but has little incentive to. "It has the cash, so it will crush the newcomer" confuses *can* with *will*.

### Conceptual Why + Worked Example

#### Two attacks, two very different replies

**Case 1: Jio enters Indian mobile (2016).** Jio, backed by the conglomerate Reliance, launched with voice calls free for good and data about 80% below the prevailing industry rate. The established operators earned nearly 70% of revenue from voice, and they soon offered free calls on cheaper plans to hold their users. The reply was quick and costly: Airtel, the leader, reported a 54.9% year-on-year fall in net profit for October to December 2016, and Vodafone and Idea moved to merge. [Jio launches mother of all telecom battles +2](https://www.business-standard.com/article/companies/jio-launches-mother-of-all-telecom-battles-116090200007_1.html)

**Case 2: Dollar Shave Club (DSC) takes on Gillette.** DSC sold cheaper razor blades by online subscription, a direct-to-consumer (DTC) model, meaning no shop in between. Its viral launch was in 2012. Gillette's US share fell from 70% in 2010 to 54% in 2016, though not all of that was DSC's doing. Only in 2017 did Gillette make across-the-board price cuts averaging 12%. [unilever is selling dollar shave club after seven years +2](https://www.digitalcommerce360.com/2023/10/30/unilever-is-selling-dollar-shave-club-after-seven-years/)

|  | Indian operators | Gillette |
| --- | --- | --- |
| Able to cut price? | Yes, painfully | Yes, easily |
| What was under attack at the start | Most of the revenue | A lower-priced slice |
| Cost of waiting | Visible at once | Looked small for a while |
| Reply | Fast, broad | Slow, partial at first |

**What separates them** `[Inference]`: both defenders were large and capable. The difference was the incentive. When the attack hits the core, waiting is expensive. When it nibbles an edge, matching it means cutting your own price to many customers who were staying anyway.

**The attacker's head start was not a moat either.** Unilever bought DSC in 2016 for an estimated $1 billion. By 2021 its CEO said DSC had not delivered as expected, and in 2023 Unilever sold control, keeping 35%. Moving first got DSC attention and customers. It did not guarantee lasting profit. [retailtouchpoints](https://www.retailtouchpoints.com/topics/market-news/unilever-sells-dollar-shave-club-as-it-refocuses-on-core-strategic-growth-areas)[retailbrew](https://www.retailbrew.com/stories/2023/10/27/unilever-sells-dollar-shave-club-amid-strategy-shift)

#### The procedure

```mermaid
flowchart TD
    A["Round 1: name the attack and the customers it targets"] --> M["List replies: ignore, match, targeted offer, copy, bundle"]
    M --> B{"Able? Can the defender do it"}
    B -- "No" --> N["Drop that reply"]
    B -- "Yes" --> C{"Willing? Does it beat doing nothing"}
    C -- "No" --> W["Likely: ignore or token reply"]
    C -- "Yes" --> D{"Fast? Lands before customers are stuck"}
    D -- "No" --> L["Likely: late reply, attacker keeps a foothold"]
    D -- "Yes" --> E["Likely: effective reply"]
    W --> R["Round 2: attacker counters"]
    L --> R
    E --> R
    R --> Z["Run Able, Willing, Fast again"]
```

**Why this order?** A reply the defender cannot make needs no profit arithmetic. A reply it can make but loses by making is possible but unlikely. A reply that is profitable but late may change nothing.

#### Finding where "willing" flips

Return to the Entry Prediction. Let $s$ be the share of customers who would leave if ignored. Assume matching keeps, or wins back, all of them.

$$
100{,}000 \times (1-s) \times 12 = 100{,}000 \times 6 \quad\Rightarrow\quad s = 0.5
$$

Below 50%, ignoring earns more. Above 50%, matching does. So "they won't respond" is never permanent: **an attacker's success can create the incentive to fight it.**

#### The two clocks

<svg viewBox="0 0 640 170" width="100%" role="img" aria-label="Two clocks (svg_diagram): the defender's reply lands after the attacker's customers have become hard to win back">  
<title>Two clocks (svg_diagram)</title>  
<g font-family="sans-serif" font-size="13" fill="currentColor">  
<text x="10" y="20" font-weight="bold">Two clocks (svg_diagram)</text>  
<text x="10" y="52">Attacker: time until customers are hard to win back</text>  
<rect x="10" y="60" width="330" height="16" fill="none" stroke="currentColor" stroke-width="2" />  
<text x="10" y="102">Defender: notice + decide + build a working reply</text>  
<rect x="10" y="110" width="500" height="16" fill="currentColor" fill-opacity="0.3" stroke="currentColor" />  
<line x1="340" y1="56" x2="340" y2="145" stroke="currentColor" stroke-dasharray="4 4" />  
<text x="346" y="150">window closes</text>  
<text x="518" y="123">reply lands late</text>  
</g>  
</svg>

Customers become hard to win back through things you have met: switching costs, the attacker reaching efficient scale, or a strong network effect.

#### Worked Example: Netflix and Blockbuster, two rounds

You saw why Blockbuster could not *simply* copy Netflix: copying meant cannibalizing its stores and late fees. But it did eventually fight. Stand in early 2007 and run the procedure.

**Round 1: the reply already on the table.** In November 2006 Blockbuster launched Total Access, which let online subscribers return DVDs at a store and get another immediately. [globest](https://globest.com/2007/07/02/keyes-of-7-eleven-takes-blockbuster-helm)

1. **Able?** Yes. It had stores plus an online service, a combination Netflix lacked. *Why it matters:* the strongest reply uses something the attacker cannot quickly copy.
2. **Willing?** Yes, for now, but at a high price. It reportedly lost about $2 on each in-store exchange, hoping subscriber growth would later make it pay. *Why it matters:* a reply that loses money lasts only as long as someone will fund it. [CNBC](https://www.cnbc.com/2020/09/22/how-netflix-almost-lost-the-movie-rental-wars-to-blockbuster.html)
3. **Fast?** Late, since Netflix already had millions of subscribers, but not too late: DVD renters could still switch easily.

**Round 2: the counter and the re-check.**

4. **Netflix's counter.** Netflix lost 55,000 subscribers in the second quarter of 2007, then cut $1 from its two most popular plans. *Why it matters:* the attacker does not stand still. It raises the cost of continuing the fight. [CNBC](https://www.cnbc.com/2020/09/22/how-netflix-almost-lost-the-movie-rental-wars-to-blockbuster.html)[thedailyrecord](https://thedailyrecord.com/2007/07/25/netflix-woes-deepen-with-plunging-stock-web-site-outage/)
5. **Re-run Blockbuster.** Able to keep bleeding? Doubtful: it lost $49 million in the first quarter and $35.3 million in the second, and carried heavy debt. Willing? Its leadership was changing under pressure from a large shareholder. [NBC News](https://www.nbcnews.com/id/wbna19981152)
6. **Prediction** `[Inference]`: Blockbuster pulls back. **Kill condition** for this prediction: Blockbuster secures fresh funding and publicly commits to Total Access through the losses.

**What happened.** The new CEO charged extra for unlimited free in-store exchanges, and about 500,000 online subscribers left. Netflix passed 7 million subscribers that quarter. [honoluluadvertiser](https://honoluluadvertiser.com/article/2007/Nov/18/bz/hawaii711180338.html)[chainstoreage](https://chainstoreage.com/news/blockbuster-ups-prices-dvd-service)

This is a reconstruction with hindsight. The outgoing CEO, John Antioco, later argued that Blockbuster could have rivaled Netflix had the online strategy continued. That cannot be tested. [CNBC](https://www.cnbc.com/2020/09/22/how-netflix-almost-lost-the-movie-rental-wars-to-blockbuster.html)

### Faded Example

*Fictional case.* NorthGym has 10,000 members at $40 a month, with a variable cost of $10 each. BareGym opens at $25. If ignored, 1,500 NorthGym members leave.

NorthGym can do one of three things:

- **Ignore.**
- **Match:** charge everyone $25. Nobody leaves.
- **Basic tier:** add a no-frills $25 plan. All 1,500 would-be leavers take it, but 2,000 loyal members also downgrade to it.

Step done for you, **Ignore:** $8{,}500 \times 30 = 255{,}000$.

> [!question] Fill the missing steps
>
> 1. Contribution under **Match**?
> 2. Contribution under **Basic tier**?
> 3. Which reply is likely now?
> 4. At what share of would-be leavers does Basic tier start to beat Ignore?
> 5. Give BareGym one sensible second-round counter-move.

> [!check]- Answer & Why
>
> 1. $10{,}000 \times 15 = 150{,}000$. The price cut applies to everyone, including members who would have stayed.
> 2. $6{,}500 \times 30 + 3{,}500 \times 15 = 247{,}500$. The tier limits the damage, but the downgrades are cannibalization.
> 3. **Ignore** (255,000 beats 247,500). The margin is small, so this prediction is fragile.
> 4. With $s$ as the share leaving: $300{,}000(1-s) = 270{,}000 - 150{,}000s$, so $s = 0.2$. Above **20%**, the basic tier wins.
> 5. Grow where NorthGym loses few members (stay under the 20% trigger), or sign members to longer plans before a basic tier can launch. The first lowers NorthGym's incentive. The second beats its response speed. Both carry costs: slower growth, or discounts to win commitment.

### Boundary Conditions & Failure Modes

| Where it breaks | Why | What to do |
| --- | --- | --- |
| The defender fights at a loss | It may be protecting other products, or warning off future entrants | Count profit across the whole company, not one product |
| Managers and owners want different things | A short-term boss may wait while a long-term owner would act | Ask who decides and what they are judged on |
| You are guessing the defender's numbers | Outsiders rarely know costs or the share that will leave | Use a low and a high case, and check whether the answer flips |
| Several defenders | One rival's price cut changes the others' arithmetic | War-game the most exposed one first, then the next |

**Traps to refute:**

- **"Rivals will stand still."** Netflix cut price. Gillette eventually cut too.
- **"Rivals will throw everything at us."** Full retaliation is often the defender's most expensive option.
- **"We execute better."** Being efficient is not a barrier if a willing rival can copy what you do. Ask what they would have to *give up* to copy it (a real trade-off) versus what they merely have not done yet (a copyable edge).
- **"We have a network effect, so no reply can work."** If users multi-home (use both services) cheaply, a rival can gain ground without asking anyone to leave you.

### Exit Check (Unassisted Problem & Transfer)

> [!question] A. Unassisted problem (fictional)  
> A software firm has 5,000 customers at $100 a month, with a variable cost of $20. An entrant charges $60. If the firm does nothing, 10\% leave soon and 60\% will have left within two years. Leavers sign three-year contracts and cannot be won back during that time. A price cut to $60 takes effect at once and stops anyone else leaving.
>
> 1. Compare ignoring and matching **today**, when 10% would leave.
> 2. Compare monthly contribution **in two years** for never replying and for matching now.
> 3. What happens if the firm waits until 60% have gone, then matches?
> 4. Which reply do you predict?

> [!check]- Answer & Why
>
> 1. Ignore: $4{,}500 \times 80 = 360{,}000$. Match: $5{,}000 \times 40 = 200{,}000$. Waiting looks far better today.
> 2. Never reply: $2{,}000 \times 80 = 160{,}000$. Match now: $5{,}000 \times 40 = 200{,}000$. The ranking reverses.
> 3. $2{,}000 \times 40 = 80{,}000$, the worst result. The lost customers are locked away, so the cut only discounts the loyal ones. This is why response speed matters.
> 4. It depends on the decision-maker's time horizon, so say so. A manager judged on this quarter likely ignores, and later still should not cut across the board. A long-term owner has reason to reply early, ideally with an offer aimed only at at-risk customers if one can be built. The month-24 comparison alone does not settle total profit, because ignoring earns more in the early months.

> [!question] B. Transfer (fictional pitch)  
> TutorLoop, an app for booking private tutors, pitches: "MegaChat, the giant messaging app, is too slow to copy us, and our network effect protects us anyway."
>
> Known: most TutorLoop users and tutors already use MegaChat. MegaChat could build basic booking in about six months. It earns from advertising and charges nothing for bookings. Using both apps costs a tutor almost nothing. Tutoring is currently a tiny market.
>
> Play two rounds. Give the likely reply, one counter-move, and a kill condition.

> [!check]- Answer & Why  
> **Able:** yes. MegaChat already has the users and can build the feature.
>
> **Willing:** weak today. It has no booking revenue to cannibalize, but a tiny market may not earn engineering attention. If tutoring visibly grows and keeps people in MegaChat longer, the incentive rises.
>
> **Fast:** six months is fast if TutorLoop's users can still leave easily, and cheap multi-homing suggests they can.
>
> **Likely round 1** `[Inference]`: MegaChat does little while the market is tiny, then adds basic booking if the category grows. Neither "never" nor "an all-out war now" is the best forecast.
>
> **Round 2:** TutorLoop takes on work MegaChat is unlikely to want, such as checking tutors, refunding missed lessons, and settling disputes. These need staff for a small niche, so MegaChat has a weaker incentive to match them. Customers must also value them enough to pay.
>
> **Kill condition:** MegaChat launches booking with tutor checks and refunds, or TutorLoop's tutors move most of their repeat bookings to MegaChat.
>
> **What the pitch got wrong:** "slow" is unsupported, and a network effect with cheap multi-homing is weak protection.

### Retention Anchors

**Decision triggers**

- "They have the money to crush us" → check *willing*.
- "They would never bother" → find the share lost at which that flips.
- "They are too slow" → compare the two clocks.
- After any predicted reply → ask what the attacker does next.

**Invariants**

- Possible is not the same as likely.
- A reply must beat **doing nothing**, over the time horizon the decision-maker cares about.
- A forecast needs a kill condition.

**Common errors**

- Counting only the customers saved by a price cut, not the discount given to those who would have stayed.
- Assuming lost customers can always be won back.
- Treating today's incentive as permanent.
- Stopping after round 1.

**Sources:** [Jio launch](https://www.business-standard.com/article/companies/jio-launches-mother-of-all-telecom-battles-116090200007_1.html) · [Indian telecom aftermath](https://www.businesstoday.in/amp/magazine/cover-story/story/the-battle-for-india-81250-2017-04-07) · [Gillette share](https://www.businessinsider.in/Customers-are-leaving-Gillette-in-droves-and-now-the-company-is-taking-drastic-measures-to-stop-the-bleeding/articleshow/58068304.cms) · [Unilever's DSC sale](https://www.retailbrew.com/stories/2023/10/27/unilever-sells-dollar-shave-club-amid-strategy-shift) · [Blockbuster vs Netflix](https://www.cnbc.com/2020/09/22/how-netflix-almost-lost-the-movie-rental-wars-to-blockbuster.html)
