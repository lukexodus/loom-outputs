## Chapter 5 Synthesis: Demand-Side Barriers and the First-Mover Myth

**The chapter in one line:** being early gives a firm a lead, and the lead lasts only if something keeps buyers from going to the next seller.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Early entry: a lead in time"] --> B{"Did being early create something<br/>a follower cannot profitably overcome?"}

    B -->|"Switching cost"| C["Current customers find leaving costly"]
    B -->|"Brand trust"| D["Buyers see less risk in this name"]
    B -->|"None"| E["Followers copy and improve"]

    C --> F["Room to charge the installed base more"]
    D --> G["Premium over an otherwise identical offer"]
    F --> H["Lead can last"]
    G --> H

    E --> I["Many look-alikes bid for the same buyers"]
    I --> J["Acquisition cost rises"]
    J --> K["Value per customer thins"]
    L["Rare purchase or high churn"] --> K
    K --> M["Profit erodes"]

    F --> N["Each new customer becomes worth winning"]
    N --> O["Sellers fight harder up front<br/>and give back some profit"]

    P["Rival pays moving costs"] -.->|"weakens"| C
    Q["Easy checking, borrowed trust,<br/>or a broken promise"] -.->|"weakens"| D
    R["Demand growth, new technology,<br/>or expiring rights"] -.->|"can undo"| H
