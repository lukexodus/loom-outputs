## Bidding in a Second-Price Auction

### Advance Organizer

**Where you are:** Chapter 7 of 9 (Strategic Choice: Games and Auctions), Unit 50 of 57.

**What you bring:**

- **Gains from trade** (ch01.it04): a voluntary sale can leave both buyer and seller better off.
- **Dominance and Nash equilibrium** (ch07.it02): a dominant choice serves you best whatever others do, and a Nash equilibrium is a set of choices where nobody gains by changing alone.

**The problem:** You want something, you must write down one bid, and you cannot see anyone else's. What number should you write? Usually that depends on guessing what others will do. Under one particular pricing rule, it does not.

**Three terms first:**

| Term | Plain meaning |
| --- | --- |
| **Private value** | The most the item is worth to *you*, in money. You know it, and hearing what others think would not change it. It is your willingness to pay. |
| **Second-price sealed bid** | Everyone submits one secret bid. The highest bid wins, but the winner pays the **second-highest** bid. |
| **Truthful bidding dominance** | Bidding exactly your private value is never worse than any other bid, and is sometimes better. |

If you win, your **gain** is your value minus the price. If you lose, you pay nothing and your gain is zero.

> [!question] Entry Prediction  
> Maya, a delivery rider, is bidding on a used scooter. It is worth $500 to her. A friend says: "Bid $700. You'll win more often, and you only pay the second price anyway."
>
> Compared with bidding $500, can bidding $700 make her better off? Can it make her worse off? Commit to an answer, and name one rival bid that supports it.

> [!check]- Answer & Why  
> It can never make her better off, and it can make her worse off.
>
> Suppose the best rival bid is $650. With $700 she wins and pays $650 for something worth $500, so she loses $150. With $500 she would have lost the auction and lost no money.
>
> The friend is right that she wins more often. The mistake is assuming that every extra win is a good one.

### Concrete-to-Abstract Model

#### One auction, several bids

The rivals bid $420 (Theo) and $350 (Lin). Hold those fixed and change only Maya's bid.

| Maya's bid | Does she win? | Price she pays | Her gain |
| --- | --- | --- | --- |
| $900 | Yes | $420 | $80 |
| $500 | Yes | $420 | $80 |
| $430 | Yes | $420 | $80 |
| $400 | No | nothing | $0 |

Three very different winning bids give the same price and the same gain. **Her bid decided whether she won. It did not decide what she paid.**

This also connects to gains from trade. Suppose the seller would have accepted as little as $200 and Maya bids $500. The seller gains $420 − $200 = $220, Maya gains $80, and total surplus is $300.

If Maya bids $400 instead, the scooter goes to Theo. If $420 is Theo's true value, total surplus falls to $220. The scooter has gone to someone who values it less, and $80 of possible gain is lost.

#### The structure

Only one rival number matters to you: the **highest rival bid**, called $R$. Your value is $V$ and your bid is $b$.

```mermaid
flowchart LR
    B["Your bid b"] --> C{"Is b above R?"}
    R["Highest rival bid R"] --> C
    C -- "No" --> L["Your gain is 0"]
    C -- "Yes" --> W["Your gain is V minus R"]
    R -- "sets your price" --> W
    V["Your private value V"] -- "sets the item's worth" --> W
```

Notice the missing arrow: nothing runs from your bid to your price.

#### The invariant

You would *like* to win whenever $R$ is below $V$, because $V - R$ is positive. You would like to lose whenever $R$ is above $V$, because winning would cost more than the item is worth.

Your bid is simply the **cutoff**: you win if $R$ falls below it. So put the cutoff where you want it, at $b = V$. You do not need to know $R$ to do this.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: is bidding high ever better?

Maya's value is $500. Compare a $600 bid with a truthful $500 bid.

**Step 1: Reduce all rivals to one number, $R$.** You win or lose only by comparison with the best of them, and that same bid sets your price.

