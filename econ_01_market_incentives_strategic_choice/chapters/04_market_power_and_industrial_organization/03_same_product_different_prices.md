## Same Product, Different Prices

### Advance Organizer

In the last unit, a monopoly (a seller with no close rival) picked **one price**. It chose output where marginal revenue equals marginal cost, then charged above marginal cost. That single price leaves two things on the table:

- Some buyers would have paid **more** than they were charged.
- Some would have paid more than the cost of serving them, but **less than the price**, so they got nothing.

A seller who can charge different prices can go after both. This unit shows how to predict **who pays more, who pays less, whether more gets sold, and whether total value rises**.

You also need **elasticity**: how strongly quantity responds to price, measured as percent change in quantity divided by percent change in price.

> [!question] Entry Prediction  
> A cinema with many empty seats charges everyone $7, and students rarely come. It starts selling $4 tickets to anyone with a student ID and keeps $7 for adults.
>
> Commit to three answers:
>
> 1. Do adults now pay more to fund the discount?
> 2. Does the number of seats sold rise, fall, or stay the same?
> 3. Does total value (buyers' gain plus seller's gain) rise, fall, or stay the same?

> [!check]- Answer & Why  
> In the cinema modeled below: **adults pay the same, seats sold rise, and total value rises.**
>
> Each extra student seat brings in more than it costs to provide, so the cinema has no need to raise the adult price. The student gains too. This result depends on students buying nothing at the single price. A later case changes that and flips the verdict.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: the cinema

Serving one more viewer costs $2 (cleaning, ticketing). This is the marginal cost, and we assume it stays at $2. Seats are plentiful.

Demand follows two rules, with $P$ as the price and $Q$ as seats wanted (never below zero):

- Adults: $Q = 120 - 10P$
- Students: $Q = 60 - 10P$

**Producer surplus** here is $(P - 2) \times Q$: the gain on each seat times the seats sold.

#### Worked Example 1: one price, then two

**Step 1. Find the best single price.** We test prices, because one price must serve both groups at once.

| Price | Adult seats | Student seats | Adult surplus to cinema | Student surplus to cinema | One-price total |
| --- | --- | --- | --- | --- | --- |
| $4 | 80 | 20 | $160 | **$40** | $200 |
| $5 | 70 | 10 | $210 | $30 | $240 |
| $5.50 | 65 | 5 | $227.50 | $17.50 | $245 |
| $6 | 60 | 0 | $240 | $0 | $240 |
| $7 | 50 | 0 | **$250** | $0 | **$250** |
| $8 | 40 | 0 | $240 | $0 | $240 |

The best single price is **$7**. Cutting it enough to attract students would give up too much money on adults who were going to buy anyway.

**Step 2. Price each group separately.** Now read each group's column on its own. Adults are best at **$7**. Students are best at **$4**. Each group gets its own "marginal revenue equals marginal cost" decision, because a student discount no longer lowers what adults pay.

**Step 3. Count the gains.** A buyers' surplus is the triangle between willingness to pay and price. Adult willingness to pay tops out at $12 and student willingness to pay at $6.

|  | One price ($7) | Two prices ($7 adult, $4 student) |
| --- | --- | --- |
| Seats sold | 50 | **70** |
| Adult buyers' surplus | $\tfrac12 (12-7)(50) = 125$ | 125 |
| Student buyers' surplus | 0 | $\tfrac12 (6-4)(20) = 20$ |
| Producer surplus | 250 | $250 + 40 = 290$ |
| **Total value** | **375** | **435** |

Nobody lost. Twenty trades that did not happen before now happen.

This is **price discrimination**: charging different prices for the same product when the gap is not explained by a difference in cost.

#### Why students get the lower price

Compare the two groups **at the same prices**, using a move from $4 to $5 and midpoint percent changes.

| Group | Seats at $4 → $5 | Quantity change | Price change | Elasticity (size) |
| --- | --- | --- | --- | --- |
| Adults | 80 → 70 | 13.3% | 22.2% | **0.6** (inelastic) |
| Students | 20 → 10 | 66.7% | 22.2% | **3.0** (elastic) |

