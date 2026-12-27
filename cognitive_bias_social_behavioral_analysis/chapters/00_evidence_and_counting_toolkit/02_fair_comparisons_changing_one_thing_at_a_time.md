## Fair Comparisons: Changing One Thing at a Time

### Advance Organizer

**Refresher:** Unit 1 separated *observed behavior* (what people did) from a *candidate mechanism* (a proposed reason why) and *rival explanations* (other reasons that fit the same facts).

| Where you are | The question it answers |
| --- | --- |
| Unit 1 | What did people do, and what might explain it? |
| **This unit** | **Did this particular change make the difference?** |
| Next unit | How do we compare counts fairly when groups differ in size? |

Shops, apps and campaigns constantly claim credit: "We added the sign and sales went up." This unit gives you a way to test that claim. Every later claim in this course, such as "this price tag changes what people buy" or "seeing others do it makes people join in", depends on that test.

> [!question] Entry Prediction  
> A juice stall sold **120 cups** of mango juice last week. On Monday it put up a sign saying "Fresh Mango Week!" This week it sold **180 cups**.
>
> Did the sign cause the extra 60 cups? Choose **yes**, **no**, or **can't tell**, and write one reason.

> [!check]- Answer & Why  
> **Can't tell.** The sign may have caused all 60, some of them, or none. A hot spell, a payday, or a nearby school reopening could also raise sales. The two numbers show *that* sales differed, not *what made* them differ.
>
> "No" also goes too far, because nothing here shows the sign failed.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: two weeks at the stall

Suppose you learn that the second week was also much hotter.

|  | Week 1 | Week 2 |
| --- | --- | --- |
| Sign | No | **Yes** |
| Weather | Mild | **Hot** |
| Price and recipe | Same | Same |
| Cups sold | 120 | 180 |

Two things that could affect sales changed together. The extra 60 cups arrive with no label saying which one produced them.

#### Representational: splitting the difference

As a simplified picture:

$$
\text{difference you see} = \text{part due to the sign} + \text{part due to everything else}
$$

Many different stories produce the same 60:

| Sign's part | Heat's part | What the stall sees |
| --- | --- | --- |
| +60 | 0 | +60 |
| 0 | +60 | +60 |
| +20 | +40 | +60 |
| −15 (the sign puts people off) | +75 | +60 |

The last row matters. A change can be *harmful* and still be followed by a rise.

#### A better comparison: the ordering screen

The stall now has a self-order screen. Over the same days, the next 200 customers each get one of two screens. The computer deals the versions from a shuffled stack of 100 "banner" cards and 100 "no banner" cards.

|  | No banner | Banner |
| --- | --- | --- |
| Customers | 100 | 100 |
| Days and weather | Same mix of days | Same mix of days |
| Who decided the version | Shuffled cards | Shuffled cards |
| Mango juice orders | 30 | 46 |

Both groups pass through the same heat, paydays and school schedule. The shuffle gives no group a built-in advantage. The banner is now a believable source of the 16 extra orders.

#### Abstract: the invariant rule

Three terms name what you just saw:

- **Comparison condition:** the version you compare against, showing what happens without the change (or with a different change). Here it is the no-banner screen.
- **Confound:** something *else* that differs between the versions **and** could itself affect the result. Heat was a confound in the two-week comparison.
- **Random assignment:** a shuffle, coin flip or similar procedure decides which version each customer (or day, or room) gets.

> **Rule:** Credit a difference to a change only when the versions differ in that change and in nothing else that tilts the result.

Ask three questions, in order:

1. **Compared with what?**
2. **What else differed?**
3. **Who or what decided which got which?**

#### Worked example: the bakery sign

A manager puts a "Baked this morning" sign in Branch A, beside a train station. Branch B, on a quiet street, gets no sign. In one day A sells 90 loaves and B sells 60.

| Step | Reasoning | Why this step matters |
| --- | --- | --- |
| 1. State what happened | A sold 30 more loaves than B. | This keeps the fact separate from the explanation. |
| 2. Compared with what? | Branch B is the comparison condition. | Without it, there is nothing to hold 90 against. |
| 3. What else differed? | Station versus quiet street. More people probably pass A. | Foot traffic can raise sales with no sign at all, so location is a confound. |
| 4. Who decided? | The manager chose the branches. | A choice can favor the branch expected to do well. |
| 5. Verdict | The sign **cannot yet be credited**. | Sign and location arrived as a package. |
| 6. Repair | In the same branch, draw a shuffled "sign" or "no sign" card each morning, over many weeks. | Location is now shared, and no one picks the days that get the sign. |

#### Faded example: your turn

