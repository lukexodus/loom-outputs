## First-Price Shading and the Winner's Curse

### Advance Organizer

You already know one auction rule: the second-price sealed bid. This unit changes two things, one at a time.

| Question | What changes | New idea |
| --- | --- | --- |
| What if the winner pays **their own** bid? | The payment rule | **Bid shading** |
| What if nobody knows what the item is worth? | The information | **Common value** and the **winner's curse** |

Three refreshers:

- **Chance-weighted average:** multiply each outcome by its chance, then add the results.
- **The used motorbike:** a seller saying "yes" to your price is itself news, because owners of bad bikes say yes more readily.
- **Second-price auction:** the top bidder wins but pays the runner-up's bid, so bidding your true value is a dominant strategy.

The problem solved here is how to bid when your own bid sets your price, and when winning tells you something you did not want to hear.

> [!question] Entry Prediction  
> A sealed jar of cash is auctioned. Five people each estimate its contents. Each person's estimate is sometimes high and sometimes low, but **right on average**. Everyone bids exactly their estimate, and the highest bidder pays their own bid.
>
> Over many such jars, will the winners gain, break even, or lose? Commit to an answer and a reason.

> [!check]- Answer & Why  
> **They lose.** The estimates are right on average, but the auction does not pick an average estimate. It picks the **highest** one, and the highest of five is usually too high. Step 3 below puts a number on the loss.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Why bid below your value?

A **first-price sealed-bid auction** works like this: each bidder submits one hidden bid, the highest bid wins, and the winner pays what they bid.

Mara values a market-stall permit at $100. This is a **private value**: she knows what it is worth to her. If she bids $100 and wins, she pays $100 for something worth $100 to her and gains nothing.

So she bids less than her value. This is **bid shading**. The trade-off is that a lower bid earns more if it wins but wins less often.

**Worked example.** Suppose her one rival's bid is equally likely to be anywhere from $0 to $100. Then a bid of $60 wins with a 60% chance.

| Mara's bid | Chance of winning | Gain if she wins | Chance-weighted gain |
| --- | --- | --- | --- |
| $100 | 100\% | $0 | $0 |
| $80 | 80\% | $20 | $16 |
| $60 | 60\% | $40 | $24 |
| **$50** | **50\%** | **$50** | **$25** |
| $40 | 40\% | $60 | $24 |
| $20 | 20\% | $80 | $16 |

Why does the best bid sit in the middle? Raising a bid has a marginal benefit (more chances to win) and a marginal cost (paying more in the cases you would have won anyway). That cost resembles a seller's price cut on earlier units. Mara should raise her bid only while the benefit covers the cost.

#### Step 2: When everyone shades

Now let the rival think too. Suppose there are two bidders, each value is equally likely to be anywhere from $0 to $100, and each cares only about average gain.

**Claim:** "both bid half their value" is a Nash equilibrium.

**Test it for a unilateral deviation.** If the rival bids half their value, rival bids run from $0 to $50. A bid of $40 therefore wins 40 out of 50 times, or 80\%. If your value is $80:

| Your bid | $20 | $30 | **$40** | $50 |
| --- | --- | --- | --- | --- |
| Chance of winning | 40% | 60% | **80%** | 100% |
| Gain if you win | $60 | $50 | **$40** | $30 |
| Chance-weighted gain | $24 | $30 | **$32** | $30 |

Half your value is your best response, and the same holds for your rival.

> [!question] Faded step  
> Your value is now $60 and the rival still bids half their value. Compare bids of $20, $30 and $40. Which is best?

> [!check]- Answer & Why
>
> - $20: 40\% × $40 = $16
> - **$30: 60\% × $30 = $18**
> - $40: 80\% × $20 = $16
>
> $30 is best, again half your value. Going higher buys extra wins at too high a price, and going lower gives up too many wins.

The "half" is specific to this setup. With more rivals you shade **less**, because a low bid is more likely to be beaten. Under the same assumptions with $n$ bidders, the equilibrium bid is $\frac{n-1}{n}$ of your value: half with 2 bidders, four-fifths with 5.

#### Step 3: The jar nobody can see inside

The jar is different from the permit. It holds the same amount of money whoever wins it, but no bidder knows the amount. This is a **common value**: one worth, shared by all, seen only through imperfect estimates.