**Step 2: Cut the possible values of $R$ at the two bids.** The two bids can produce different winners only when $R$ lies between them.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 170" width="100%" role="img" aria-label="Number line of the highest rival bid comparing a bid of 600 with a truthful bid of 500 (svg_diagram)">  
<title>Bidding 600 when your value is 500 (svg_diagram)</title>  
<text x="360" y="22" text-anchor="middle" font-size="15" font-weight="bold" fill="currentColor">Value 500: bid 600 versus bid 500 (svg_diagram)</text>  
<rect x="40" y="42" width="320" height="54" fill="`#888888`" fill-opacity="0.18" />  
<rect x="360" y="42" width="160" height="54" fill="`#e8590c`" fill-opacity="0.35" />  
<rect x="520" y="42" width="160" height="54" fill="`#888888`" fill-opacity="0.18" />  
<g font-size="13" text-anchor="middle" fill="currentColor">  
<text x="200" y="65">Same result</text>  
<text x="200" y="83">both bids win and pay R</text>  
<text x="440" y="65" font-weight="bold">600 is WORSE</text>  
<text x="440" y="83">wins at a loss</text>  
<text x="600" y="65">Same result</text>  
<text x="600" y="83">both bids lose</text>  
<text x="360" y="134">Value: 500</text>  
<text x="520" y="134">High bid: 600</text>  
<text x="360" y="161">Highest rival bid R rises to the right →</text>  
</g>  
<line x1="40" y1="108" x2="680" y2="108" stroke="currentColor" stroke-width="2" />  
<line x1="360" y1="42" x2="360" y2="118" stroke="currentColor" stroke-width="2" />  
<line x1="520" y1="42" x2="520" y2="118" stroke="currentColor" stroke-width="2" />  
</svg>

**Step 3: Test one value of $R$ in each region.**

| Rival's best $R$ | Gain from bidding $500 | Gain from bidding $600 | Why |
| --- | --- | --- | --- |
| $450 (below both) | $50 | $50 | Both win and pay $450 |
| $550 (between) | $0 | −$50 | Only the high bid wins, and it overpays |
| $650 (above both) | $0 | $0 | Both lose |

**Step 4: Conclude.** The high bid ties in two regions and is worse in the third. It is better in none.

**Step 5: Generalize.** For any $b > V$, the only new wins occur when $R$ is between $V$ and $b$. There the gain $V - R$ is negative.

*Ties:* if two top bids are equal, assume a coin flip picks the winner. This does not change the conclusion. A tie at your true value gives zero gain whether you win or lose.

> [!question] Faded step: now test bidding low  
> An item is worth $800 to you. Compare a $650 bid with a truthful $800 bid.
>
> 1. Where do you cut the range of $R$?
> 2. Find both gains when $R$ is $600, $720 and $900.
> 3. State the conclusion and its cause.

> [!check]- Answer & Why
>
> 1. Cut at $650 and $800, the only places where the outcome can change.
> 2. The gains are:
>
| $R$ | Bid $800 | Bid $650 |
| --- | --- | --- |
| $600 | $200 | $200 |
| $720 | $80 | $0 |
| $900 | $0 | $0 |
>
> 3. Bidding low is never better and is sometimes worse. It does not reduce your price when you win, because $R$ sets the price. Its only new effect is to give up wins where $R$ is between your low bid and your value, and each of those wins was profitable.

#### Misconception repair

**Claim:** "Bidding above my value can only help, because the winner pays the second price."

**What is right:** you never pay your own bid, and a higher bid does win more often.

**What is wrong:** the second price can itself be higher than your value. Raising your bid from $V$ to $b$ adds wins only where $R$ lies between them, so **every added win is a losing one**.

Chances make the cost visible. Take Maya's $500 value, and suppose $R$ is $450 half the time, $550 with chance 0.3, and $650 with chance 0.2.

