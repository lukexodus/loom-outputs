## Your Turn: Grade a Network-Effect Pitch

### Advance Organizer

**Goal.** You will take a pitch (a company's short argument for why it will succeed) that you have never seen. You will rate its network on strength, reach, multi-homing and bypass risk. Then you will name the one change that would break it.

**When to use this.** Use it when a company claims that its users make it hard to beat. It fits marketplaces (platforms where two groups, such as buyers and sellers, find each other and trade) especially well.

**Start with the contrasts.** In each pair, ask what the winner had that the other did not.

| Pair | One side of the contrast | The other side | What separates them |
| --- | --- | --- | --- |
| Two marketplaces | **Airbnb** connects travellers and hosts across many countries, and has reported annual profits since 2022. | **Homejoy** connected households with home cleaners and closed in 2015. | A traveller often wants a new place each trip. A household often wants the same cleaner every week, so the two can arrange it themselves. |
| Two kinds of user growth | A **messaging app** becomes more useful to you when your friends join. | **Blue Apron**, a meal kit sold direct to households, grew to about a million customers, then shrank and was sold in 2023 for a small fraction of its earlier stock-market value. | Another meal-kit subscriber does nothing to improve your dinner. |
| Leader and challenger | **eBay** entered China by buying the early leader, EachNet. | **Taobao** arrived later, overtook it, and eBay retreated in 2006. | A head start and an existing network did not stop users from moving to a free, locally suited rival. |

Homejoy had several problems, including lawsuits over how it classified its cleaners. `[Inference]` Customers and cleaners dealing directly was one weakness among them, not the whole story.

**What you need from earlier units**

- **Benefit-and-barrier test:** a moat needs a benefit (you can charge more or spend less) and a barrier (something stops rivals from copying that benefit away).
- **eBay and Taobao:** a large network can lose when users are free to try a rival that serves them better.
- **Shapes of network value:** the gain can run within one group or across two groups, can be local or global, and can level off.
- **Leaky networks:** when drivers run two ride apps on one dashboard, neither app holds them firmly.

> [!question] Entry Prediction  
> Two companies each grew from 50,000 to 400,000 users in one year.
>
> - **SnackCrate** mails a monthly snack box to subscribers.
> - **ShelfSwap** lets students buy and sell used textbooks to each other.
>
> An analyst says, "Both grew eightfold, so both have network effects." Where does this reasoning fail?

> [!check]- Answer & Why  
> Growth is a count of users. A network effect is a claim about **value**: at the same price and with the same features, an existing user is better off because others joined.
>
> SnackCrate fails that test. Your box is no better because a stranger subscribed. It may enjoy lower costs from buying in bulk, but that is economies of scale, a different thing.
>
> ShelfSwap can pass it, because more sellers make it likelier that you find your book. Even here the growth figure is not proof. You would want evidence that searches end in a purchase more often as sellers increase.

---

### Conceptual Why + Worked Example

#### Why one question is not enough

"Is there a network effect?" only tests for a **benefit**. Users get more value, so the platform may be able to charge for it.

You still have to test the **barrier**. An entrant starts with an empty platform (the cold-start problem), which protects the leader. That protection leaks if users can stay on the leader *and* try the entrant, or if they can meet once and then skip the platform altogether.

#### The new tool: a network defensibility scorecard

A **network defensibility scorecard** is a gate question followed by four rated rows.

**Gate:** At the same price, does an extra user make the service better for other users? If not, stop.

| Row | Ask | Ratings |
| --- | --- | --- |
| **1. Strength** | Does adding users keep raising value? | **Holds:** keeps rising over a long range. **Shaky:** levels off early (saturation), or crowding cancels the gain. |
| **2. Reach** | How far away can a new user be and still help you? | **Wide:** across cities or countries. **Local:** only nearby, so a rival can attack one area at a time. |
| **3. Multi-homing** | Can users cheaply use two platforms at once? | **Holds:** neither side can. **Shaky:** one side can. **Fails:** both can. |
| **4. Bypass** (disintermediation) | After the first match, can the two sides deal directly? | **Holds:** little reason to, or real protection would be lost. **Shaky:** some can. **Fails:** the same pair trades repeatedly and leaving is easy. |

**Verdict.** Do not average the rows. One bad leak can drain a strong network.

```mermaid
flowchart TD
    A["Name both sides and who helps whom"] --> B{"Gate: does an extra user add value for others?"}
    B -- "No" --> X["Stop: no network effect shown. Test other moats."]
    B -- "Yes" --> C["Rate strength, reach, multi-homing, bypass"]
    C --> D{"Does multi-homing or bypass fail?"}
    D -- "Yes" --> L["Leaky. Also Weak if strength is shaky."]
    D -- "No" --> E{"Does strength hold?"}
    E -- "No" --> W["Weak"]
    E -- "Yes" --> S["Strong, or Strong but exposed if row 3 or 4 is shaky"]
    L --> K["Say who keeps the value, then write the kill condition"]
    W --> K
    S --> K
```

Reach does not change the label. It tells you how much territory the label covers.

#### The second new tool: a kill condition

A **kill condition** is the single observable change that would most plausibly break the company's ability to keep earning from its network. Write it in this form:

> If **[who]** can **[do what]** at **[what cost]**, then **[which row]** gets worse and **[what happens to the money]**. Watch **[a measurable signal]**.

It is a falsifiable claim: later evidence can show whether the change happened and whether the damage followed.

#### Worked example: LinguaLink (an invented pitch)

> "LinguaLink matches language learners with tutors worldwide for live video lessons. Users grew fourfold last year. We keep 25% of every lesson. We were first, and our tutors are the best rated. Our network effect makes us unbeatable."

**Step 0. Name the sides.** Learners and tutors. *Why:* you cannot test who helps whom until you know who "whom" is.

**Step 1. Gate.** More tutors give learners more languages and time slots. More learners help tutors fill their week. **Passes.** *Why:* the fourfold growth played no part in this answer. The link between the two sides did.

**Step 2. Strength: Holds.** `[Inference]` Rare languages and odd hours keep benefiting from more tutors, although popular ones will level off sooner. *Why:* saturation can differ across parts of one platform.

**Step 3. Reach: Wide.** Lessons are online, so a tutor in Peru can help a learner in Japan. *Why:* a rival cannot win the market just by winning one city.

**Step 4. Multi-homing: Fails.** A tutor can post a profile on several sites, and a learner can browse several. *Why:* the entrant no longer needs anyone to leave LinguaLink, only to *also* join.

**Step 5. Bypass: Fails.** Suppose a lesson costs $20. The fee is

$$
0.25 \times 20 = 5
$$

or $5 per lesson. Over 40 weekly lessons, the pair gives up

$$
5 \times 40 = 200
$$

or $200. A free video call and a payment app could replace the platform. *Why the sum matters:* it measures the reward for leaving. The tutor and learner can split it, so both can gain.

**Step 6. Verdict: Leaky.** The network is real and wide, but value can escape through rows 3 and 4.

**Step 7. Who keeps the value?** The platform can earn from the first match, where it helps a stranger find a tutor. `[Inference]` On later lessons, much of the value is likely to go to tutors and learners. A rival charging a small one-time finder's fee could attack the 25% directly.

**Step 8. Kill condition.** If tutors can offer learners a safe, simple way to book and pay directly for less than the $5 fee, bypass becomes routine and repeat-lesson income collapses. Watch the share of matched pairs still booking through LinguaLink after three months.

**What about the other claims?**

- **"We were first."** A head start helps only if it turns into something a later rival cannot easily get. Here both sides can try the later rival at little cost.
- **"Best rated tutors."** Good screening is valuable, but rivals can imitate it, and these tutors can leave. Running the service well (operational effectiveness) is not the same as a strategic difference. A better tutor may even be *more* worth bypassing the platform to keep.

---

### Faded Example

> "**QuickPlate** delivers restaurant meals in one city. More restaurants attract diners, and more diners attract restaurants. Orders doubled this year. We charge restaurants 25% per order. Rival apps operate in the same city."

Extra facts: diners keep several delivery apps on their phones. Restaurants can accept orders from several apps. Some diners phone a restaurant and collect the food themselves, but most want delivery, and most of these restaurants have no drivers.

The first part is done for you.

| Step | Rating | Reason |
| --- | --- | --- |
| Gate | Passes | Each side gains from more of the other. |
| Strength | Shaky | Once diners have enough good choices nearby, one more restaurant adds little. |
| Reach | Local | A restaurant in another city does not help you order dinner. |
| Multi-homing | **?** | **?** |
| Bypass | **?** | **?** |
| Verdict | **?** | **?** |

> [!question] Fill the missing steps
>
> 1. Rate multi-homing and give the reason.
> 2. Rate bypass and give the reason.
> 3. State the verdict.
> 4. Write one kill condition.

> [!check]- Answer & Why
>
> 1. **Multi-homing: Fails.** Both diners and restaurants can use several apps at low cost. A rival does not have to win anyone away completely.
> 2. **Bypass: Shaky.** Pickup orders can go direct, but delivery still needs a driver. The platform does real work on every delivery order, not only on the first match.
> 3. **Verdict: Weak and Leaky, within one city.** "Weak" comes from the early levelling off. "Leaky" comes from cheap multi-homing.
> 4. **Sample kill condition:** If a rival can sign up this city's popular restaurants at a much lower fee, while matching delivery times, restaurants will steer diners there and QuickPlate must cut its 25% or lose orders. Watch the share of QuickPlate's popular restaurants also listed with the rival, and QuickPlate's orders per restaurant.
>
> **Why the doubled orders do not rescue it:** more orders can lower the cost of each delivery when drop-offs are closer together (local density advantage). That is worth checking, but it is a cost advantage to test separately. It does not stop anyone from installing a second app.

---

### Boundary Conditions & Failure Modes

| Situation | How the procedure can mislead | What to do |
| --- | --- | --- |
| The gate fails | You conclude the company has no moat at all. | Test scale, switching costs, brand and other sources separately. |
| The two sides behave differently | One rating hides the difference. | Write down each side's behaviour. If only one side multi-homes, rate it Shaky. |
| More users make things worse | Spam, congestion or too many sellers reverse the gain (negative network effect). | Rate strength Shaky, or fail the gate if the net effect is not positive. |
| The verdict is Leaky | You predict certain failure. | Leaky means the network alone protects little. Other advantages may still support profit. Uber faced multi-homing for years and still reported an operating profit for 2023. |
| The rules or technology change | Yesterday's rating is treated as permanent. | Rescore, starting with the row named in your kill condition. |
| Evidence is thin | A rating looks more exact than it is. | State what you assumed and what data would change it. |

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: Score a new pitch  
> "**LensLoop** is a marketplace for used camera equipment, shipped nationwide. Users grew from 20,000 to 90,000. We keep 10% of each sale. We hold the buyer's payment until the item arrives as described."
>
> Extra facts: buyers often hunt for rare lenses. Buyers freely browse other sites. Most sellers list only on LensLoop, because listing a one-off item on several sites takes extra work and risks selling it twice. A buyer and seller rarely trade with each other again.
>
> Run the scorecard, give a verdict, and write one kill condition. Then say how much the growth figure proves.

> [!check]- Answer & Why
>
> - **Gate: passes.** More sellers make a rare lens easier to find, and more buyers make a sale likelier.
> - **Strength: Holds.** With rare items, extra sellers keep mattering for longer.
> - **Reach: Wide**, nationwide, since goods are shipped.
> - **Multi-homing: Shaky.** Buyers can use many sites, but most sellers do not.
> - **Bypass: Holds.** The pair rarely trades again. On a $400 lens, going direct saves $0.10 \times 400 = 40$, or $40, but gives up payment protection on a $400 purchase.
> - **Verdict: Strong but exposed.**
> - **Kill condition:** If sellers can use a free tool that posts one listing to every rival site and removes it everywhere once sold, multi-homing fails. The network becomes Leaky and the 10% fee comes under pressure. Watch the share of LensLoop listings that also appear elsewhere.
> - **Growth:** by itself it proves nothing about a network effect. The case for one rests on buyers finding items because sellers are there.
>
> **Why multi-homing is the target:** it is the row already partly weakened. Making bypass attractive would require replacing trust between strangers on each new trade.

> [!question] Problem 2: Transfer to an industry shakeup  
> A group-chat app is used by millions of amateur sports clubs. Today, people join it because their teammates are there. A new rule requires all chat apps to exchange messages with one another, free and with the same features.
>
> What happens to the network effect and to the company's moat? Where does the value tend to go?

> [!check]- Answer & Why  
> The network effect **still exists**: each reachable person makes messaging more useful. But it now belongs to the whole connected system, not to this one company.
>
> The barrier is largely gone. A new app can reach teammates on day one, so it faces much less of a cold-start problem. Users do not even need to multi-home.
>
> `[Inference]` More of the value should go to users. Apps must now compete on price and features, which rivals can often imitate, pushing profit toward the cost of capital. A company could still be protected by something else, such as switching costs from years of stored club records, but you would have to test that separately.
>
> **Why this matters:** a network can create large total value while one firm captures little of it.

---

### Retention Anchors

**Decision triggers**

- A pitch says "network effect": run the gate before looking at growth.
- A pitch shows a rising user count: ask who is better off because those users joined.
- A platform charges on every repeat trade: calculate what a pair saves by going direct.
- Users can run two apps: ask what an entrant still needs them to give up.

**Invariants**

- User growth and a network effect are different things.
- A benefit without a barrier is not a moat.
- Wide reach does not fix a leak.
- A verdict is incomplete without a kill condition.

**Common error traps**

| Trap | Correction |
| --- | --- |
| "Users are rising, so there is a network effect." | Show that added users raise value for others. |
| "There is a network effect, so it is defensible." | Check strength, reach, multi-homing and bypass. |
| "We run the service better." | Ask what stops rivals from copying it. |
| "We got there first." | Ask what the head start created that a follower cannot easily get. |
| "Anything could kill this business." | Name one change, the row it hits and the signal to watch. |