Students drop out quickly when the price rises, so a high price on them loses many sales. Adults mostly stay.

**Segmenting by elasticity** means splitting buyers into groups that respond differently to price, then pricing each group separately. The less elastic group pays more. The more elastic group pays less.

#### When the seller cannot tell who is who

A software firm cannot check whether you are a business or a home user. So it offers versions and watches which one you pick. A copy costs about $0 to supply.

| Buyer (one of each) | Value of Basic | Value of Pro |
| --- | --- | --- |
| Business | $40 | $100 |
| Home user | $30 | $45 |

**Worked Example 2**

1. **Benchmark: sell only Pro at one price.** At $100, only the business buys, earning $100. At $45, both buy, earning $90. The firm picks $100.
2. **Add Basic, priced for the home user:** $30.
3. **Check the business's temptation.** Buying Basic would leave it $40 - 30 = 10$ of surplus. Pro must leave it at least that much, so Pro can cost at most $100 - 10 = 90$.
4. **Check the home user.** Pro at $90 is worth only $45 to them, so they take Basic.
5. **Result.** Revenue rises from $100 to $120. Copies sold rise from 1 to 2. Total value rises from 100 to 130.

The business now pays **less** ($90 instead of $100). It has to be paid, through a lower price, not to switch to the cheap version.

A **self-selection menu** is a set of versions priced so each kind of buyer chooses the one intended for them. (Assume a buyer who is exactly indifferent takes the intended version.)

#### Faded Example: airline tickets

Flying one more passenger costs $40 with either ticket.

| Traveler (one of each) | Restricted ticket value | Flexible ticket value |
| --- | --- | --- |
| Business | $250 | $500 |
| Tourist | $200 | $220 |

The best single-product choice is a flexible ticket at $500, sold only to the business traveler, for a producer surplus of $460.

> [!question] Complete the menu  
> The restricted ticket is priced at $200.
>
> 1. What surplus would the business traveler get from buying restricted?
> 2. What is the most the airline can charge for flexible?
> 3. What is the menu's producer surplus, and what happens to the number of passengers?

> [!check]- Answer & Why
>
> 1. $250 - 200 = 50$.
> 2. $500 - 50 = 450$. Any higher and the business traveler switches to restricted.
> 3. $(450 - 40) + (200 - 40) = 570$, which beats $460. Passengers rise from 1 to 2.
>
> The restriction works because it removes $250 of value from the business traveler but only $20 from the tourist. A good restriction **hurts the high-value buyer much more than the low-value buyer**.

#### Abstract: the invariant rules

**Observable groups.** Set each group's price where that group's marginal revenue $MR$ equals marginal cost $MC$:

$$
MR_{\text{group 1}} = MR_{\text{group 2}} = MC
$$

**Hidden types.** The high-value buyer must do at least as well with the premium version as with the basic one. With $V$ for that buyer's value and $P$ for price:

$$
V_{\text{premium}} - P_{\text{premium}} \ge V_{\text{basic}} - P_{\text{basic}}
$$

---

### First-Principles Mechanism & Misconceptions

#### Three conditions for a price gap to survive

1. **Market power.** Without it, a rival offers the high-paying group a lower price and takes them.
2. **A way to sort buyers.** Either observe a trait (ID, location, purchase history) or offer a menu.
3. **Resale prevention.** Something must stop low-price buyers from passing the product to high-price buyers.

If students can buy at $4 and resell at $5.50, adults stop buying at the $7 window. Resellers capture the gap, and the cinema has reason to shrink or drop the discount.

<!-- tapestry-visual:start id=ch04.it03.v1 -->
![Two cinema ticket windows. A student passes a cheap ticket to an adult, and an ID check at the entrance stops the adult from using it.](Attachments/ch04_it03_v1.jpg)
*A two-price system holds only if the cheap ticket cannot travel to the expensive buyer.*
<!-- tapestry-visual:end id=ch04.it03.v1 -->

The **resale leak** is the path around the high-price window. The **ID check** closes it. Some products need no checker: a haircut cannot be handed to someone else after you receive it.

#### The limit case: a personal price for everyone

Five buyers each want one unit. Their willingness to pay is $10, $8, $6, $4 and $2. Each unit costs $3.

