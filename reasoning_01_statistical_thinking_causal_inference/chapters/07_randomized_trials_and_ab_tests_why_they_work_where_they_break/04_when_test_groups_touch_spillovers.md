## When Test Groups Touch: Spillovers

### Advance Organizer

An **A/B test** is a randomized trial: a coin decides who gets the new thing (the **treated** group) and who does not (the **control** group). From *Let a Coin Choose* (ch07.it01), the coin cuts every arrow *into* treatment, so hidden traits balance on average.

This unit covers a problem the coin does not solve. **What if what happens to one group changes what happens to the other?**

| Threat to a causal claim | Does a coin flip handle it? | Does more data handle it? |
| --- | --- | --- |
| Confounding | Yes, on average | No |
| Noise | No | Yes, it shrinks |
| **Groups affecting each other** | **No** | **No** |

> [!question] Entry Prediction  
> A ride app flips a coin for each of 1,000 riders in one town. Half get a discount. That evening:
>
> - Discount riders: **14.4** completed trips per 100 riders
> - Full-price riders: **9.6** completed trips per 100 riders
>
> The manager says, "That's 50% more. Give everyone the discount and trips will rise 50%."
>
> One more fact: the number of drivers is fixed, and they can complete only 120 trips that evening.
>
> If **everyone** gets the discount, do total trips rise by about 50%, 25%, or 0%? Write down your answer and one reason.

> [!check]- Answer & Why  
> **0% in this town.** A discount can create more ride *requests*, but it cannot create more *drivers*. Without the discount, the town already fills all 120 trips. The test's 50% gap came largely from how one fixed supply was split between the two groups. The count below shows exactly how.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: one evening, 120 trips to share

The town is made up, and the numbers are exact averages with no luck involved. Its rules:

- Each half of town (500 riders) makes **60 requests** at full price, or **90** with the discount.
- Drivers can complete at most **120 trips**.
- Every request has an equal chance of getting a driver.

**Worked example: the coin-flip test**

| Step | Count | Why this step |
| --- | --- | --- |
| 1. Total requests | $90 + 60 = 150$ | Both groups call on the same drivers, so count them together. |
| 2. Chance a request is filled | $120 / 150 = 4/5$ | 150 requests compete for 120 trips. |
| 3. Discount trips | $90 \times 4/5 = 72$, or 14.4 per 100 riders | More requests win a bigger share. |
| 4. Full-price trips | $60 \times 4/5 = 48$, or 9.6 per 100 riders | Their chance fell because *other people* got a discount. |
| 5. Test gap | $14.4 - 9.6 = 4.8$ points ($72/48$ is 50% more) | This is what the report shows. |

Now compare the test with the two worlds the manager actually cares about.

| World | Total requests | Total trips | Trips per 100 riders |
| --- | --- | --- | --- |
| Nobody gets the discount | 120 | 120 | 12 |
| Everybody gets the discount | 180 | 120 | 12 |
| Coin-flip test | 150 | 120 | 14.4 discount, 9.6 full price |

Launching to everyone changes trips by **zero**. In the test, the discount group gained 12 trips compared with a no-discount evening (72 instead of 60). The full-price group lost exactly 12 (48 instead of 60). The trips moved from one group to the other.

#### Representational: follow one driver

Take two riders. The coin gives rider T a discount and rider C full price.

Nothing points into either coin, so the coin did its job. The trouble is the thick path, which runs from **T's treatment** to **C's outcome**.

This is the time-unrolled drawing from *Stress and Sleep* (ch01.it06). Requests drain free drivers, long waits make some people give up, and giving up changes later requests. Putting times on the boxes turns that loop into a chain of arrows you can follow.

#### Abstract: the rule

Write $R$ for the trip rate. The manager wants the first quantity. The test measures the second.

$$
\text{Launch effect} = R_{\text{everyone treated}} - R_{\text{no one treated}}
$$

$$
\text{Test gap} = R_{\text{treated, in the mix}} - R_{\text{control, in the mix}}
$$

> **Invariant:** You can count on the test gap to estimate the launch effect only if each unit's outcome does not depend on what *other* units were assigned.

Here a "unit" is whatever gets its own coin flip, such as one rider. Three terms name what you just traced:

- **Spillover:** one unit's treatment changes another unit's outcome.
- **Contamination through a shared resource:** a spillover that travels through a common supply (drivers, stock, seats). The control group no longer shows what an untreated world looks like.
- **Randomizing whole clusters:** flipping the coin for whole groups that share a supply, such as entire towns, instead of for individuals inside them.

