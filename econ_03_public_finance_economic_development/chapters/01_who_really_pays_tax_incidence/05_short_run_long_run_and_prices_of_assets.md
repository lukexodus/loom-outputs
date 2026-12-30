## Short Run, Long Run, and Prices of Assets

### Advance Organizer

You can already split a tax between buyers and sellers by asking who can more easily walk away. That answer describes one moment in time. This unit adds two ideas:

1. **Time.** People and money find ways to leave, so the burden can move.
2. **Asset prices.** An **asset** is something you own that keeps paying you, such as land or a building. A tax on future payments can hit today's owner all at once, through a lower sale price.

**Two refreshers:**

- **Burden split (ch01.it04):** buyers bear $\frac{E_S}{E_S+E_D}$ of a tax and sellers bear $\frac{E_D}{E_S+E_D}$, where $E_S$ and $E_D$ are the supply and demand elasticities written as positive numbers.
- **Present value (ch00.it03):** at interest rate $r$, an amount $X$ received one year from now is worth $\frac{X}{1+r}$ today.

---

### Entry Prediction

> [!question] Commit before reading on  
> **A.** A town puts a new tax of $100 per month on every rental apartment. Landlords must send in the money. Who bears more of it in the first month? Who bears more ten years later?
>
> **B.** A town puts a permanent yearly tax on land. Five years later, the owner sells a plot. Does the new owner bear the tax?

> [!check]- Answer & Why  
> **A.** In the usual case, landlords bear most of it at first, because their buildings are already standing and cannot leave. Over the years, fewer new apartments get built, so more of the burden moves to renters.
>
> **B.** If buyers fully account for the tax, **no**. The new owner sends in the money but paid a lower price for the plot. The loss fell on whoever owned it when the news of the tax arrived.

---

### Intuition to Formalism (Concreteness Fading)

#### Case 1: The apartment tax (worked example)

A town has 10,000 apartments renting at $1,000 a month. The new tax is $100 a month, paid by landlords. These numbers are made up to show the mechanism. Demand elasticity stays at 0.9 throughout, so that only supply changes.

**Step 1: The first month.** The buildings already exist. A landlord earning a bit less still rents them out, because an empty apartment earns nothing. Supply barely responds: $E_S = 0.1$.

$$
\text{Renter share} = \frac{0.1}{0.1+0.9} = 10\%
$$

**Step 2: Ten years later.** Old buildings have worn out, and builders have chosen where to put new money. Some chose other towns or other projects. Supply now responds strongly: $E_S = 2.7$.

$$
\text{Renter share} = \frac{2.7}{2.7+0.9} = 75\%
$$

**Step 3: Turn shares into prices.**

|  | Before tax | Short run | Long run |
| --- | --- | --- | --- |
| Renter pays | $1,000 | $1,010 | $1,075 |
| Landlord keeps | $1,000 | $910 | $975 |
| Tax wedge | $0 | $100 | $100 |
| Apartments | 10,000 | 9,910 | 9,325 |

**Step 4: Check it.** In the long run, rent is up 7.5%, so renters want $0.9 \times 7.5 = 6.75\%$ fewer apartments. Landlords keep 2.5% less, so they supply $2.7 \times 2.5 = 6.75\%$ fewer. The two sides match.

The law never changed. The tax is still $100 and the landlord still sends it in. Only the time allowed for adjustment changed.

The long-run change is hard to see, because it consists largely of buildings that never appear.

<!-- tapestry-visual:start id=ch01.it05.v1 -->
![Two views of one street. Over ten years the existing buildings remain, a planned building is never built, and more people queue to rent.](Attachments/ch01_it05_v1.jpg)
*Existing buildings cannot leave; money not yet spent on new ones can.*
<!-- tapestry-visual:end id=ch01.it05.v1 -->

#### Naming what you just saw

- **Short-run incidence** is who bears a tax before quantities have had time to adjust much. **Long-run incidence** is who bears it after they have.
- A **factor** is an input used to produce something. **Factor mobility** is how easily that input can leave for another use or place.

| Factor in rental housing | Can it leave within months? | Within many years? |
| --- | --- | --- |
| Money not yet spent on building | Yes | Yes |
| Existing building | Hardly | Partly (wears out, gets converted) |
| Land under the building | No, it cannot be moved | No, though it can get a new use |

As mobile factors leave, the burden settles on whoever is left with weaker options: renters who need to live there, and owners of things that cannot move.

#### Case 2: A tax on land (worked example)

Ana owns a plot. A farmer or shopkeeper pays her $5,000 a year to use it. The interest rate is 5%. Assume the payments and the rate stay the same forever, with the first payment one year from now.

