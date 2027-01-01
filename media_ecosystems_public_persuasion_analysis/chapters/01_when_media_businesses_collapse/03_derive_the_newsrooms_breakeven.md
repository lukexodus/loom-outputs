## Derive the Newsroom's Break-Even

### Advance Organizer

**Goal.** Build the ad-revenue formula from what its price means, then find how many pageviews an outlet needs to cover its costs.

**What you bring**

- *Counts, Shares, and Base Rates:* a per-thousand figure is a rate, so to use it you first work out how many thousands you have.
- *Two Customers, One Product:* in an ad-funded outlet, readers get the pages while advertisers pay for the readers' attention.

**When to use this.** Use it whenever money comes from ads paid per showing and someone claims that big or rising traffic proves the business is fine.

> [!question] Entry Prediction  
> The Harbor Ledger is an invented local news site that is losing money. Its manager publishes three times as many stories, and monthly pageviews double. Ads per page and the price of ads stay the same.
>
> Does the loss shrink, vanish or grow? Write your answer and one reason before opening.

> [!check]- Answer & Why  
> You can't tell from traffic alone, because you also need to know what the extra stories cost and what each one earns. In the Ledger's case below, the loss **grows**. Each added story earns $48 and costs $60, so publishing more of them loses more money.

### Conceptual Why + Worked Example

#### Start with one reader

A **pageview** is one page opened once. Suppose each Ledger page shows 3 ads. One reader opening one page then creates 3 **ad impressions**. An ad impression is one ad shown one time. It is not a person and not a click.

Advertisers buy impressions in blocks of a thousand. The price of one block is the **CPM**, short for *cost per mille* (*mille* is Latin for thousand). At a $4 CPM:

| Pageviews | Impressions (3 per page) | Blocks of 1,000 | Ad revenue |
| --- | --- | --- | --- |
| 1,000 | 3,000 | 3 | $12 |
| 2,000 | 6,000 | 6 | $24 |
| 10,000 | 30,000 | 30 | $120 |

#### Two kinds of cost

- A **fixed cost** stays the same this month however many stories you publish, such as rent or an editor's salary.
- A **per-story cost** is paid again for every story, such as a freelance writer's fee.

The Ledger's March figures:

| Item | Amount |
| --- | --- |
| Ads per page | 3 |
| CPM | $4 |
| Fixed cost | $24,000 |
| Stories published | 200 |
| Cost per story | $60 |
| Average pageviews per story | 8,000 |

#### The chain you are computing

```mermaid
flowchart LR
  S[Stories published] --> P[Pageviews]
  P -->|times ads per page| I[Ad impressions]
  I -->|divide by 1000| B[Blocks of a thousand]
  B -->|times CPM| R[Revenue]
  S -->|times cost per story| V[Story costs]
  F[Fixed cost] --> C[Total cost]
  V --> C
  R --> X{Revenue minus cost}
  C --> X
```

Notice that publishing stories feeds **both sides**: it can raise revenue, and it always raises cost.

#### Worked example: March

| Step | Calculation | Why this step |
| --- | --- | --- |
| 1. Pageviews | 200 × 8,000 = 1,600,000 | Stories and traffic per story give total traffic. |
| 2. Impressions | 1,600,000 × 3 = 4,800,000 | Every pageview shows 3 ads. |
| 3. Blocks | 4,800,000 ÷ 1,000 = 4,800 | The price is per thousand, not per ad. |
| 4. Revenue | 4,800 × $4 = $19,200 | Each block earns one CPM. |
| 5. Total cost | $24,000 + (200 × $60) = $36,000 | Fixed cost plus all story costs. |
| 6. Profit | $19,200 − $36,000 = **−$16,800** | A negative profit is a loss. |

#### Run it backward to break even

**Break-even** is the point where revenue equals cost, so profit is zero. Start from the $36,000 cost and undo each operation in reverse order:

1. Blocks needed: $36,000 ÷ $4 = 9,000. *Why: each block pays $4.*
2. Impressions needed: 9,000 × 1,000 = 9,000,000. *Why: each block holds 1,000.*
3. Pageviews needed: 9,000,000 ÷ 3 = **3,000,000**. *Why: each pageview supplies 3.*

Check it forward: 3,000,000 × 3 ÷ 1,000 × $4 = $36,000. The Ledger has 1,600,000 pageviews, so it is 1,400,000 short.

In general form:

$$
\text{revenue} = \frac{\text{pageviews} \times \text{ads per page}}{1000} \times \text{CPM}
$$

$$
\text{break-even pageviews} = \frac{\text{total cost}}{\text{CPM}} \times \frac{1000}{\text{ads per page}}
$$

$$
\text{total cost} = \text{fixed cost} + (\text{stories} \times \text{cost per story})
$$

If the answer is not a whole number, round **up**, because rounding down leaves you slightly short.

#### The traffic push that made things worse

The manager adds 400 quick stories. Each costs $60 but draws only 4,000 pageviews.

|  | March | After the push |
| --- | --- | --- |
| Stories | 200 | 600 |
| Pageviews | 1,600,000 | 3,200,000 |
| Revenue | $19,200 | $38,400 |
| Total cost | $36,000 | $60,000 |
| Profit | −$16,800 | **−$21,600** |
| Break-even pageviews | 3,000,000 | 5,000,000 |

Traffic and revenue both doubled. Traffic even passed the *old* break-even line, but the line had moved to 5,000,000.

#### The number that explains it

How many pageviews must one story draw just to pay its own cost?

$$
\frac{\$60}{\$4} \times \frac{1000}{3} = 5000
$$

- **Below 5,000:** each such story deepens the loss. The new ones drew 4,000, earned $48 and lost $12 each, for $4,800 in total.
- **Above 5,000:** each story has money left over to help pay the fixed cost. March's stories drew 8,000, earned $96 and left $36 each.

So more traffic *can* help. At $36 left per story, the Ledger needs $24,000 ÷ $36 = 666.7, so **667 stories**, to break even. That holds only if every added story still draws 8,000, which is a big assumption.

**Follow the incentive.** Payment per impression gives the outlet a reason to chase pageviews. That reason does not guarantee that each chased pageview is worth what it costs to get.

**Count versus rate.** "3.2 million pageviews" is a count. Pageviews per story is the rate you compare with 5,000. One viral hit of 500,000 pageviews would earn $6,000, only a quarter of one month's fixed cost. Check how often such hits happen (the base rate) before planning on another.

### Faded Example

The Ridge Courier (also invented) has these monthly figures: 4 ads per page, $5 CPM, $18,000 fixed cost, 150 stories at $80 each, and 6,000 pageviews per story.

Step 1 is done: 150 × 6,000 = 900,000 pageviews, and 900,000 × 4 = 3,600,000 impressions.

> [!question] Fill the missing steps  
> Write out each calculation and a short reason for it.
>
> 1. Revenue = ______
> 2. Total cost and profit = ______
> 3. Break-even pageviews, working backward in three moves = ______
> 4. Pageviews one story needs to pay its own cost = ______
> 5. Would more stories at 6,000 pageviews help? How many stories would break even?

> [!check]- Answer & Why
>
> 1. 3,600,000 ÷ 1,000 × $5 = **$18,000**. Count the blocks, then price them.
> 2. $18,000 + (150 × $80) = **$30,000**, so profit is **−$12,000**.
> 3. $30,000 ÷ $5 = 6,000 blocks, then 6,000,000 impressions, then ÷ 4 = **1,500,000 pageviews**.
> 4. $80 ÷ $5 × 1,000 ÷ 4 = **4,000 pageviews**.
> 5. **Yes.** Each story earns $120 and costs $80, leaving $40. $18,000 ÷ $40 = **450 stories**, provided the new ones also draw 6,000.
>
> The contrast with the Ledger's push is the lesson. Added stories help when they clear their own cost and hurt when they don't.

### Boundary Conditions & Failure Modes

The formula is arithmetic built on assumptions. Check each one.