### First-Principles Mechanism & Misconceptions

#### What the coin promises, and what it doesn't

The coin makes the groups alike **before** treatment, on average. It builds no wall between them **after** treatment. Whether one person's action can reach another depends on how the world is wired: who meets whom, and what they draw from.

The test gap is still a real causal result. It shows the effect of getting the discount *while half the town competes with you without it*. The mistake is reading it as the answer to a different question, "What happens if everyone gets it?"

> [!question] Predict, then check  
> A colleague says: "Assignment was random, so the control group shows what would have happened without the discount." Is this right? Use a number from the town to support your answer.

> [!check]- Answer & Why  
> **Refute:** Without any discount, full-price riders complete 12 trips per 100. During the test they completed 9.6. The control group was pushed down by the treatment it never received.
>
> **Repair:** "Random assignment makes the groups comparable at the start. The control group shows the no-discount world only if treated riders cannot affect it."

#### Why a bigger test does not help

Scale the town up 1,000 times, drivers included. The rough luck margin for each group's percentage is about $1/\sqrt{n}$.

| Riders per group | Rough luck margin | Test gap | True launch effect |
| --- | --- | --- | --- |
| 500 | about 4.5 points | 4.8 points | 0 |
| 500,000 | about 0.14 points | 4.8 points | 0 |

The large test would give a p-value far below 0.05. That says luck alone is a poor explanation for the *gap*. It does not say that the *launch claim* is true. More riders shrink noise, but the bias from the leak stays the same size.

#### Which way does the bias go?

For a treatment that helps the person who gets it:

| How units are connected | What happens to control | Test gap compared with launch effect |
| --- | --- | --- |
| They compete for a shared supply | Ends up worse off | Usually **inflated** |
| The benefit passes along (tips shared, fewer germs) | Gets some of the benefit | Usually **masked** (too small) |
| No contact and nothing scarce shared | Unaffected | No spillover problem |

#### Choosing the unit: where does the sharing stop?

Ask two questions. **What do the units share? Where does that sharing end?** Then flip the coin at that boundary.

In the picture below, compare the single pool of **shared drivers** with the two **separate driver pools** divided by a **town boundary**.

<!-- tapestry-visual:start id=ch07.it04.v1 -->
![Left panel: mixed discount and full-price riders draw from one driver pool. Right panel: two separated towns, each with one rider type and its own drivers.](Attachments/ch07_it04_v1.jpg)
*Flip riders and the groups share cars. Flip whole towns and the leak has far less room to travel.*
<!-- tapestry-visual:end id=ch07.it04.v1 -->

Run the toy model with two identical towns of 1,000 riders, each with its own 120-trip limit. The discount town completes 120 trips and the full-price town completes 120. The gap is **0**, which matches the launch effect.

| Coin flipped for each... | Room to leak | Number of coin flips available |
| --- | --- | --- |
| Rider | Large: same drivers | Very many |
| Neighborhood in one city | Some: drivers cross borders | Dozens |
| Separate city | Small | Few |

Clusters have a price and a limit:

- **More noise.** 500,000 riders in 10 cities means **10 coin flips**, not 500,000. Riders in one city share its weather, traffic and drivers, so their results move together. Compare city-level results. Few clusters can leave the test underpowered.
- **Too few clusters.** With one treated city and one control city, any difference between the two cities is mixed up with the discount.
- **Leaks can remain.** If drivers move into discount cities to find more work, control cities lose drivers. A boundary limits spillover only as well as the shared supply respects it.

> [!question] Your turn: finish the count  
> Same town, but now drivers can complete **135** trips. Full-price halves still make 60 requests and discount halves 90.
>
> Step 1 is done for you: in the coin-flip test there are 150 requests, so each has a $135/150 = 9/10$ chance of being filled.
>
> 2. Find the trips per 100 riders in each group, and the test gap.
> 3. Find the launch effect (everyone versus no one).
> 4. Explain why they differ.

> [!check]- Answer & Why  
> 2. Discount: $90 \times 9/10 = 81$ trips, or 16.2 per 100. Full price: $60 \times 9/10 = 54$ trips, or 10.8 per 100. **Gap: 5.4 points.**  
> 3. No one treated: 120 trips, or 12 per 100. Everyone treated: 180 requests but only 135 trips, or 13.5 per 100. **Launch effect: 1.5 points.**  
> 4. In the test, discount riders compete partly against full-price riders and take drivers from them. After launch, they compete against other discount riders. The discount still helps, because there were spare drivers, but far less than the test suggests.