|  | Best single price ($8) | Perfect personal prices |
| --- | --- | --- |
| Units sold | 2 | 4 |
| Prices paid | 8, 8 | 10, 8, 6, 4 |
| Buyers' surplus | 2 | 0 |
| Producer surplus | 10 | 16 |
| Total value | 12 | **16** |

Output rises to every trade worth more than it costs. Total value is as large as it can be, yet buyers keep **none** of it. "Is the pie bigger?" and "Who gets the slices?" are separate questions.

Real sellers only estimate willingness to pay. A guess that is too high loses the sale.

**Follow the second-order effects.** The seller first quotes more to buyers who look eager. Buyers then try to look less eager: they compare devices, delay, or ask someone in a cheaper group to buy for them. The seller responds by spending on tracking and verification.

#### Misconception: "Price discrimination always destroys total value"

> [!question] Predict  
> In the cinema, suppose student demand is stronger: $Q = 100 - 10P$. Students **already buy** at the best single price of $6.50. With two prices, adults pay $7 and students pay $6. Does total value rise, fall, or stay the same?

> [!check]- Answer & Why  
> It **falls slightly**. Total seats stay at 90. Adult seats drop from 55 to 50, and student seats rise from 35 to 40.

**Refute.** "Always destroys" fails in Worked Example 1, where value rose by 60. The opposite slogan, "always helps", fails here.

|  | Students shut out at first | Students already buying |
| --- | --- | --- |
| Single price → two prices | $7 → $7 and $4 | $6.50 → $7 and $6 |
| Seats | 50 → 70 | 90 → 90 |
| Buyers' surplus | 125 → 145 | 212.50 → 205 |
| Producer surplus | 250 → 290 | 405 → 410 |
| Total value | **375 → 435** | **617.50 → 615** |

In the second case, five seats move from adults who valued them at $6.50 to $7 to students who value them at $6 to $6.50. The average loss is $0.50 per seat, or $2.50 in total.

**Repair.** Judge the policy with a ledger:

$$
\text{Change in value} = \text{gains from new trades} - \text{loss from worse allocation} - \text{sorting costs}
$$

- **Worse allocation** includes units going to people who value them less, and features removed from a basic version that its buyer would have valued.
- **Sorting costs** include time spent clipping coupons or waiting for a sale.
- With constant marginal cost, **total value cannot rise unless output rises**. Higher output is necessary but not enough on its own.

#### Diagnosis map

```mermaid
flowchart TD
    A["Buyers pay different prices"] --> B{"Is the gap fully explained by cost?"}
    B -- Yes --> N["Not price discrimination"]
    B -- No --> C{"Does the seller have market power?"}
    C -- No --> R["Rivals undercut the high price"]
    C -- Yes --> D{"Can the seller observe a useful trait?"}
    D -- Yes --> E["Group or personal prices"]
    D -- No --> F["Offer a menu of versions"]
    E --> G{"Is resale blocked?"}
    G -- No --> H["Price gap leaks away"]
    G -- Yes --> I["Price gap holds"]
    F --> J{"Do high-value buyers still choose premium?"}
    J -- No --> H
    J -- Yes --> I
    I --> K{"Does output rise?"}
    K -- No --> L["Total value does not rise"]
    K -- Yes --> M["Weigh new gains against losses and sorting costs"]
```

---

### Contrasting Cases

| Case | How buyers are sorted | What protects the gap | Verdict |
| --- | --- | --- | --- |
| Senior discount at a barber | Age is observed | A haircut cannot be resold | Price discrimination by group |
| Grocery coupon | Buyers willing to spend time use it | Purchase limits make large-scale resale harder | Self-selection: price-sensitive shoppers tend to pay less |
| Basic and Pro software | Buyers pick a version | Licenses and locked features | Self-selection menu |
| **Non-example:** higher delivery charge to a remote island | By address | Not needed to explain the gap | If the gap equals the extra shipping cost, it is not price discrimination |
| **Non-example:** one of thousands of wheat farmers asks city buyers for more | By location | Nothing stops buyers going elsewhere | No market power, so the higher price does not stick |