| Assumption | When it breaks | What to do |
| --- | --- | --- |
| Every ad slot earns money | Some slots go unsold, and some readers block ads. | Count only paid impressions. If 70% of slots pay, the Ledger's March break-even becomes 3,000,000 ÷ 0.7, about 4,285,715 pageviews. |
| CPM is one steady number | Prices vary by season, advertiser and audience. | Try a low, middle and high CPM. |
| Advertiser's price reaches the outlet | Companies that arrange the ad sale may keep a share. | Use the CPM the outlet actually receives. |
| More ads per page means more money | Cluttered pages may drive readers away, a balancing loop. | Don't hold pageviews constant without evidence. |
| Fixed costs stay fixed | Large growth may require another editor or more equipment. | Recalculate when costs jump. |
| Ads are the only income | The outlet also earns money elsewhere. | Subtract that income from total cost before working backward. |
| Money arrives when earned | Ad payments can lag by weeks or months. | Check cash on hand too. A delay can sink an outlet that breaks even on paper. |

### Exit Check (Unassisted Problem & Transfer)

Close the sections above before you start.

> [!question] 1. Unassisted problem  
> A news site shows 5 ads per page at a $2 CPM. Its monthly fixed cost is $30,000. It publishes 300 stories at $50 each, averaging 12,000 pageviews.
>
> a) Starting only from the meaning of CPM, write the revenue formula and explain each operation.  
> b) Find the profit and the break-even pageviews.  
> c) The editor proposes 200 extra stories at $50 each, drawing 4,000 pageviews each. Should the site do it?

> [!check]- Answer & Why  
> a) Pageviews × ads per page counts impressions. Dividing by 1,000 counts the priced blocks. Multiplying by CPM turns blocks into money.
>
> b) Pageviews are 3,600,000, so revenue is 18,000 blocks × $2 = $36,000. Cost is $45,000. Profit is **−$9,000**. Break-even is $45,000 ÷ $2 × 1,000 ÷ 5 = **4,500,000 pageviews**.
>
> c) **No, not on these figures.** A story needs 5,000 pageviews to pay its own $50. These draw 4,000, so each loses $10. Traffic rises by 800,000, yet the loss grows by $2,000 to **$11,000**.

> [!question] 2. Transfer: a public claim  
> A free video-news site announces its "strongest year ever" because monthly pageviews rose from 5,000,000 to 7,000,000. It shows 2 ads per page. Over the same period, its CPM fell from $8 to $5 after advertisers pulled back during a controversy, and monthly costs rose from $70,000 to $90,000.
>
> Judge the claim. Then say who might gain from making it.

> [!check]- Answer & Why
>
|  | Before | Now |
| --- | --- | --- |
| Revenue | $80,000 | $70,000 |
| Cost | $70,000 | $90,000 |
| Profit | +$10,000 | −$20,000 |
| Break-even pageviews | 4,375,000 | 9,000,000 |
>
> The traffic figure may be true, but it does not support "strongest" as a business. Traffic rose 40% while revenue fell, because each pageview now earns 1 cent instead of 1.6 cents. Costs rose too.
>
> Managers seeking investors, lenders or advertisers may have a reason to lead with the biggest number. That is a reason to ask for revenue and cost, not proof that anyone is lying.

### Retention Anchors

**Decision triggers**

- You hear "record traffic": ask for CPM, ads per page and total cost.
- You hear "publish more": ask whether each new story clears its own cost.

**Invariants**

- Impressions = pageviews × ads per page.
- Revenue = impressions ÷ 1,000 × CPM.
- Break-even means revenue equals total cost.

**Error traps**

- Multiplying pageviews by CPM directly, which skips both the ad count and the ÷ 1,000.
- Treating an impression as a person or a click.
- Leaving per-story costs out of the total.
- Holding the break-even line still after the publishing plan changes.
- Assuming extra stories will draw as much traffic as the current average.

**One sentence to keep:** traffic helps only when what it earns exceeds what it costs to produce, and the business is healthy only when the total left over also covers the fixed cost.