> [!question] Faded Example  
> A café shows a "Staff favorite" card beside its muffins on Saturday and Sunday, and removes it on Monday and Tuesday. It sells 70 muffins over the weekend and 40 over the two weekdays.
>
> Steps 1 and 2 are done: the café sold 30 more muffins on the card days, and Monday and Tuesday form the comparison condition.
>
> Complete steps 3 to 6: what else differed, who decided, your verdict, and a repair.

> [!check]- Answer & Why
>
> - **What else differed:** weekend versus weekday. Weekends may bring more visitors, longer visits or more treat-buying, so day type is a confound.
> - **Who decided:** the calendar and the café's plan, not a shuffle.
> - **Verdict:** the card cannot be credited. It may help, but these numbers cannot separate it from the weekend.
> - **Repair:** prepare equal numbers of "card" and "no card" slips, shuffle them, and draw one each morning for many weeks. The weekend then has no built-in link to the card.

---

### First-Principles Mechanism & Misconceptions

#### Why you need a comparison condition

What you want to know is what *these same customers on this same day* would have done without the sign. You can never observe that, because the day happens only once. A comparison condition is a **stand-in** for that missing version. The closer the stand-in matches in everything except the change, the more you can learn from the gap.

#### Why a shuffle works

Customers differ in ways you cannot see: thirst, taste, hurry, money in their pocket. If any of these can influence who sees the sign, it can create a gap by itself. A shuffled card knows nothing about the customer, so it cuts that link.

```mermaid
flowchart TB
  subgraph A["Shoppers sort themselves"]
    F1["Already likes mango"] --> S1["Stops to read the sign"]
    F1 --> B1["Buys mango juice"]
    S1 -. "effect unclear" .-> B1
  end
  subgraph C["Shuffled cards sort shoppers"]
    K["Shuffled card"] --> S2["Is shown the sign or not"]
    F2["Already likes mango"] --> B2["Buys mango juice"]
    S2 -. "effect can be tested" .-> B2
  end
```

In the top picture, mango lovers may both notice the sign and buy more. In the bottom picture, liking mango still affects buying, but it no longer affects who is shown the sign.

#### Where the protection stops

- **Luck remains.** A shuffle removes any built-in tilt, but it does not promise identical groups. A later unit shows how to judge whether a gap could be luck.
- **Later differences can sneak in.** If staff also push juice harder to customers who saw the banner, staff behavior is a new confound.
- **The result has a home.** It speaks most directly about the customers, place and time tested. Another town or product needs its own evidence.
- **"What" is not "why".** A fair comparison can show that the banner changed orders without showing whether it reminded, informed or hurried people.

#### Misconception 1: "Sales rose after the campaign, so the campaign worked"

> [!question] Predict  
> An umbrella shop starts a poster campaign, and monthly sales go from 30 to 90. A similar shop across town runs no campaign over the same months. What would you need to see there to conclude that the posters added nothing?

> [!check]- Answer & Why  
> A similar rise, such as 30 to 90, perhaps because the rainy season began. It would show that the increase happens without posters. The two shops were not randomly assigned, so this is not the final word, but "it rose afterward" no longer supports the claim.

**Refute:** "After" describes timing. Many other things also change with time.

**Repair:** Ask what happened over the *same period* without the campaign. This also protects good campaigns. If your shop slips from 100 to 90 while a matching shop drops from 100 to 70, your campaign may have prevented part of a fall.

#### Misconception 2: "Random means I pick without any particular plan"

> [!question] Predict  
> A helper hands out two flyers, giving each passer-by "whichever one, at random, as I feel like it". Is this random assignment?

> [!check]- Answer & Why  
> **No.** This is haphazard: it follows whim or convenience. Without meaning to, the helper might give flyer A to people who smile and flyer B to people who rush past. Friendliness or hurry is then tied to the flyer.

| Haphazard or patterned | Randomly assigned |
| --- | --- |
| "I just grab one" | A coin flip fixes the flyer |
| Morning gets A, evening gets B | Shuffled cards fix each person's flyer |
| Shoppers pick their own version | The computer deals the version |

**Repair:** Use a procedure that neither the helper nor the shopper can steer, and follow its result. Random assignment decides *which version someone gets*. It does not decide who walks into the study.

#### Misconception 3: "Once I can name the trap, I am safe from it"

> [!question] Predict  
> You know the word "confound". Does that let you read the sign's true effect from the juice stall's two-week numbers?

> [!check]- Answer & Why  
> **No.** The word helps you spot the problem, but the sign and the heat are still mixed in the data. Only better evidence, such as a fair comparison, can separate them. The same applies to the names of thinking errors you will meet later: knowing a label is not a check you have actually run.

---

### Contrasting Cases