Say the jar truly holds $100. Each estimate is off by −$20, $0 or +$20, each equally likely, and one person's error has no link to another's.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 190" width="100%" role="img">  
<title>Five estimates around a true value of 100, with the highest one winning (svg_diagram)</title>  
<line x1="40" y1="130" x2="480" y2="130" stroke="currentColor" stroke-width="2" />  
<line x1="260" y1="35" x2="260" y2="138" stroke="currentColor" stroke-width="1.5" stroke-dasharray="5 4" />  
<text x="260" y="22" text-anchor="middle" fill="currentColor" font-size="14">true value: 100</text>  
<circle cx="100" cy="112" r="8" fill="currentColor" />  
<circle cx="260" cy="112" r="8" fill="currentColor" />  
<circle cx="260" cy="90" r="8" fill="currentColor" />  
<circle cx="260" cy="68" r="8" fill="currentColor" />  
<circle cx="420" cy="112" r="9" fill="`#e8590c`" />  
<circle cx="420" cy="112" r="15" fill="none" stroke="`#e8590c`" stroke-width="2" />  
<text x="420" y="82" text-anchor="middle" fill="`#e8590c`" font-size="14">wins: 20 too high</text>  
<text x="100" y="152" text-anchor="middle" fill="currentColor" font-size="13">80</text>  
<text x="260" y="152" text-anchor="middle" fill="currentColor" font-size="13">100</text>  
<text x="420" y="152" text-anchor="middle" fill="currentColor" font-size="13">120</text>  
<text x="260" y="178" text-anchor="middle" fill="currentColor" font-size="13">The five estimates average 100. The auction picks 120.</text>  
</svg>

With just two bidders, list all nine equally likely cases and record the **higher** error:

| Your error ↓ / Rival's error → | −20 | 0 | +20 |
| --- | --- | --- | --- |
| **−20** | −20 | 0 | +20 |
| **0** | 0 | 0 | +20 |
| **+20** | +20 | +20 | +20 |

The higher error is +20 in five cases, 0 in three and −20 in only one. Its average is $(5 \times 20 - 1 \times 20)/9 \approx +8.9$.

The same counting for more bidders gives:

| Bidders | 1 | 2 | 5 | 10 |
| --- | --- | --- | --- | --- |
| Average error of the highest estimate | $0 | +$8.9 | +$17.3 | +$19.7 |

Each person is right on average, but **the winner is not**. If everyone bids their raw estimate, winners among five bidders lose about $17.30 per jar on average. This loss from failing to allow for what winning reveals is the **winner's curse**.

#### Step 4: The abstract rule

$$
\text{bid} = \text{estimate} - \text{winning discount} - \text{profit margin}
$$

- The **winning discount** corrects your belief: "If I win, my estimate was probably the high one."
- The **profit margin** is ordinary bid shading: "I want to pay less than I think it is worth."
- With a private value, the winning discount is zero.

**Worked example.** Five bidders, the error pattern above, and your estimate is $150. Assume that everyone bids higher when their estimate is higher, and that before looking you had no reason to favour one true value over nearby ones.

1. **Imagine you have won.** Why first? Your bid only costs you money in that case.
2. **Apply the discount.** The jar is then worth on average $150 - 17.3 = 132.7$.
3. **Treat $132.70 as your ceiling.** Paying more loses money on average.
4. **Subtract a margin.** If you choose $10, bid about $122.70. The $10 is an illustration, not a calculated best margin.

> [!question] Faded example  
> Same error pattern, **two** bidders, and your estimate is $70. You want a $5 margin. What do you bid, and what is wrong with bidding $70?

> [!check]- Answer & Why  
> The discount is $8.90, so your ceiling is $70 - 8.9 = 61.1$. With a $5 margin, bid about **$56.10**.
>
> Bidding $70 ignores that winning makes a high error more likely. Among raw-estimate bidders in this two-person auction, the winner loses $8.90 on average.

### First-Principles Mechanism & Misconceptions

```mermaid
flowchart TD
    V["True value: same for all, unknown"] --> E["Each estimate = true value + own error"]
    E --> R["Higher estimate leads to higher bid"]
    R --> W["Highest bid wins"]
    N["More bidders"] -->|"pushes the top error higher"| W
    W --> S["Winner likely had a large upward error"]
    S --> Q{"Did the bid allow for this?"}
    Q -->|"No"| L["Overpays on average"]
    Q -->|"Yes"| P["Avoids the curse on average"]
```

**Why it happens:** winning is a filter. It does not change the jar or your estimate. It changes **which situations you end up paying in**, and those lean toward the ones where you guessed high.

**Predict → Refute → Repair**

> [!question] Predict  
> You outbid four others for the jar. A friend says, "You won, so your estimate must have been good." Using the five-bidder case, what is the chance your estimate was too high?

