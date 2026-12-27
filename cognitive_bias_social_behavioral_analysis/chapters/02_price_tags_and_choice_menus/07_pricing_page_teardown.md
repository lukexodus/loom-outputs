## Pricing Page Teardown

### Advance Organizer

**Goal.** Given a pricing page you have never seen, you will list what might be steering buyers, give an ordinary explanation for each item, and design a change that would tell the two apart. A *teardown* means taking the page apart one element at a time.

**When to use it.** Use this when someone says "this page makes people buy X" and you want to know whether that is true, and why.

**What you already have**

| Tool | One-line refresher |
| --- | --- |
| Anchoring | A starting number can pull a later judgment toward it. |
| Decoys and middles | A dominated option (beaten by a rival) or a middle position can shift choices. |
| Defaults | The pre-selected option can win through inertia or by seeming recommended. |
| Drip and partitioned pricing | Fees shown late, or listed separately, can change how costly something seems. |
| Free and 99 | A price of zero, or a lower first digit, can matter more than the money involved. |
| Sunk costs and mental accounts | Money already gone, or mentally labeled for one use, can sway a choice about the future. |

Two earlier habits carry this unit. First, keep **what people did** separate from **why they did it**. Second, run a **frame audit**: restate the offer neutrally, then try a flipped version.

---

### Entry Prediction

PixelShelf is an invented photo-storage service. Its page shows three plans, with yearly billing already switched on.

|  | Basic | Plus | Pro |
| --- | --- | --- | --- |
| Storage | 100 GB | 500 GB | 1,000 GB |
| Price per month, billed yearly | $5.99 | $13.99 | ~~$19.99~~ $12.99 |

Choosing monthly billing raises Pro to $16.99. A $1.50 monthly service fee first appears on the final payment screen.

<!-- tapestry-visual:start id=ch02.it07.v1 -->
![Pricing page wireframe with three plans, labels marking a pre-selected billing switch, a dominated middle plan, a crossed-out price, a price ending, and a fee added at checkout.](Attachments/ch02_it07_v1.jpg)
*Each labeled feature is something to investigate, not yet a proven cause.*
<!-- tapestry-visual:end id=ch02.it07.v1 -->

> [!question] Predict before reading on  
> Of every 100 buyers, 70 choose Pro and almost none choose Plus. A colleague says, "The page is manipulating them." If PixelShelf deleted Plus, what would happen to the number choosing Pro?

> [!check]- Answer & Why  
> **You cannot tell from this page.** The count of 70 per 100 describes what buyers did, not why.
>
> - If buyers simply want lots of storage at a good price, deleting a plan almost nobody buys should change little.
> - If Plus works as a decoy, making Pro look better by comparison, deleting it should lower Pro's share.
>
> The two explanations disagree about what happens next. That disagreement is what lets you test them. "Nobody buys Plus, so it does nothing" is the naive step that fails: an unchosen option can still affect other choices.

---

### Conceptual Why + Worked Example

#### Why one look is not enough

In a well-known classroom demonstration, Dan Ariely asked business students to pick a magazine subscription. When a dominated print-only option was listed, 84 of 100 chose the print-plus-web bundle. When it was removed, only 32 of 100 did. These were hypothetical choices, but an option nobody wanted clearly mattered.

Now the contrast. Frederick, Lee and Baskin (2014) found that this decoy pattern often vanished, or even reversed, when a product quality was shown as a picture or experienced directly instead of given as a number.

So a famous result gives you a **suspect**, not a verdict. You need two new tools.

- A **mechanism inventory** is a list of every page element that could be steering behavior. Each entry names the candidate mechanism *and* an ordinary economic explanation, meaning a reason a well-informed buyer with steady tastes would act the same way.
- A **counterfactual redesign** is a changed version of the page that shows what would happen if one feature were different. It is useful only if your two explanations predict different results.

#### The four steps

1. **Restate the offer neutrally.** Work out what each buyer pays and gets. This stops you calling a choice foolish when it is a good deal.
2. **Build the inventory.** One row per element, each with a rival explanation, so your first idea has to compete.
3. **Redesign one feature at a time.** Changing two at once creates a confound: you cannot tell which did the work.
4. **Randomly assign visitors and compare.** Random assignment makes the groups alike apart from chance, so a gap larger than chance would give points to your change.

```mermaid
flowchart TD
    A["One page element"] --> B["Candidate mechanism"]
    A --> C["Ordinary explanation"]
    B --> D["Change the feature the mechanism needs"]
    C --> D
    D --> E{"Different predictions?"}
    E -- "No" --> F["Try another redesign"]
    F --> D
    E -- "Yes" --> G["Randomly assign visitors to a version"]
    G --> H["Compare behavior per visitor"]
```

#### Step 1: Neutral restatement of PixelShelf

Include the fee, because the buyer pays it.

- Pro billed yearly: $(12.99 + 1.50) \times 12 = 173.88$ dollars for one year.
- Pro billed monthly: $16.99 + 1.50 = 18.49$ dollars for each month you stay.