| Her bid | Chance-weighted average gain |
| --- | --- |
| $500 | 0.5(50) = **$25** |
| $600 | 0.5(50) + 0.3(−50) = **$10** |
| $700 | 0.5(50) + 0.3(−50) + 0.2(−150) = **−$20** |

Different chances would change these averages, but not the ranking rule: the truthful bid is never behind.

#### Put both directions into one payoff table

Value is $500. Rows are your bid, columns are the best rival bid, and each cell is your gain in dollars.

| Your bid | $R$ = 350 | $R$ = 450 | $R$ = 550 | $R$ = 650 |
| --- | --- | --- | --- | --- |
| 400 | 150 | 0 | 0 | 0 |
| **500** | **150** | **50** | **0** | **0** |
| 600 | 150 | 50 | −50 | 0 |

Read down each column: the $500 row is always at least as high as the others. Game theorists call such a choice **weakly dominant**, meaning never worse and sometimes better.

If everyone bids their own value, no one can gain by changing alone, so this is a Nash equilibrium. It need not be the only one. But it is the one that does not require you to guess correctly what others will do.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> In two or three sentences, explain why truthful bidding is safe here. Use the words **cutoff** and **price**.

> [!check]- Answer & Why  
> A sound answer: "My bid is only the cutoff that decides whether I win. The highest rival bid sets the price. Setting the cutoff at my value wins every profitable case and avoids every loss-making one."
>
> The key causal link is that changing your bid cannot change your price for a given win.

> [!question] 2. Transfer: a platform labor auction  
> A delivery platform offers one evening shift. Riders submit secret asking prices. The **lowest** ask gets the shift and is paid the **second-lowest** ask. The least you would accept for the shift is $60.
>
> Should you ask $75, $60 or $45? Argue both directions.

> [!check]- Answer & Why  
> Ask $60. Let $R$ be the lowest rival ask. If you win, you are paid $R$ and your gain is $R - 60$.
>
> - **Asking $75:** if $R$ = $70, a $60 ask wins and gains $10, but $75 loses the shift. Asking more does not raise your pay when you win.
> - **Asking $45:** if $R$ = $50, you win and are paid $50 for work you value at $60, a loss of $10.
>
> Outside the range between your alternative ask and $60, the result is the same as asking truthfully. The auction is reversed, but the logic holds: your number decides whether you win, and someone else's sets your pay.

> [!question] 3. Diagnose a changed pricing rule  
> A seller announces: "The highest bid wins and pays the **average of the top two bids**." Your value is $500. Is truthful bidding still dominant? Give one case that proves your answer.

> [!check]- Answer & Why  
> No. Suppose $R$ = $300.
>
> - Bid $500: you pay (500 + 300) / 2 = $400 and gain $100.
> - Bid $350: you pay (350 + 300) / 2 = $325 and gain $175.
>
> Your bid now affects your price, so the missing arrow in the diagram has appeared. A lower bid saves money when it still wins, but risks losing when rivals bid more. The best number now depends on what you expect others to do.

### Retention Anchors

**Core primitives**

- **Private value $V$:** what the item is worth to you.
- **Second-price sealed bid:** secret bids, highest wins, pays the second-highest.
- **Truthful bidding dominance:** $b = V$ is never worse than any other bid.

**Causal edges**

- Your bid → whether you win.
- Highest rival bid → what you pay.
- Bid above $V$ → extra wins, all at a loss.
- Bid below $V$ → missed wins, all of them profitable.
- Everyone truthful → the item goes to the person who values it most.

**Boundary conditions**

- "Never worse" does not mean you will win or gain.
- The argument needs a private value. If learning others' bids would change what the item is worth to you, it does not cover your case.
- It needs a price your bid cannot influence. A seller who peeks at your bid and slips in a fake bid just below it breaks this protection.
- It does not carry over automatically to other pricing rules. Always ask: **can my own bid change what I pay?**
