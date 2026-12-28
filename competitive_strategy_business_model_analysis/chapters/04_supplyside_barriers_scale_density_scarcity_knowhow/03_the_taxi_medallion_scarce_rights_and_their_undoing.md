## The Taxi Medallion: Scarce Rights and Their Undoing

### Advance Organizer

You are in Chapter 4, on barriers that come from the supply side. The last units covered **size** and **local density**. This one covers **scarcity**: a rival stays out because it cannot get the thing it needs, at any size.

Two refreshers:

- **Added value** is what would vanish from the total if you walked away. It caps what you can capture.
- **Can a newcomer get big enough?** showed that a small market can leave an entrant stuck at high cost. Here the entrant may be refused permission to start at all.

The problem this unit solves: a company says, "We own something nobody else can get." You need to know whether that makes money, **and for whom**.

> [!question] Entry Prediction  
> A city limits the number of taxis. Each permit lets its cab earn an extra $50,000 a year. Money costs 10% a year (the cost of capital).
>
> - Ana bought her permit years ago for $200,000.
> - Ben buys an identical one today for $500,000.
> - Later, app-booked cars flood the city.
>
> Who earns more than a normal return before the apps arrive? Who is hurt most afterwards? Commit to an answer.

> [!check]- Answer & Why  
> Ana gained. Her permit is now worth $500,000, so she is $300,000 ahead on it. Ben earns only a normal return, because $10\% \times \$500{,}000 = \$50{,}000$ uses up the whole extra.
>
> Ben is hurt most afterwards. He paid a price that assumed the extra would continue.
>
> If you said "both own the same scarce thing, so both do well", that is the idea this unit repairs.

---

### Intuition to Formalism

#### Concrete: the New York medallion

A **medallion** is a city permit, shown as a metal plate, that lets a cab pick up people who wave it down on the street (a "street hail"). The city limited how many existed.