| Case | What was compared | What it supports | Limit |
| --- | --- | --- | --- |
| **Hotel towels** (Goldstein and colleagues, 2008) | Rooms were randomly given a sign saying most guests reuse towels, or a sign asking guests to help the environment. | In that US hotel, the "most guests" sign led to more reuse. | It compares two signs, so it does not show how either compares with no sign. |
| **Day-care late fee** (Gneezy and Rustichini, 2000) | Some centres in Israel introduced a fee for late pickup, and others did not. | Late pickups *rose* where the fee was introduced, and stayed higher after it was removed. | This is evidence about that fee in those centres. |
| **Non-example: the viral sticker** | A shop adds "Everyone's buying it!" stickers and cuts the price the same day. Sales go from 40 to 75. | The package of changes *may* have helped. | There is no comparison over the same period, and sticker and price changed together. |

**Boundary lesson from the towels:** later studies in German hotels (Bohner and Schlüter, 2014) did not find the same advantage for the "other guests" message. A finding from one setting is not automatically a law everywhere.

**Incentive lesson from the day care:** attaching money to a behavior does not guarantee it moves the way you intended. Do not assume that a fee, bonus or reward works. Compare. One *candidate mechanism* is that parents began to treat lateness as a service they could buy, but the change in pickups alone does not prove that reason.

---

### Exit Check (Unassisted Production)

Answer each before opening its explanation.

> [!question] 1. Mechanism recall  
> In your own words, why does random assignment help you credit a sign with a difference in sales?

> [!check]- Answer & Why  
> A good answer contains this link: the random procedure is unconnected to customers' tastes, mood or plans, so those things cannot steer who sees which sign. That removes a built-in reason for the groups to differ, leaving the sign as a believable cause. It does not guarantee identical groups or show *why* the sign worked.

> [!question] 2. Discrimination  
> Which setup gives the best grounds for crediting a **sign** with a sales difference?
>
> - **A.** Shuffled cards decide which of 200 online visitors see the sign, 100 each way. Everything else is identical.
> - **B.** Shuffled cards decide which visitors see the sign, but the sign version also offers free delivery.
> - **C.** The first 100 visitors see the sign, and the next 100 do not.

> [!check]- Answer & Why  
> **A.** It has a comparison condition, random assignment and only one intended difference.
>
> **B** can support a claim about *sign plus free delivery* as a package, but not the sign alone. Shuffling does not split two changes that always travel together.
>
> **C** ties the version to arrival time. Early and later visitors may differ.

> [!question] 3. Novel transfer  
> A phone-case seller adds a "Selling fast!" banner. The same week, a popular video features the case. Weekly sales go from 200 to 500. A friend says, "The banner more than doubled our sales."
>
> Judge the claim, name what else could explain the rise, and design a fair test.

> [!check]- Answer & Why  
> **Judgment:** not supported. The banner may have contributed, but the numbers cannot show how much.
>
> **What else:** the video is a clear confound. A holiday, price change or new advertising could be others if they happened then.
>
> **Fair test:** over the same period, have the website randomly show each visitor the page with or without the banner, in equal numbers. Keep price, photos and delivery the same, and count purchases in each group. Both groups then include people arriving during the video's popularity.
>
> **Limit:** the result would describe visitors during that period. Visitors sent by a video may respond differently from usual shoppers.

> [!question] 4. Spiral link: what versus why  
> Shuffled cards assign 200 shoppers to see a product with or without an "Only 2 left" tag, 100 each. With the tag, 45 buy. Without it, 30 buy.
>
> Give the observed behavior, a candidate mechanism, a rival explanation for *why*, and what the comparison can support.

> [!check]- Answer & Why
>
> - **Observed behavior:** 45 tagged shoppers bought, compared with 30 untagged shoppers.
> - **Candidate mechanism:** shoppers felt they had to act before the item ran out.
> - **Rival explanation:** shoppers took low stock as a sign that the product is popular, and so probably good.
> - **What it supports:** the tag is a believable cause of the gap in this setting, leaving luck to be checked later. It does not choose between the two reasons. That needs a further comparison designed so the reasons predict different behavior.

---

### Retention Anchors

**Lean primitives**

- **Comparison condition:** what you hold the change against.
- **Confound:** another difference that could move the result.
- **Random assignment:** a shuffle or coin flip decides who gets which version.

**Causal edges**

- Change and confound move together → their effects are mixed.
- Random assignment → customer traits cannot steer which version they get.
- One intended difference plus a fair comparison → stronger grounds for credit.
- Credit for *what changed behavior* → still leaves open *why*.

**Refuted misconceptions**

- "It rose afterward, so we caused it." Ask what happens without the change.
- "Random means haphazard." Random assignment follows a procedure no one steers.
- "Naming the trap protects me." Run the check.
- "Rewards and fees always work as intended." Test them.
- "Found once means true everywhere." Keep the setting attached to the result.

**Your three questions:** Compared with what? What else differed? Who or what decided which got which?