**Step 1: Price the stream.** What bank deposit would pay you $5,000 every year forever? One of $100,000, because 5% of $100,000 is $5,000. You withdraw the interest and the deposit stays whole. So the present value of a yearly payment $R$ that never ends is:

$$
PV = \frac{R}{r} = \frac{5{,}000}{0.05} = 100{,}000
$$

**Step 2: Add the tax.** A permanent tax of $1,000 a year is announced. Land cannot be moved or manufactured, so supply does not shrink and the user's payment stays at $5,000. Ana now keeps $4,000.

**Step 3: Reprice.**

$$
P = \frac{5{,}000 - 1{,}000}{0.05} = 80{,}000
$$

**Step 4: Read the loss.** The price falls by $20,000. That equals the present value of all the future tax bills: $\frac{1{,}000}{0.05} = 20{,}000$.

**Step 5: Sell to Ben.** Ben pays $80,000 and keeps $4,000 a year. His return is $\frac{4{,}000}{80{,}000} = 5\%$, the same as the bank. Ben sends in the tax but is no worse off than if he had put his money elsewhere.

This is **capitalisation**: expected future taxes get built into an asset's price today.

#### The abstract rule

$$
\text{Fall in asset price} = \text{present value of the expected extra burden on its owner}
$$

For a permanent yearly burden $B$ starting next year, that is $\frac{B}{r}$. The burden $B$ is what the owner actually loses after any shifting, which may be less than the tax bill.

#### Your turn (faded examples)

> [!question] Faded 1: Land  
> A plot earns $9,000 a year, $r = 6\%$, and a permanent tax of $1,800 a year is announced. Find the price before, the price after, and the loss. Then check the return for a buyer at the new price.

> [!check]- Answer & Why  
> Before: $\frac{9{,}000}{0.06} = 150{,}000$. After: $\frac{7{,}200}{0.06} = 120{,}000$. Loss: $30,000, which matches $\frac{1{,}800}{0.06}$.
>
> Buyer's return: $\frac{7{,}200}{120{,}000} = 6\%$. The buyer earns the normal return, so the whole loss stayed with the earlier owner.

> [!question] Faded 2: Apartments  
> A tax of $80 a month has $E_D = 0.6$. Supply elasticity is 0.2 in the short run and 1.8 in the long run. How many dollars do renters bear in each?

> [!check]- Answer & Why  
> Short run: $\frac{0.2}{0.8} = 25\%$, or $20. Long run: $\frac{1.8}{2.4} = 75\%$, or $60. Supply became easier to withdraw while demand stayed the same, so more of the burden moved to renters.

---

### First-Principles Mechanism & Misconceptions

#### Why time moves the burden

A tax lowers what the seller keeps. Sellers respond only as fast as they can redirect their resources. A finished building is stuck; a builder's unspent money is not. Elasticity therefore depends on the time allowed, and incidence follows elasticity.

Time does not always push burden toward buyers. Renters also gain options over time, such as moving to another town, which raises $E_D$. The long-run split depends on how much **each** side's elasticity grows.

#### Misconception 1: "Incidence is fixed the day a tax starts"

- **Predict:** If renters bear $10 of the $100 in month one, this belief says they bear $10 in year ten.
- **Refute:** In the worked example they bear $75 in year ten, with no change in the law.
- **Repair:** Always attach a time horizon to an incidence claim. Also keep the legal payer separate from the bearer: the landlord sends in all $100 in both periods.

#### Misconception 2: "Each later buyer of taxed land bears the old tax afresh"

- **Predict:** Ben pays the $1,000 bill, so this belief says Ben is $1,000 a year worse off than a normal investor.
- **Refute:** Ben paid $80,000 and keeps $4,000, a normal 5% return. His discount of $20,000, left in the bank, earns exactly $1,000 a year, enough to cover the bill.
- **Repair:** Ask what the buyer **paid**, not only what the buyer **remits**.

A consequence follows. If the town repeals the tax after Ben buys, the price returns to $100,000 and Ben gains $20,000. Ana, who took the loss, gets nothing back.

#### Boundary conditions

The clean result of full capitalisation needs several things to hold:

- **The news matters, not the first bill.** Prices move when buyers come to expect the tax, which can be before it is law.
- **Delay shrinks the fall.** Bills that start years from now have a smaller present value.
- **Doubt shrinks the fall.** If buyers think the tax may be repealed, they discount it less heavily into the price.
- **Spending can offset it.** If the revenue pays for a road that raises what users will pay for the land, the price reflects both the tax and the road.
- **Rules can redirect it.** Where rent is capped by law but the cap rises with taxes, the tax may reach renters instead of the price.

#### What the real evidence says