> [!check]- Answer & Why  
> About **87%** (211 of 243 equally likely error combinations have at least one +20 error). The chance it was exactly right is about 13%, and the chance it was too low is under 1%.
>
> **Refute:** winning does not confirm your estimate. It shows that nobody else's estimate led them to bid above you, which is a warning.
>
> **Repair:** before bidding, ask, "If I learn that I have won, what will I then think it is worth?" Bid from that number.

**Boundary conditions**

- The curse needs an **uncertain** value, **differing** estimates and a winner picked by those estimates. If everyone knows the jar holds $100, there is nothing to misjudge.
- Correcting protects you **on average**. A careful bidder can still lose on a particular jar.
- Many real items mix both kinds of value. A house has a personal value to you and an uncertain resale value shared with others.
- More competition does not repair this information problem. With more bidders, the top estimate tends to be further off.

This was noticed in real markets: in 1971, three petroleum engineers (Capen, Clapp and Campbell) argued that winners of oil-drilling rights were often earning poor returns for this reason.

### Contrasting Cases

|  | **Private value** | **Common value** |
| --- | --- | --- |
| **First-price** (pay your bid) | A permit for your own stall: shade for margin, no winning discount | A jar of cash: winning discount **and** margin |
| **Second-price** (pay runner-up) | Bid your true value | Discount your estimate; bidding it raw is no longer dominant |

The bottom-right cell matters. "Bid your value" relied on knowing your value. In the five-person jar case, raw-estimate bidders paying the second-highest bid still lose about $9.90 on average. The rule softens the problem without removing it.

**The mirror image.** A city asks five firms to bid on repairing a bridge and hires the **lowest** bid. The true cost is similar for all but uncertain. The winner is likely the firm that **underestimated** the cost most, so each firm should raise its bid to correct for winning.

**Non-example.** You bid on dinner with an old friend at a charity auction. Someone else's lower bid says nothing about how much you enjoy your friend's company. You may shade, but there is no winner's curse.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Explain in two or three sentences how every bidder can be right on average while the winner overpays.

> [!check]- Answer & Why  
> "Right on average" describes all of a bidder's estimates, including the ones that lose. Payment happens only on winning, and winning is more likely when the estimate is high. Among winning cases, errors therefore lean upward.

> [!question] 2. Discrimination  
> Which carry a winner's curse risk?  
> (a) A painting you will hang at home and never sell.  
> (b) An unopened storage unit that every bidder plans to resell.  
> (c) A lowest-bid contract to clear storm debris of unknown volume.

> [!check]- Answer & Why
>
> - **(a) Little or none.** The value is your own taste, so others' bids do not change it. In a first-price sale you would still shade.
> - **(b) Yes.** The resale worth is shared and uncertain, and the highest estimate wins.
> - **(c) Yes, mirrored.** The lowest cost estimate wins, so the danger is bidding too **low**.

> [!question] 3. Novel transfer  
> A firm is bidding a fixed fee to run a city's parking lots and keep the takings. Takings are uncertain. Last time there were two bidders; now there are eight. A manager says, "More rivals, so we must raise our bid." Diagnose this, and say what happens if the city publishes detailed past traffic counts.

> [!check]- Answer & Why  
> Two forces pull in opposite directions. More rivals favour a smaller **margin**, but they also call for a larger **winning discount**, because beating seven firms suggests a higher error than beating one. Raising the bid without the second correction risks overpaying. Which force is larger depends on the details.
>
> Traffic counts shrink estimation errors. That shrinks the needed discount and lets careful bidders bid closer to their estimates. A firm that had badly overestimated would also be likely to bid less than before.

> [!question] 4. Spiral link  
> What do the used-motorbike buyer and the auction winner have in common?

> [!check]- Answer & Why  
> Each completes a deal partly **because of what someone else knows or believes**. The buyer gets a "yes" more often when the bike is bad. The bidder gets a win more often when their estimate is too high. In both cases, value the item **assuming the deal goes through**, then decide what to offer.
>
> As in the markets that surprised you in Chapter 1, the obvious reading ("I got it, great") can point the wrong way.

### Retention Anchors

**Primitives**

- **Bid shading:** bidding below what you think the item is worth, to leave a gain if you win.
- **Common value:** one true worth for all bidders, known only through estimates.
- **Winner's curse:** overpaying on average because you did not allow for what winning reveals.

**Causal edges**

- Own bid sets the price → shade.
- More rivals, private values → less shading.
- More rivals, common value → larger winning discount.
- Highest estimate wins → winner's estimate leans high.
- Lowest cost bid wins → winner's cost estimate leans low.

**Refuted**

- "I won, so I was right." Winning is evidence that your estimate may be high.
- "Second-price means I just bid my number." That holds when you know your private value.
- "Right on average is enough." You pay only in the cases where you win.