```

### Side-by-Side Discrimination Table

| Confusable pair | Call it the first when… | Call it the second when… | Failure if you mix them up |
| --- | --- | --- | --- |
| **Head start vs. barrier** | The firm simply got there earlier | A named cause stops followers from profitably catching up | You forecast lasting profit that imitation removes |
| **Lock-in vs. satisfaction** | The customer stays but would not pick this seller fresh | The customer would choose it again with free exit | You raise prices on people who leave once exit gets cheap |
| **Switching cost vs. brand premium** | An *existing* customer pays to leave | A buyer, *new or old*, pays more because the name lowers risk | You expect lock-in to win customers who have nothing to leave |
| **Awareness vs. willingness to pay** | People recognize the name | People pay more for it on an identical offer | You buy attention and call it a brand |
| **Subscription vs. switching cost** | Billing repeats, but leaving is easy | Leaving costs money, time, data or retraining | You count on revenue that can cancel next month |
| **Low churn vs. proven loyalty** | Few leave, perhaps because they cannot | Few leave although they are free to and have a real alternative | Contract expiry reveals the problem |
| **Easy launch vs. strong business** | Anyone can rent the factory, storefront and ads | Buyers come cheaply or stay, or costs cannot be matched | Look-alikes bid away your margin |

### Interleaved Practice Set

**Price ceiling reminder:** $P_{max} = r + d + S/n$

- $r$ = rival's price per period
- $d$ = extra value per period of the current product over the rival's (negative if the rival's is better)
- $S$ = one-time cost of switching
- $n$ = number of periods the customer spreads that cost over

> [!question] Problem 1: The clinic scheduler  
> MolarDesk was the first scheduling software sold to dental clinics in its region. It charges ₱3,500 per month. A newer rival charges ₱2,500, and clinics judge the rival's product ₱250 per month *better*. Moving data and retraining staff costs ₱36,000, and clinics plan over 24 months.
>
> 1. Can MolarDesk keep its current clinics at ₱3,500?
> 2. The rival offers free migration and training, cutting the switching cost to ₱6,000. What changes?
> 3. What is the ceiling for a brand-new clinic?

> [!check]- Answer & Why
>
> 1. $2{,}500 - 250 + 36{,}000/24 =$ **₱3,750**. The price of ₱3,500 is below the ceiling, so current clinics have reason to stay, even though they like the rival better.
> 2. $2{,}500 - 250 + 6{,}000/24 =$ **₱2,500**. At ₱3,500, clinics now gain by leaving.
> 3. A new clinic has nothing to switch from: $2{,}500 - 250 =$ **₱2,250**.
>
> **Why:** The head start built an installed base with lock-in. It gave no advantage with new clinics, and the lock-in lasted only while moving stayed expensive.

> [!question] Problem 2: Famous socks, obscure inspector  
> **SnugStep** sells socks online. Surveys show 80% of target buyers know the name, but buyers offer the same price with or without the label. Its ad costs rise as copycats appear.
>
> **TrueCheck** inspects used cars before purchase. Few people have heard of it, but its customers pay 15% more than for other inspectors and most arrive through referrals.
>
> Which is better protected when ten copies appear?

> [!check]- Answer & Why  
> **TrueCheck, on this evidence.**
>
> - SnugStep has awareness without a premium. Socks are cheap to try, so a name removes little risk. Copycats bidding for the same buyers push acquisition cost up.
> - TrueCheck sells something hard to check in advance, where a mistake is costly. Its record supports a premium, and referrals bring buyers without paid bidding.
> - Car inspection is a rare purchase, so cheap acquisition matters a great deal: one sale may have to repay it.
>
> **What would change the verdict:** a trusted public rating of all inspectors, or a highly publicized TrueCheck miss, could shrink its premium.

> [!question] Problem 3: The pet food pitch  
> A founder says: "We were first, we have 400,000 sign-ups, and we're a subscription, so customers are locked in." You learn that 30,000 people currently subscribe, monthly churn is 20%, each subscriber contributes ₱600 per month, and winning one costs ₱3,750. Cancelling takes one click.
>
> Using expected lifetime ≈ 1 ÷ monthly churn (ignore discounting), evaluate the pitch.

> [!check]- Answer & Why
>
> - **Sign-ups:** 400,000 is a cumulative count. The current base is 30,000.
> - **Lock-in:** one-click cancelling suggests little switching cost. A subscription alone creates none.
> - **Unit value:** lifetime ≈ $1/0.20 = 5$ months, so value ≈ $5 × 600 =$ ₱3,000. That is **₱750 less** than the cost of winning the customer.
> - **Head start:** nothing described stops a follower.
>
> **Verdict:** the barrier is "none" on current evidence. Churn of 5% would give a 20-month lifetime and ₱12,000 of value, which would fix the unit economics. It still would not show a barrier unless you knew *why* customers stayed and whether a follower could offer the same.

> [!question] Problem 4: The "loyal" gym  
> The first gym in a new district reports monthly churn of 2.9% and calls its brand unbeatable. It has 900 members on 12-month contracts with 1% churn and 100 pay-as-you-go members with 20% churn. A second gym opens next month. What do you conclude?

> [!check]- Answer & Why  
> The blended rate is $(900 × 1\% + 100 × 20\%) / 1000 = 2.9\%$. It mixes people who are tied in with people who can leave.
>
> The 20% figure is the better warning sign about free choice. It does not prove contract members will leave at the same rate, since the two groups may differ. Check **renewal rates as contracts expire**, especially after the rival opens, and whether members pay more than the rival charges.
>
> **Why:** the contract is a switching cost with an end date. Low churn under contract is not evidence of brand trust.

### Novel Transfer Challenge

> [!question] The water filter pioneer  
> AquaSure was first to lease home water filters in a fast-growing province where new subdivisions will double the number of households. It charges ₱840 per month. A follower charges ₱600. Households currently value AquaSure's service ₱80 per month more because they cannot test water quality themselves. Leaving costs ₱4,800 in removal and installation, and households plan over 24 months.
>
> Then two things happen:
>
> - The follower offers to pay ₱3,600 of the moving cost.
> - An independent lab starts publishing water test results for every provider, and households' extra value for AquaSure falls to zero.
>
> The founder says, "We were first and demand is booming, so we've won." Assess the claim for existing and new households, before and after the changes. What should AquaSure find out next?

> [!check]- Answer & Why
>
| Situation | Existing households | New households |
| --- | --- | --- |
| Before any change | $600 + 80 + 200 =$ **₱880** | **₱680** |
| Follower pays ₱3,600 | $600 + 80 + 50 =$ **₱730** | **₱680** |
| Lab results also published | $600 + 0 + 50 =$ **₱650** | **₱600** |
>
> **Before:** ₱840 holds the installed base but is already too high for new households. Booming demand therefore mostly creates customers the follower can win.
>
> **After the subsidy:** lock-in no longer supports ₱840.
>
> **After the lab results:** easy checking removes the brand premium too. Both demand-side protections have largely gone.
>
> **The tension:** a high price earns more from current households for a while, while a low price competes for the new ones. If AquaSure charges both groups the same, it must trade one against the other.
>
> **Find out next:**
>
> - How many households in each sign-up cohort still pay?
> - Do the lab results show any real quality gap?
> - Can the follower afford its ₱3,600 offer, given how long customers stay and what each one contributes?
> - Does AquaSure have a cost advantage that would let it profit at ₱600?
>
> **What would change the verdict:** a lasting, visible quality gap that households pay for, a follower that cannot sustain the subsidy, or a cost advantage (a supply-side barrier, separate from the two tested here).

**Carry forward:** *What did being early get this firm that the next one cannot also get, and for which customers?*