The arithmetic above is solid within its assumptions. How completely real markets follow it is **disputed**.

- Studying a 2007 Danish local-government reform that raised land taxes in some places and cut them in others, Høj, Jørgensen and Schou found sale price changes consistent with full capitalisation. [savearchive.zbw.eu](https://savearchive.zbw.eu/bitstream/11159/1082/1/arbejdspapir_land_tax.pdf)
- A later working draft on the same reform, by Nielsson, Wroblewski and Yding (November 2024), found no effect on home prices. The authors argue that vacation homes confounded the earlier estimate, and suggest that Danish rent rules letting taxes pass to renters may explain their result. [ckwroblewski.github.io](https://ckwroblewski.github.io/research/LVT_draft.pdf)

**[Unverified]** I have not checked whether that draft was later revised or published. The practical lesson is to treat full capitalisation as a prediction to test. Where prices fall by less than $\frac{B}{r}$, later buyers do carry the part that was not priced in.

---

### Contrasting Cases

| Case | Can supply shrink? | What happens over time | Who is hit |
| --- | --- | --- | --- |
| Tax on rental buildings | Yes, slowly | Burden moves as building slows | Mostly owners first, more renters later |
| Tax on land value | Essentially no | Burden stays put | Owner when the news arrives, through price |
| Yearly fee on a legally capped number of permits | No, while permits stay worth holding | Same pattern as land | Permit holder when the news arrives |
| **Non-example:** one-time charge on whoever owns land today | Not relevant | No future bills follow the land | Today's owner pays directly; nothing to capitalise |

The non-example matters. A lower sale price comes from bills that **future owners expect to pay**. A charge that can never reach a buyer gives the buyer no reason to offer less.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Explain in your own words why a landlord's share of a rental tax can fall over ten years while the law stays the same.

> [!check]- Answer & Why  
> At first the buildings are already there, so supply barely responds and owners absorb most of the tax. Over time, money that would have built or replaced apartments goes elsewhere. Fewer apartments push rents up. The key link is **factor mobility**: a greater ability to leave raises $E_S$, which moves burden to renters, provided demand elasticity does not rise just as much.

> [!question] 2. Discrimination  
> A growing town can tax either the land under houses or the house structures, raising the same money. Which tax is more likely to show up in higher rents ten years later, and why?

> [!check]- Answer & Why  
> The **structure tax**. Builders can build fewer or smaller structures, so the supply of housing space can shrink. They cannot make the existing land disappear, so under the standard assumptions the land tax stays with owners. "Both are property taxes" hides the difference that matters.

> [!question] 3. Novel transfer  
> A city allows only 500 taxi permits. Each earns its holder $12,000 a year beyond all costs, and $r = 8\%$. A permanent yearly permit fee of $2,400 is announced. Find the old and new permit prices. Who bears the fee? Would you expect fares to rise in the long run?

> [!check]- Answer & Why  
> Old price: $\frac{12{,}000}{0.08} = 150{,}000$. New price: $\frac{9{,}600}{0.08} = 120{,}000$. Holders at the announcement lose $30,000, and later buyers earn the normal 8%.
>
> Fares should not rise because of the fee. A permit still earns $9,600, so all 500 stay in use and the supply of rides does not shrink. A long time horizon shifts burden only if something can actually adjust. If the fee were more than $12,000, permits would be handed back and the answer would change.

> [!question] 4. Spiral link: elasticity and present value  
> Suppose land supply elasticity is exactly zero. Use the burden split and then present value to show what happens to a user's payment and to the land's price when a yearly tax $T$ is announced.

> [!check]- Answer & Why  
> The user's share is $\frac{0}{0+E_D} = 0$, assuming $E_D$ is above zero. The payment $R$ is unchanged, so the owner keeps $R - T$. The price goes from $\frac{R}{r}$ to $\frac{R-T}{r}$, a fall of $\frac{T}{r}$.
>
> Elasticity tells you **who** cannot walk away. Present value tells you **when** that person takes the loss: all at once, when the future becomes expected.

---

### Retention Anchors

**Primitives**

- **Short run / long run:** before and after quantities have had time to adjust.
- **Factor mobility:** how easily an input can leave for another use or place.
- **Capitalisation:** expected future burdens built into today's asset price.
- **Permanent burden $B$ from next year:** price falls by $\frac{B}{r}$.

**Causal edges**

- More time → more ways to leave → higher elasticity → burden can move.
- Fixed supply + expected tax → lower net income → lower price now.
- Buyer pays a lower price → later tax bills are offset.

**Refuted**

- ✗ "Whoever sends in the money bears the tax."
- ✗ "Incidence is settled on day one."
- ✗ "Every new buyer of taxed land suffers the old tax again."