### Contrasting Cases

| Study | What is shared? | What goes wrong | Better design |
| --- | --- | --- | --- |
| **A.** An online market puts a "Featured" badge on a random half of listings. | The same shoppers and their money | Badged items can take sales from unbadged ones, so the gap is inflated. | Flip whole markets whose shoppers do not overlap. |
| **B.** A random half of the children in each classroom get hand-washing coaching. | Air, desks, germs | Uncoached classmates catch less too, so the gap is masked. | Flip whole classrooms, or whole schools if classes mix. |
| **Non-example 1.** Random users see a redesigned password-reset page. | Nothing scarce, no contact | One user's reset does not plausibly change another's success. | Flipping each user is fine. |
| **Non-example 2.** Riders choose whether to switch a discount on. | Possibly drivers, but the first problem is *who chose* | Frequent riders may be more likely to switch it on: self-selection and a common cause. | Assign by coin first, then check for spillover. |

In non-example 2, "discount users ride more" is an association and does not show that the discount caused the rides. Using whole cities would not help if riders still chose for themselves.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain how a coin-flip test can show a large gap when giving the treatment to everyone would change nothing.

> [!check]- Answer & Why  
> Treated and control units draw from the same limited supply. Treated units take a bigger share, which raises their results and lowers the control group's. The gap reflects that transfer. When everyone is treated, there is no untreated group to take from and the supply has not grown.

> [!question] 2. Discrimination  
> Which study is most at risk from spillover, and why?
>
> - (a) A bank sends random customers one of two wordings of a monthly statement and records who reads it.
> - (b) A delivery app gives free delivery at dinner time to a random half of customers in one city.
> - (c) A quiz site shows random visitors a larger font and times their reading.

> [!check]- Answer & Why  
> **(b).** Both groups share the same couriers during a busy period. Extra orders from the free-delivery group can slow or block orders from the control group. In (a) and (c), one person's treatment uses up nothing that another needs. Customers in (a) could talk to each other, but that is a much weaker route.

> [!question] 3. Novel transfer  
> A headline says: "Coaching raises employment by 10 points." In one town, a random half of job seekers got coaching. After six months, 30 per 100 coached people had jobs, against 20 per 100 uncoached. The town had a limited number of openings.
>
> Judge the claim that coaching *everyone* would raise employment by 10 points. Then say whether testing 10 times as many people in the same way would settle it, and propose a better design.

> [!check]- Answer & Why  
> **The claim is not established.** Coached people may have taken jobs that uncoached people would otherwise have got. Some of the gap could be real new hiring, for example if coaching fills openings that would have stayed empty, but this study cannot separate the two.
>
> **A larger version does not settle it.** It reduces noise and leaves the competition for jobs in place, even with a very small p-value.
>
> **Better:** flip a coin for many separate towns, coach job seekers in the chosen towns, and compare town employment rates. The number of towns, more than the number of people, limits how precise this can be.

> [!question] 4. Spiral link: unroll the loop  
> In study 2(b), free delivery leads to more orders, which ties up couriers. Delays make some customers cancel, which frees couriers again. Write this as a timed chain and mark where the effect crosses from treated to control customers.

> [!check]- Answer & Why  
> Treated customers order (7:00) → fewer free couriers (7:05) → **control customer's delivery is delayed** (7:15) → control customer cancels (7:25) → a courier is free again (7:30).
>
> The crossing is the path from treated orders, through courier supply, to the control customer's delay. Time stamps let a loop be drawn as one-way arrows, with each cause coming before its effect.

### Retention Anchors

**Primitives**

- **Spillover:** my treatment changes your outcome.
- **Shared-resource contamination:** the change travels through a common supply.
- **Cluster randomization:** flip whole groups, at the boundary where sharing mostly stops.

**Causal edges**

- Coin → treatment (no other arrows in)
- Treated unit's demand → shared supply → control unit's outcome (the leak)
- Fewer clusters → more noise

**Refuted**

- ✗ "Randomized, so the groups cannot affect each other." The coin balances groups before treatment and does not separate them afterward.
- ✗ "Huge sample and p < 0.05, so the launch claim is true." Spillover bias does not shrink with more units.

**Audit question:** *If everyone got this, would each person still get what the treated group got in the test?*