A full year of monthly billing costs $18.49 \times 12 = 221.88$ dollars, so yearly saves $48. But someone who stays 9 months pays $18.49 \times 9 = 166.41$ dollars monthly, which is *less* than $173.88. Assuming no refunds, yearly billing wins only from 10 months on.

#### Step 2: The inventory

| Element | Candidate mechanism | Ordinary explanation |
| --- | --- | --- |
| Plus costs more than Pro and stores less | Attraction (decoy) effect | Pro is simply a good fit for the price |
| Crossed-out $19.99 | Anchor: $12.99 seems low beside it | $12.99 is worth paying on its own merits |
| Yearly billing pre-selected | Default | Buyers expect to stay and want the saving |
| $12.99 rather than $13 | Left-digit effect | A one-cent difference is trivial and changes nothing |
| Fee shown at the end | Drip pricing | Buyers would pay the full total anyway |

"Ordinary" does not mean "true". It is the rival your candidate has to beat.

#### Step 3: The redesigns

Each new version differs from the original in one way only.

| Change | If the mechanism operates | If only the ordinary explanation holds |
| --- | --- | --- |
| Remove Plus | Fewer visitors buy Pro | Pro purchases stay about the same |
| Remove the crossed-out price | Fewer buy Pro | About the same |
| Require an active billing choice, showing both options | Fewer choose yearly | About the same share chooses yearly |
| Show $13.00 | A drop much larger than one cent would suggest | About the same |
| Show $14.49 from the first screen | Fewer complete a purchase | About the same number complete |

The crossed-out price needs care. If the page said the discount ended Friday, removing the old price could also remove real news that the price will rise. Both explanations would then predict a drop, and you would need a different redesign.

For the fee, count purchases **per visitor who saw the first screen**. Counting only people who reached checkout changes the denominator and compares differently filtered groups.

#### Step 4: Read a result

Suppose (invented numbers) each version gets 1,000 visitors. With Plus, 124 buy Pro. Without it, 121 do.

The gap is 0.3 percentage points, easily produced by chance. This gives **little support** for a decoy effect here. It does not prove the effect is zero, since a small one could hide in a sample this size. The page can sell Pro well for perfectly ordinary reasons.

---

### Faded Example

CrateChef, an invented meal-kit service, offers these weekly boxes with "FREE delivery".

|  | 2 meals | 3 meals ("Most popular") | 4 meals |
| --- | --- | --- | --- |
| Price | $24 | $33 | $48 |
| Per meal | $12 | $11 | $12 |

A $6 dessert add-on is already ticked.

> [!question] Fill in the blanks (A to E)
>
| Element | Mechanism | Ordinary explanation | Redesign | Predictions |
| --- | --- | --- | --- | --- |
| 3-meal box in the middle | **(A)** ___ | Three dinners suit many homes, at the lowest price per meal | Add a 6-meal box at $72 | **(B)** Mechanism: ___ Ordinary: ___ |
| "FREE delivery" | Zero-price effect | **(C)** ___ | **(D)** ___ | Free version sells more, versus no difference |
| Ticked dessert | **(E)** Complete the whole row yourself |  |  |  |
>
> **Extra step:** Why might removing "Most popular" fail to separate your explanations?

> [!check]- Answer & Why  
> **(A)** Compromise effect: a middle option can feel like the safe choice.
>
> **(B)** *Mechanism:* the 4-meal box is no longer an extreme, so its share of buyers can rise, partly at the 3-meal box's expense. *Ordinary:* a new larger box may draw buyers away from old ones, but it gives nobody a new reason to switch **to** 4 meals. That share should stay level or fall.
>
> **(C)** Buyers care about the total. Delivery included at no extra charge is just part of a $33 price.
>
> **(D)** Compare "$33, free delivery" with "$32 box plus $1 delivery". The total is identical, so only the presentation differs. Note a complication: partitioned pricing could make the $32 version sell **more**, by making the box look cheaper. Two influences may pull in opposite directions, and a tie would not show that both are absent.
>
> **(E)** Default. Ordinary explanation: many buyers want dessert. Redesign: same $6 offer, box unticked. A default predicts fewer dessert orders; a real preference predicts about the same. Also track later removals and complaints, since an order at sign-up may not reflect what people wanted.
>
> **Extra step:** "Most popular" is both an implied recommendation and possibly useful information that others like the box. Removing it removes both, so both predict a drop. Comparing it with a badge reading "Our suggestion" helps, because that recommends without claiming popularity.

---

### Boundary Conditions & Failure Modes

| Trap | Why it fails | What to do |
| --- | --- | --- |
| "It sells well, so it exploits a bias." | Good value and real needs also sell. | Require a prediction that differs from the ordinary explanation. |
| "I can name it, so it cannot affect me." | Knowing a label is not a tested defense. | Compare totals and needs in writing before choosing. |
| "The lab showed it, so this page has it." | Effects depend on format, product and people. | Test on this page with these visitors. |
| "Add a reward and effort will rise." | Payment can fail or backfire. | Test the reward against no reward. |
| "No overall change means no influence." | Opposite influences, or different groups, can cancel out. | Say "no net difference detected". |
| "Every element must fit my list." | A line such as "Join 40,000 teams" may involve something not yet covered. | Record it as unclassified, with an ordinary explanation. |

