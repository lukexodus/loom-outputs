## Your Turn: Who Gets the Money in Music Streaming?

### Advance Organizer

**Goal:** split the value from a music subscription among **listeners**, the **streaming service** and **rights holders**, then predict how the split moves if music ownership changes.

A **rights holder** owns a song or a recording, so a service needs its permission (a **licence**) to play it. Here the group includes record labels and songwriters' publishers. Artists and songwriters are usually paid out of the group's share.

**Refresher:** airlines create plenty of value, but rivals, suppliers and price-shopping customers drain away much of their profit.

**Use this procedure when** a business sits between customers and outside owners of something it needs.

Start with two companies. The year is 2025.

- **Spotify**, the app many listeners see daily, had revenue of €17.2 billion and operating income of €2.2 billion. That is a margin of about 12.8%, after losses at the operating level in 2022 and 2023. [tikr](https://www.tikr.com/blog/spotify-stock-is-down-24-over-the-past-6-months-could-spot-reach-657)
- **Universal Music Group**, a label many listeners never think about, reported revenue of €12,507 million and operating profit of €1,998 million, a margin of about 16.0%. [bolsamania](https://www.bolsamania.com/nota-de-prensa_print/mercados/universal-music-group-nv-reports-financial-results-for-the-fourth-quarter-and-full-year-ended-december-31-2025--21946174.html)

The less visible company had the higher margin. These margins don't measure the value split, and Universal does more than license streaming. The pair simply shows that visibility and profit can come apart.

You saw this with cola. Bottlers did the heavy, visible delivery work, while concentrate makers held what was hard to replace and earned higher margins.

> [!question] Entry Prediction  
> A listener pays $12 a month to a streaming app. The app pays $8.40 to rights holders and $2.40 for servers, payment fees and staff. Someone says, "All $12 goes to the app, so the app captures the most value." Where does that reasoning fail?

> [!check]- Answer & Why  
> Money **passing through** a company is not money it **keeps**. The app keeps $3.60 after paying rights holders, and only $1.20 after running costs.
>
> Value captured by listeners and rights holders also depends on what each would have been willing to pay or accept, which the price alone does not show.

---

### Conceptual Why + Worked Example

#### Why the steps work

Price and payments only **divide** value. To see the division, you need the outer edges:

- the most the listener would pay (**willingness to pay**)
- the least the suppliers would accept (**willingness to sell**)

Then **added value** (what vanishes if one party walks away) tells you the most that party can hope to capture.

The new idea is **supplier concentration**: how far something a business needs comes from only a few sellers, each negotiating as one unit.

This matters in streaming. For Spotify in 2025, Universal, Sony, Warner and Merlin (an agency negotiating for many independent labels) together accounted for approximately 72% of streams of audio content delivered by record labels. [content.edgar-online.com](https://content.edgar-online.com/ExternalLink/EDGAR/0001628280-26-006874.html?hash=b52e9067e364820855e07a1abc23605a4190c30f894c0f9d3103c20b8a9fcbb8&dest=ck0001639920-20251231_htm)

The picture below uses made-up block sizes to show why that matters.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 210" role="img" aria-label="Removing one large owner leaves a big hole in the catalog, while removing one small owner leaves a tiny gap.">  
<title>The walk-away hole (svg_diagram)</title>  
<rect width="640" height="210" fill="`#ffffff`" />  
<g font-family="sans-serif" font-size="14" fill="`#111111`">  
<text x="20" y="26">Few large owners: one walks away (svg_diagram)</text>  
<rect x="20" y="38" width="180" height="50" fill="`#ffffff`" stroke="`#c0392b`" stroke-width="3" stroke-dasharray="7 5" />  
<text x="68" y="68" fill="`#c0392b`">30% hole</text>  
<rect x="204" y="38" width="140" height="50" fill="`#4a78b5`" />  
<rect x="348" y="38" width="104" height="50" fill="`#4a78b5`" />  
<rect x="456" y="38" width="164" height="50" fill="`#4a78b5`" />  
<text x="20" y="132">Many small owners: one walks away</text>  
<rect x="20" y="144" width="600" height="50" fill="url(#slivers)" />  
<rect x="140" y="142" width="10" height="54" fill="`#ffffff`" stroke="`#c0392b`" stroke-width="2" />  
<text x="330" y="132" fill="`#c0392b`">tiny gap at the red mark</text>  
</g>  
</svg>

The new output is a **value-capture forecast**: each party's share now, plus which way each share moves if one named condition changes, and why.

#### Worked example (all numbers are made up for teaching)

```mermaid
flowchart LR
    L["Listener<br/>would pay up to $18"] -->|"pays $12"| S["Streaming service<br/>keeps $3.60"]
    S -->|"$8.40"| R["Rights holders<br/>would accept $3.00"]
    S -->|"$2.40"| C["Servers, fees, staff<br/>paid their minimum"]
```

**Step 1: Find total value.** Subtract every supplier's minimum from what the listener would pay.

$$
18 - (3.00 + 2.40) = \$12.60
$$

*Why:* this is all there is to share. We assume the server, payment and staff suppliers receive just their minimum, so they capture nothing extra.

**Step 2: Split it at today's prices.**

| Party | Calculation | Value captured | Share |
| --- | --- | --- | --- |
| Listener | 18 − 12 | $6.00 | 47.6% |
| Service | 12 − 8.40 − 2.40 | $1.20 | 9.5% |
| Rights holders | 8.40 − 3.00 | $5.40 | 42.9% |

*Why:* each party's gain is the gap between what it gets and its own limit. The visible app handles $12, keeps $3.60 and captures only $1.20.

**Step 3: Run the walk-away test on the largest label** (30% of plays). Without it, suppose the listener would pay only $10, and the remaining owners' minimum is $2.10.

$$
\text{Added value} = 12.60 - (10 - 2.10 - 2.40) = \$7.10
$$

*Why:* a $10 value is below the $12 price, so the listener would leave. This label is very hard to do without, which gives it a high ceiling.

**Step 4: Run it on the service.** A rival app has the same music, and the listener would pay $16.50 for it.

$$
\text{Added value} = 12.60 - (16.50 - 3.00 - 2.40) = \$1.50
$$

*Why:* if this app vanished, little would be lost. It can capture at most $1.50.

**Step 5: Forecast a change.** Now 10,000 small owners each hold 0.01% of plays.

- **Rights holders fall.** Losing any one barely matters, so each is an interchangeable player. The service can offer a take-it-or-leave-it rate. Suppose payments drop to $5.00.
- **Who receives the freed $3.40 depends on rivalry among services.** With rivals, the most this service can charge is payment + running costs + its added value: 5.00 + 2.40 + 1.50 = $8.90. Suppose price settles at $8.70.
- **With only one service**, listeners have nowhere else to go. Suppose price stays at $12.

| Scenario | Listener | Service | Rights holders | Total |
| --- | --- | --- | --- | --- |
| A. Few big owners, rival services | $6.00 | $1.20 | $5.40 | $12.60 |
| B. Many small owners, rival services | $9.30 | $1.30 | $2.00 | $12.60 |
| C. Many small owners, one service | $6.00 | $4.60 | $2.00 | $12.60 |

The lesson is in B versus C. Weaker suppliers free up value, but **a platform keeps it only if customers can't easily go elsewhere**.

---

### Faded Example

An audiobook app is the only one in its country (numbers made up).

- Listener would pay: $20. Price: $15.
- The app pays publishers $9. Their minimum is $4.
- Running costs: $3, paid to suppliers at their minimum.
- Three publishers supply 80% of listening.

**Step 1 (done):** total value = 20 − (4 + 3) = $13.

> [!question] Fill in Steps 2 and 3  
> **Step 2:** What does each of the three parties capture now?
>
> **Step 3:** Ownership spreads across thousands of small publishers, and payments fall to $6. What price do you expect, and what is the new split?

> [!check]- Answer & Why  
> **Step 2:** listener 20 − 15 = **$5**; app 15 − 9 − 3 = **$3**; publishers 9 − 4 = **$5**. The total is $13.
>
> **Step 3:** with no rival app, there is no competitive push to lower the price, so hold it at about **$15**. Listener **$5**; app 15 − 6 − 3 = **$6**; publishers 6 − 4 = **$2**.
>
> **Why:** the $3 that publishers lose moves to the app. This is scenario C. If a second app with the same books appeared, you would expect much of that $3 to pass through to listeners.

---

### Boundary Conditions & Failure Modes

**1. Few sellers is not enough.** If four flour mills sell identical flour, a bakery can drop one and buy from another. Concentration bites when each large seller is hard to replace. Music catalogs behave like **complements** (listeners want all of them), so one label's songs don't substitute for another's.

**2. Count negotiators, not owners.** Small owners can regroup behind one agent. Spotify says independent artists and labels earned half of all royalties in 2025. Yet the 72% group includes the majors' independent distribution arms plus Merlin. Many "independents" therefore reach the service through a large negotiator. [newsroom.spotify.com](https://newsroom.spotify.com/?p=38907)[musicbusinessworldwide](https://www.musicbusinessworldwide.com/the-empire-strikes-back-the-majors-and-merlin-gained-a-bit-of-market-share-on-spotify-last-year/)

**3. Dependence can run both ways.** Spotify reports that it accounts for roughly 30% of recorded music revenue. A label that walked away would lose a lot too. Added value sets a ceiling, and bargaining decides where the payment lands beneath it. [newsroom.spotify.com](https://newsroom.spotify.com/2025-)

**4. The service can push back.** It can steer listening toward content the big labels don't own, such as podcasts. Spotify also has arrangements in which rights holders give discounts in return for promotion. [tumisangbogwasi](https://tumisangbogwasi.com/blog/business-war-room/spotify-business-model-strategy/)

**5. The inputs are estimates.** No company report lists a listener's willingness to pay. Try a high and a low guess, and see whether your ranking of the parties survives.

#### Three tempting shortcuts

| Shortcut | Why it fails here |
| --- | --- |
| "A better-run app will capture more." | Operational effectiveness helps, but rivals can imitate features while offering largely the same music. |
| "Getting there first locks in the win." | Rhapsody sold streaming subscriptions in 2001, years before Spotify launched in 2008. Being first did not secure the market. |
| "Network effects protect the app." | A **network effect** means a product becomes more useful as more people use it. It protects only if that extra usefulness is large and rivals can't match it. It does not by itself remove a label's power. |

**Moat verdict for a streaming service [Inference]:** habit and saved playlists give some protection against listeners leaving. They give much less protection against suppliers claiming the value. Watch for rivals too: Spotify's own filing warns that Apple, Alphabet and Amazon can offer competing services at little or no profit or even at a loss. [sec](https://www.sec.gov/Archives/edgar/data/1639920/000162828026006874/ck0001639920-20251231.htm)

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: Make the full forecast  
> A streaming market has three rival services with the same music. All numbers are made up.
>
> - A listener would pay $14 and pays $10.
> - The service pays $7.00 to two dominant labels, whose minimum is $2.00.
> - Running costs are $2.20, paid to suppliers at their minimum.
>
> (a) Split the value. (b) Rights then spread across 5,000 small owners, and payments fall to $4.50. Predict the direction of each party's share. (c) Calculate the split if price settles at $7.60.

> [!check]- Answer & Why  
> **(a)** Total = 14 − (2.00 + 2.20) = $9.80. Listener $4.00 (40.8%), service $0.80 (8.2\%), rights holders $5.00 (51.0%).
>
> **(b)** Rights holders fall, because no single owner is now hard to replace. Listeners rise, because rival services compete away much of the saving. The service changes little, because its own added value has not grown.
>
> **(c)** Listener 14 − 7.60 = **$6.40** (65.3\%). Service 7.60 − 4.50 − 2.20 = **$0.90** (9.2%). Rights holders 4.50 − 2.00 = **$2.50** (25.5\%). The total is still $9.80.
>
> **Why it matters:** total value stayed the same. Only bargaining positions and the split changed.

> [!question] Problem 2: Judge a new pitch  
> A food delivery founder says: "We're the most downloaded app, and we list 4,000 independent restaurants. More restaurants bring more diners, so we'll capture most of the value." Two rival apps list nearly the same restaurants, and diners compare fees before ordering.
>
> Who is likely to gain? Is a moat shown? Name two moves that could break the model.

> [!check]- Answer & Why  
> **Suppliers:** each restaurant is small and easy to replace from the app's point of view, so restaurants have weak bargaining power.
>
> **Platform:** that does **not** mean the app captures most of the value. Diners can get nearly the same food from two rivals, so this app's added value is small. Expect much of the value to flow to diners through lower fees and discounts.
>
> **Moat:** not shown. The network effect is real only as far as more restaurants attract more diners, and rivals have nearly the same restaurants. Downloads show visibility, not value captured.
>
> **Breaking moves (any two):** a rival cuts diner fees; a rival offers restaurants a lower commission (the app's cut of each order); restaurants push direct ordering; restaurants band together to negotiate as one.
>
> **What would change the verdict:** evidence that diners or restaurants would lose a lot by leaving this app in particular.

---

### Retention Anchors

**Decision triggers**

- "Our app is where customers are." Ask what vanishes if the app does.
- "A few firms supply what we need." Ask whether you could drop any one of them.
- "Supplier costs will fall." Ask who keeps the saving: the platform or its customers.

**Invariants**

- Total value = willingness to pay − willingness to sell.
- The parties' captured amounts add up to total value.
- A party cannot expect to capture more than its added value.
- A price change alone moves value between parties. Total value changes only if willingness to pay, willingness to sell or the number of trades changes.

**Error traps**

- Confusing money handled, money kept and value captured.
- Counting owners when you should count negotiators.
- Assuming weak suppliers make a strong platform. Check rivalry first.