A shared surface feature, two different prices, does not settle the diagnosis. Check cost first. Note that if the island surcharge is **larger** than the extra cost, the excess can be price discrimination.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Why can one resale channel undo a student discount? And why can a menu force the seller to **lower** the premium price?

> [!check]- Answer & Why  
> Resale lets high-price buyers obtain the product through low-price buyers, so they no longer have to pay the high price. The gap moves to resellers or disappears.
>
> A menu cannot stop a high-value buyer from choosing the basic version. The premium version must give that buyer at least as much surplus as the basic one, which caps the premium price.

> [!question] 2. Discrimination  
> Which are price discrimination?
>
> - (a) A courier charges more for a 40 km delivery than for a 4 km delivery, in line with fuel and driver time.
> - (b) A museum charges local residents less than tourists for the same entry.
> - (c) A streaming service sells a cheap plan with lower picture quality and a costlier high-quality plan. The cost difference is tiny compared with the price gap.

> [!check]- Answer & Why
>
> - (a) **No.** The price gap follows a cost gap.
> - (b) **Yes.** The visit costs the same to provide, and residency sorts the groups. This is likely to work if locals are more price-sensitive and ID is checked.
> - (c) **Yes.** It is a self-selection menu. Quality, not an ID check, does the sorting.

> [!question] 3. Novel transfer: a one-price law  
> A patented medicine costs $2 per dose to make. A rich country has 1,000 patients willing to pay $50 each. A poor country has 3,000 patients willing to pay $8 each. Each wants one dose.
>
> The firm currently charges $50 and $8. A new law requires one price in both places. Predict the price, who gains, who loses, and the change in total value. What would have threatened the two prices even without the law?

> [!check]- Answer & Why
>
> - At $50, producer surplus is $1{,}000 \times 48 = 48{,}000$.
> - At $8, it is $4{,}000 \times 6 = 24{,}000$.
>
> The firm chooses **$50**. Poor-country patients lose access. Rich-country patients pay the same as before, so they gain nothing. Total value falls by $3{,}000 \times (8 - 2) = 18{,}000$. A rule meant to make pricing fairer can hurt the group it appears to protect.
>
> The verdict depends on the numbers. With enough poor-country patients, or a smaller gap in willingness to pay, the single price could be the low one, and rich-country patients would gain.
>
> The other threat is **resale** from the poor country to the rich one.

> [!question] 4. Spiral link: elasticity and gains from trade  
> A gym is considering a price rise from $30 to $40. Group X would fall from 200 members to 180. Group Y would fall from 100 to 50.
>
> 1. Which group should get the lower price?
> 2. If a discount brings in a new member who values membership above the price, and the price exceeds the cost of serving them, is the gym's gain the member's loss?

> [!check]- Answer & Why
>
> 1. The midpoint price change is $10/35 = 28.6\%$. Group X's quantity change is $20/190 = 10.5\%$, giving elasticity of about 0.37. Group Y's is $50/75 = 66.7\%$, giving about 2.33. **Group Y** is more elastic and should get the lower price, if the gym can sort members and stop passes being shared.
> 2. **No.** The member values the pass above what they pay, and the gym receives more than its cost. Both gain, so trade is not zero-sum. Price discrimination can still shift gains between buyers and seller in other trades.

---

### Retention Anchors

**Primitives**

- **Price discrimination:** price gaps that cost differences do not explain.
- **Segmenting by elasticity:** less elastic groups pay more.
- **Resale prevention:** keeps cheap units away from high-price buyers.
- **Self-selection menu:** buyers reveal their type through the version they choose.

**Causal edges**

- Market power + sorting + blocked resale → a price gap can last.
- Previously excluded buyers get served → output and total value can rise.
- Same output, shifted toward lower-value buyers → total value falls.
- Basic version becomes more attractive to high-value buyers → premium price must fall.
- More precise personal prices → the seller can capture more of the buyers' surplus.

**Refuted**

- "Price discrimination always destroys total value." It can raise or lower it.
- "It always raises value if it raises profit." Profit can rise while total value falls.
- "A one-price rule helps every buyer." It can push some buyers out of the market.