#### Three pieces of evidence behind these warnings

- **Warnings are limited.** Epley and Gilovich (2005) found that warnings and accuracy rewards reduced anchoring on starting numbers people came up with themselves, but not on numbers handed to them. A crossed-out price is handed to you. [Inference] So spotting it may not remove its pull.
- **Rewards can backfire.** In a study by Gneezy and Rustichini (2000), people paid a very small amount per correct test answer scored worse than people paid nothing, while larger payments did better than none. A tiny referral credit is therefore not guaranteed to produce more referrals.
- **Defaults vary.** A 2019 review by Jachimowicz and colleagues found sizeable average effects, with wide variation and some cases of no effect or backfiring. Likewise, the endowment effect you studied weakens or disappears for goods held only to be traded.

A teardown is also not a legal finding. Rules on late fees and pre-ticked extras differ between places.

---

### Exit Check (Unassisted Problem & Transfer)

Work both without looking back.

#### Unassisted problem

> [!question] SoundNest (invented music service)
>
| Individual | Duo | Family ("Best value") |
| --- | --- | --- |
| 1 account, $10.99 | 2 accounts, $14.99 | up to 6 accounts, $16.99 |
>
> Prices are monthly. The first month is free, and a "renew automatically" box is already ticked. Of every 100 subscribers, 55 choose Family. A colleague says, "Duo is a decoy, so Family's sales come from bias."
>
> 1. Is Duo dominated?
> 2. Build an inventory with at least three rows.
> 3. Give one counterfactual redesign with both predictions.
> 4. Judge the colleague's claim.

> [!check]- Answer & Why  
> **1. No.** Duo is $2 cheaper than Family. A two-person home saves $24 over twelve paid months, so Duo is the better buy for them. An option that merely looks poor per account is not dominated.
>
> **2. Sample inventory**
>
| Element | Mechanism | Ordinary explanation |
| --- | --- | --- |
| "Best value" | Implied recommendation | Larger homes really do pay least per user |
| Free first month | Zero-price effect | A trial lets people learn whether they like the service |
| Ticked renewal | Default | Satisfied users want uninterrupted music |
>
> A compromise effect would favor Duo, the middle option, so it is a poor explanation for Family's sales.
>
> **3. One good answer:** offer the first month at $0, $1 or $2 to randomly assigned visitors. A zero-price effect predicts a much bigger drop in sign-ups from $0 to $1 than from $1 to $2. Ordinary price sensitivity predicts no special cliff at zero. Keep everything else fixed, and also check who is still paying and listening later.
>
> **4. Not supported.** The 55 per 100 has no comparison condition. Many buyers may simply need three or more accounts.

#### Transfer: a cancellation screen

> [!question] A gym changes its "Cancel" flow  
> The new screen says, "You paid a $120 joining fee. Don't let it go to waste." It adds "Pause for $8 a month", pre-selected above "Cancel". Last month, 90 of every 100 members who clicked Cancel went on to cancel. This month, with the screen, 72 did.
>
> The manager says, "This proves sunk cost bias." Give the change in percentage points and percent, diagnose the claim, and design a better test.

> [!check]- Answer & Why  
> **Size:** cancellations fell 18 percentage points. As a percent change, $18 / 90 = 20\%$.
>
> **Why the claim fails:**
>
> - Three features changed together: the message, the pause option and its pre-selection.
> - Comparing two months is not random assignment. The season or the members may differ.
>
> **Inventory:** the fee message suggests sunk cost (and "waste" frames leaving as a loss). Pre-selection suggests a default. The ordinary explanation is that pausing truly helps someone injured or traveling.
>
> **Forward-looking comparison:** the $120 is gone whether the member stays or leaves. Only future cost and future use should matter.
>
> **Redesign:** randomly assign members to four screens, all offering pause:
>
|  | No pre-selection | Pause pre-selected |
| --- | --- | --- |
| No fee message | Version 1 | Version 2 |
| Fee message | Version 3 | Version 4 |
>
> Version 3 versus 1 isolates the message. Version 2 versus 1 isolates pre-selection. If only the pause option matters, all four should look about alike. To test the value of pause itself, add a fifth version with no pause or message.
>
> Three months later, check visits, payments and how many paused members never returned. Keeping someone from canceling is not the same as helping them.

---

### Retention Anchors

**Decision triggers**

- "This page works because of bias X" → ask what the ordinary explanation predicts.
- "This option is a decoy" → check that it is actually dominated.
- A before-and-after success story → look for bundled changes and missing random assignment.

**Invariants**

- Restate costs and benefits before diagnosing.
- One row per candidate, each with a rival.
- One changed feature per comparison.
- Both predictions written before seeing results.

**Common error traps**

- Treating a name as an explanation.
- Using a redesign where both explanations predict the same thing.
- Switching denominators between versions.
- Stopping at sign-ups and ignoring later outcomes.

**One line to keep:** *A named mechanism is a suspect; a redesign with a different prediction is how you question it.*