- The system began in 1937, and the price was then $10. [rstreet](https://www.rstreet.org/?p=52038&preview=true)
- Between 2002 and 2014 the price went from $200,000 to over $1 million, although city records showed driver incomes barely changed. [pulitzer](https://www.pulitzer.org/winners/brian-m-rosenthal-new-york-times)
- App-based ride vehicles numbered about 63,000 in 2015 and 100,000 by August 2018, against roughly 14,000 medallions. [en.wikipedia.com](https://en.wikipedia.com/wiki/New_York_taxi)
- In 2026, unrestricted medallions mostly sold for $100,000 to $200,000, according to a private site's summary of city sales charts. [taxidex](https://taxidex.com/taxi-licensing/taxi-medallion)

The rule was never needed for every ride, only for street hails. App cars took rides booked in advance. They **went around** the barrier.

#### Representational: same right, different price paid

The numbers below are invented to keep the arithmetic clean. They are not New York data.

**Worked example**

**Step 1. Find the yearly extra, $E$.** This is what the permit earns above what you would earn without it, after running costs and a fair wage for your own work. Here $E = \$50{,}000$.  
*Why:* only the extra comes from scarcity. Wages and fuel would be earned or paid anyway.

**Step 2. Ask what a buyer would pay.** A buyer keeps bidding while the permit returns more than money costs. Bidding stops where the two are equal:

$$
0.10 \times P = \$50{,}000 \quad\Rightarrow\quad P = \$500{,}000
$$

*Why:* at $400,000 the buyer would clear $10,000 a year for free, so someone else would offer more.

**Step 3. Compute what each holder has left each year, on the price paid.**

- Ana: $\$50{,}000 - 0.10 \times \$200{,}000 = \$30{,}000$
- Ben: $\$50{,}000 - 0.10 \times \$500{,}000 = \$0$

*Why:* money tied up in a permit could have earned 10% elsewhere.

**Step 4. Bypass the rule.** Suppose app cars cut $E$ to $10,000. The permit is now worth $\$10{,}000 / 0.10 = \$100{,}000$. Ben has lost $400,000 of value, and each year he is $40,000 short of a normal return.  
*Why:* the price was only ever a claim on future extra. Shrink the extra and the price follows.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 680 270" role="img" aria-label="Three bars comparing the yearly result for an early holder, a full-price buyer, and the same buyer after the rule is bypassed" font-family="sans-serif" font-size="13">  
<title>Who keeps the yearly extra (svg_diagram)</title>  
<rect x="0" y="0" width="680" height="270" fill="`#ffffff`" />  
<text x="10" y="24" font-size="15" font-weight="bold" fill="`#111111`">Yearly result in dollars (svg_diagram)</text>  
<text x="10" y="67" fill="`#111111`">Ana: paid 200k</text>  
<rect x="230" y="50" width="120" height="28" fill="`#9ca3af`" />  
<rect x="350" y="50" width="180" height="28" fill="`#15803d`" />  
<text x="290" y="69" text-anchor="middle" fill="`#111111`">cost 20k</text>  
<text x="440" y="69" text-anchor="middle" fill="`#ffffff`">left over 30k</text>  
<text x="10" y="122" fill="`#111111`">Ben: paid 500k</text>  
<rect x="230" y="105" width="300" height="28" fill="`#9ca3af`" />  
<text x="380" y="124" text-anchor="middle" fill="`#111111`">cost 50k</text>  
<text x="540" y="124" fill="`#111111`">left over 0</text>  
<text x="10" y="177" fill="`#111111`">Ben after bypass</text>  
<rect x="230" y="160" width="60" height="28" fill="`#9ca3af`" />  
<rect x="290" y="160" width="240" height="28" fill="`#b91c1c`" />  
<text x="260" y="179" text-anchor="middle" fill="`#111111`">10k</text>  
<text x="410" y="179" text-anchor="middle" fill="`#ffffff`">shortfall 40k</text>  
<rect x="230" y="220" width="14" height="14" fill="`#9ca3af`" />  
<text x="250" y="232" fill="`#111111`">income covering cost of money</text>  
<rect x="450" y="220" width="14" height="14" fill="`#15803d`" />  
<text x="470" y="232" fill="`#111111`">surplus</text>  
<rect x="540" y="220" width="14" height="14" fill="`#b91c1c`" />  
<text x="560" y="232" fill="`#111111`">shortfall</text>  
</svg>

**A subtlety about Ana.** She could sell today for $500,000, so keeping the permit really ties up $500,000 of her money. Her windfall (an unexpected gain) happened **when the price rose**. From then on, keeping it is like buying it again at full price.

#### Faded example: your turn

> [!question] A harbor caps fishing boats at 40  
> Each permit earns an extra $24,000 a year. The cost of capital is 8%. Kofi got his permit free when the cap began. Mei wants to buy it.
>
> - Step 1 (done for you): $E = \$24{,}000$.
> - Step 2: What price leaves a buyer with exactly a normal return?
> - Step 3: If Mei pays that, who captured the value of the cap?
> - Step 4: The cap is lifted and $E$ falls to zero. Who loses what?

> [!check]- Answer & Why  
> **Step 2:** $P = \$24{,}000 / 0.08 = \$300{,}000$.
>
> **Step 3:** Kofi. He turns a free permit into $300,000. Mei's $24,000 a year is exactly 8% on what she paid.
>
> **Step 4:** The permit's scarcity value goes to zero. Mei loses $300,000. Kofi, having sold, keeps the cash. Selling moved both the money and the risk.

#### Abstract: the invariant rule

Three terms name what you just saw.

| Term | Plain meaning |
| --- | --- |
| **Cornered resource** | Something valuable that you get on better terms than rivals can, and that they cannot copy |
| **Regulatory barrier** | A law or official rule that limits who may compete |
| **Asset price soaking up the advantage** | The price of the scarce thing rises until a new buyer earns only a normal return |

A regulatory barrier is one possible source of scarcity. A quarry in the only workable spot is another.

With $r$ as the cost of capital, and assuming $E$ stays steady indefinitely:

$$
P = \frac{E}{r} \qquad \text{Buyer's yearly surplus} = E - r \times P_{\text{paid}}
$$

**The rule:** value goes to whoever held the right **before** its price reflected the extra. The price survives only while the barrier does.

Real prices can stray from $E/r$. Buyers who expect growth pay more, and buyers who fear a rule change pay less. Buyers can also simply overpay, especially with borrowed money.

---

### First-Principles Mechanism & Misconceptions

#### Why the advantage moves into the price

Earlier you saw profit wear down toward the cost of capital through imitation. Here rivals cannot imitate the permit, so fares can stay high. The competition happens **among people trying to buy the permit**.

Customers still pay the scarcity price. The buyer passes much of it backward, to the seller as a lump sum or to the lender as **interest** (the fee for borrowing).

```mermaid
flowchart TD
    A[Rule limits number of permits] --> B[Each permit earns extra E]
    B --> C[Buyers bid against each other]
    C --> D[Price rises toward E divided by r]
    D --> E[Earlier holder: gains the rise]
    D --> F[Full-price buyer: earns about r]
    G[Rule repealed or bypassed] --> H[E shrinks and price falls]
    H --> I[Current owner loses]
    H --> J[Lender loses if debt goes unpaid]
    A -.-> G
```

#### When can a buyer still do well?

A buyer beats the normal return only with a specific reason:

1. **It paid less than $E/r$**, for example because the seller was desperate or did not see the value.
2. **It can earn more from the right than any rival bidder.** If you can earn $65,000 and the next best earns $50,000, the price need only just beat $500,000. You keep most of the $15,000 gap. That gap is your added value.
3. **The extra later grows beyond what the price assumed.** This is a bet, and it can lose.

If instead the resource can renegotiate, as a star performer or a sole supplier can, **the resource itself** collects the extra.

#### Misconception 1: "A legal barrier is permanent"

> [!question] Predict  
> Dublin had limited taxi licences for years, and owners had paid large sums for them. Would a government be able to open the market without paying owners back?

> [!check]- Refute and repair  
> **Refute:** It did. Licence prices reached about €114,000 in 2000. After a court ruling and new regulations that year, any adult able to pay a €5,000 fee could apply for a licence, and the resale market effectively ended. Owners sued, and the Court of Appeal rejected their claims in 2023.  
> [REGULATORY CAPTURE, PROPERTY RIGHTS AND TAXI DEREGULATION-A CASE STUDY +2](https://www.tcd.ie/Economics/staff/sbarrett/Producer%20Pressures%20in%202002%20and%202003%20%20to%20Reverse%20High%20Court%20%20Taxi%20Deregulation%20Decisions.doc)  
> **Repair:** A legal barrier lasts only while the rule stays in force **and** still covers what customers buy. Treat it as something with a failure risk, not as a fact of nature.

A legal wall can give way in several ways:

| Failure | What happens | Question to ask |
| --- | --- | --- |
| **Repeal** | The rule is removed | Who wants it gone, and can they win? |
| **Bypass** | A rival serves the same need outside the rule's wording | Does the rule cover the need or only one method? |
| **Dilution** | More rights are issued | Who controls the number? |
| **Expiry** | A time limit ends, as with a patent (a temporary exclusive right to an invention) | What date? |

New York's rulemaker was also a seller: the city released and sold more medallions to help fill budget holes. [rstreet](https://www.rstreet.org/?p=52038&preview=true)

#### Misconception 2: "Own a scarce asset and high returns follow"

> [!question] Predict  
> A driver-owner paid $500,000 and reports $50,000 of profit a year after a fair wage. The permit is truly scarce. Is this a strong business at a 10% cost of capital?

> [!check]- Refute and repair  
> **Refute:** $\$50{,}000 / \$500{,}000 = 10\%$. That only covers the money tied up. The profit looks large because the investment is large.
>
> **Repair:** Ask two separate questions. Is the **right** protected? Did **this owner** get it for less than it is worth to them? A yes to the first does not imply a yes to the second.

The New York collapse was worse than this tidy case. Prices had climbed without matching income, and many buyers borrowed heavily. Accounts differ on how much damage came from the apps and how much from inflated prices and risky loans.

#### "But a well-run fleet has a moat"

Cleaner cabs and better scheduling are **operational effectiveness**: doing the same activity well. They can raise profit, but rivals can copy them. Good management also could not restore scarcity once app cars arrived.

---

### Contrasting Cases

#### Case pair A: sell the right, or rent one back

A **slot** is permission to take off or land at a set time at a crowded airport. Under "grandfather rights", an airline that has held and used a slot can generally keep it.

Kenya Airways sold a morning slot at London Heathrow that it had inherited from the defunct East African Airways, for US$75 million (a reported figure, from 2016). Oman Air bought it. Kenya Airways then moved to leasing a slot from KLM, meaning it paid rent to use one. [businessdailyafrica](https://www.businessdailyafrica.com/corporate/KQ-sells-prime-Heathrow-landing-slot-for-Sh7-5-billion/539550-3101280-asagbmz/index.html)[businesstraveller](https://www.businesstraveller.com/news/2016/03/02/kenya-airways-sells-its-only-heathrow-slot/)

The seller turned an inherited right into cash. `[Inference]` The buyer earns above normal on it only if the slot is worth more to its operation than the price paid.

#### Case pair B: two direct-to-consumer soap brands

"Direct-to-consumer" means selling straight to shoppers. Both brands below are invented. Each uses an oil from a single farm that shoppers love.

|  | Brand Cedar | Brand Birch |
| --- | --- | --- |
| Deal with the farm | Fixed low price for 15 years, signed before demand took off | Renegotiated every year |
| Who gets the extra | Mostly Cedar, during the contract | Mostly the farm, at each renewal |
| Cornered resource? | **Yes**, until the contract ends | **No** |

Both can truthfully say "exclusive supply". The **terms** decide who is paid.

#### Side by side, with a non-example

| Case | Barrier now? | Who captured the value? | What undoes it? |
| --- | --- | --- | --- |
| New York medallion | Weakened by bypass | Those who sold at high prices | App-booked rides, inflated debt |
| Dublin licence after 2000 (**non-example**) | No | No new scarcity value to capture | Already undone |
| Heathrow slot | Yes, while airport space is tight | The seller, at least in part | New capacity or new slot rules |
| Cedar's contract | Yes, for its term | Cedar | Expiry, or a good substitute oil |

The Dublin licence after 2000 is still legally **required**. A requirement anyone can meet is not a barrier.

---

### Exit Check (Unassisted Production)

Answer each before opening it.

> [!question] 1. Mechanism recall  
> Without looking up: why can a full-price buyer of a truly scarce right earn only a normal return?

> [!check]- Answer & Why  
> Buyers compete for the right. While owning it pays more than the cost of capital, someone will offer more. The price rises until $r \times P$ takes up the whole extra $E$. Scarcity protects the income stream, but the price charges the newcomer for it.

> [!question] 2. Discrimination  
> Which is most clearly a cornered resource?
>
> - (a) A food-stall licence issued to every applicant
> - (b) The only usable stone quarry near a city, bought cheaply before the city grew
> - (c) A capped billboard site bought last week at a fiercely contested auction
> - (d) The best-run laundry in town

> [!check]- Answer & Why  
> **(b).** It is scarce, valuable, and held on terms rivals cannot now get.
>
> (a) is a requirement, not a barrier. (c) is scarce, but the auction probably charged the winner for the advantage. (d) shows operating skill, with nothing yet stopping imitation.

> [!question] 3. Unseen pitch  
> "Our town caps bar licences. We will buy 20 at $400,000 each. Each adds $40,000 a year. Our superior managers will add $6,000 more per licence." The cost of capital is 10\%. A bill to double the number of licences is under debate, and you estimate it would cut the extra per licence to $15,000.
>
> Judge the moat, who captures the value, and the main threat.

> [!check]- Answer & Why  
> **Before management:** the investment is $20 \times \$400{,}000 = \$8{,}000{,}000$. The extra is $20 \times \$40{,}000 = \$800{,}000$, exactly 10%. The sellers have captured the scarcity value.
>
> **Management claim:** $20 \times \$6{,}000 = \$120{,}000$ of possible surplus a year. It lasts only if rival bidders and bar owners cannot copy the managers. The pitch gives no evidence of that.
>
> **Threat:** dilution. At $15,000, a licence is worth about $150,000 on scarcity alone. That is a loss of $250,000 each, or $5,000,000 across 20. With the managers' $6,000 included, $21,000 supports $210,000, still a $3,800,000 loss.
>
> **Verdict:** the cap may protect licensed bars as a group today, but this buyer has shown no durable advantage and carries the rule-change risk.

> [!question] 4. Spiral link: added value and cost of capital  
> A soap brand earns an extra $200,000 a year using a farm's rare oil. Many other brands could sell it equally well. The supply contract ends next month.
>
> What is the brand's added value from this oil, who will capture the $200,000, and what should a buyer of this brand pay for it?

> [!check]- Answer & Why  
> The brand's added value is close to zero: if it walks away, another brand creates about the same value. The farm is the scarce party and can demand nearly all $200,000 at renewal.
>
> A buyer should pay almost nothing for that income stream. Capitalizing it as $\$200{,}000 / r$ would treat one month of income as if it were permanent. Any invested money still has to earn the cost of capital from something that lasts.

---

### Retention Anchors

**Primitives**

- Cornered resource: valuable, uncopyable, and held on favorable terms.
- Regulatory barrier: a rule limiting who may compete.
- Price of a steady scarce right: $P = E/r$.

**Causal edges**

- Scarcity → extra income → bidding → higher price → new buyer earns about $r$.
- Early holding → price rises → the holder gains, and banks it by selling.
- Repeal, bypass, dilution or expiry → smaller $E$ → the current owner and possibly the lender lose.
- A resource that can renegotiate → it collects the extra itself.

**Refuted**

- "Legal means permanent." Rules get repealed, bypassed, diluted or timed out.
- "Scarce means profitable for whoever owns it." The price paid may already contain the profit.
- "Running it well is the moat." Copyable skill is not a barrier.

**Next:** a barrier with no permit or contract behind it, and why rivals could tour Toyota and still lag.
