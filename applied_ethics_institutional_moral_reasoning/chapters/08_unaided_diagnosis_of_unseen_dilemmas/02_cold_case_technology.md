## Cold Case: Technology

### Advance Organizer

**Where you are.** Chapter 8 asks you to diagnose dilemmas you have never seen, without help. In ch08.it01 you built a **diagnostic routine**, a fixed order of questions that stops you jumping to a verdict.

**The problem this unit solves.** A phone app does something that feels "a bit off". Nobody lied, nobody was forced, and people keep using it. Is anything wrong? To answer, you need two new tools: telling **manipulation** from **persuasion**, and seeing how **engagement optimization** can push a product from one toward the other.

> [!question] Entry Prediction  
> A study app sends this message at 9 pm: *"Your 40-day streak dies at midnight."* (A **streak** is a count of days in a row.) The sentence is true. After the app adds it, more people open the app.
>
> Write down your prediction. Does the rise in opens show that users are better served? Name one extra fact you would want.

> [!check]- Answer & Why  
> Not by itself. An open is something the app can count. Learning is what the user came for. The two can move together or apart.
>
> Useful extra facts include whether people study more or only tap once, whether they chose to have streaks, and how they feel about the warning. A true sentence and a willing tap still leave open *how* the message got the tap.

---

### Concrete-to-Abstract Model

#### The case

Tallyleaf is a free flashcard app. It shows one advert each time it is opened. The team's yearly bonus depends on **daily opens**. The team honestly wants people to learn.

They run an **A/B test**: one group gets message A, a similar group gets message B, and the team compares the results.

- **A:** "You have 12 cards ready. Five minutes?"
- **B:** "Your 40-day streak dies at midnight. Don't lose it all." (with a crying cartoon bird)

Here is a typical evening after one month, with 1,000 users in each group.

| Measure | A | B |
| --- | --- | --- |
| Opened the app | 420 | 610 |
| Finished a full study session | 336 (80% of opens) | 244 (40% of opens) |

B gains $610 - 420 = 190$ opens and loses $336 - 244 = 92$ full sessions. The number that pays the company goes up while the thing users came for goes down.

#### New idea 1: engagement optimization

**Engagement optimization** means repeatedly changing a product to raise a measure of how much people use it (opens, minutes, days in a row), and keeping whatever raises it.

It uses a **proxy measure**. Opens stand in for "this app is useful to you". You met this danger in *The Hospital That Hit Every Target*: once a stand-in becomes the target, it can stop tracking what it stood for (**Goodhart's law**).

```mermaid
flowchart TD
    M["Company earns one advert per open"] --> T["Team is rewarded for daily opens"]
    T --> V["Team tries a new design"]
    V --> Q{"Did opens rise?"}
    Q -- Yes --> K["Keep the design"]
    Q -- No --> D["Drop it"]
    K --> V
    D --> V
    K --> R["Product drifts toward whatever pulls people back"]
    U["User's own goal: learn the material"] -. "not checked by the loop" .-> Q
```

Notice what the loop never asks: *why* did the person open the app? No one has to intend any harm. Good intentions sit in people's heads, while the keep-or-drop rule reads only the number.

#### New idea 2: manipulation versus persuasion

Both try to change what you do. They differ in the route.

- **Persuasion** works *through* your judgment. It gives you reasons or information that you can look at, weigh and reject.
- **Manipulation** works *around* your judgment. It leans on a weak spot, such as fear of loss, false hurry or tiredness, so that you act without properly weighing the matter.

<!-- tapestry-visual:start id=ch08.it02.v1 -->
![Two routes into a house end in the same phone tap: one passes a desk where reasons are weighed, the other bypasses the desk through a side hatch.](Attachments/ch08_it02_v1.jpg)
*The action can look identical. The diagnosis lies in the route.*
<!-- tapestry-visual:end id=ch08.it02.v1 -->

In the picture, the front door is a reason you can examine, and the side hatch is a pull that skips the examining. The analogy breaks in one place: real messages often use both doors at once. "Your streak dies at midnight" gives true information *and* presses on fear of loss.

Philosophers disagree about exactly where the line falls, so treat these three questions as evidence rather than proof.

1. **Route:** Is it offering a reason, or pressing on a weak spot?
2. **Say-it-aloud:** If the designer explained plainly how it works, would the user still welcome it?
3. **Whose goal:** Does it serve a goal the user holds, or mainly the company's number?

Questions 1 and 3 are separate. A sneaky trick can serve your own goal, and an honest sales pitch can serve only the seller.

#### The invariant

> For any design change, ask **what number it raises**, **by what route in the user's mind**, and **whether the user would endorse that route**.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: should Tallyleaf send message B to everyone?

**1. Separate facts from values.** The counts are factual claims. "Helpful reminder" and "guilt trip" are loaded words that smuggle in a verdict.  
*Why first:* if you accept the label, you have decided before looking.

**2. Name the decision-maker and options.** The product lead can send B to all, keep A, offer B only to people who switch it on, or send nothing.  
*Why:* a choice framed as "B or A" hides better options, including doing nothing.

**3. List stakeholders.** Users who like streaks, users who feel anxious about them, staff, advertisers, and future users who will inherit today's defaults.  
*Why:* "the user" is not one person with one wish.

**4. Follow the incentive.** Opens pay the company and the bonus. Learning and stress are not measured.  
*Why:* this predicts which way the design will drift if nobody steps in.

**5. Check the route.** B's sentence is true, but the company invented the streak and now warns you about losing it, with a crying bird added. Said aloud: "We press on your fear of losing our counter because it gets you to open." Many users would object. Some might say, "Yes please, I need the push."  
*Why:* a rule such as "never send false messages" would pass B. The rule does not settle the conflict.

**6. Read it through several lenses.**

| Lens | What it looks at | Reading of B as a default | What could change it |
| --- | --- | --- | --- |
| Consequentialism | Effects on everyone | Fewer full sessions plus unmeasured stress: worse | Long-run data showing B users learn more |
| Deontology | Rights; never using people merely as a means | Fear is used as a lever to produce advert views | The user asked for the warning |
| Virtue ethics | What a wise, honest teacher would do | Would encourage practice without stirring up dread | A gentle tone and a freely chosen goal |
| Contractualism | A principle no one could reasonably reject | A user can reasonably reject being pressured this way by default | Clear opt-in and easy switch-off |

**7. Find the crux.** Suppose everyone agrees on every number. One colleague says, "Users can turn notifications off, so it is their choice." Another says, "Turning it off does not make the pressure respectful." That is a **value disagreement** about what autonomy requires. More data will not fully remove it.

**8. Give a conditional verdict.** Do not send B by default. Offer streak warnings as opt-in, add a free way to pause a streak, and judge the team on completed sessions as well as opens. Put a named person outside the bonus scheme in charge of checking the effects.

*What would change my mind:* long-run evidence that B greatly improves learning, **and** informed users saying they want it.

**Moral remainder:** some people who would have benefited from the push will never switch it on. The verdict has a cost.

#### Faded example: you finish it

A budgeting app adds a prize wheel. Each daily visit gives one spin, with occasional random points. The company earns money from partner offers shown at each visit.

| Per 1,000 users | Before | After |
| --- | --- | --- |
| Visit daily | 300 | 520 |
| Added to savings this month | 180 | 180 |

Steps 1 to 4 are done for you:

1. **Facts:** visits rose and the number of savers did not. "Fun rewards" is a loaded phrase.
2. **Options:** keep the wheel, remove it, tie rewards to saving, or make it opt-in.
3. **Stakeholders:** users, including those in money trouble and those drawn to games of chance; staff; partner sellers.
4. **Incentive:** each extra visit shows more offers, which may tempt users to spend.

> [!question] Complete steps 5 to 8  
> Write the route check, readings from two lenses, the crux, and a conditional verdict. Also work out the change in daily visits.

> [!check]- Answer & Why  
> **Change:** $520 - 300 = 220$ more daily visitors per 1,000, with no change in the count of savers.
>
> **5. Route:** the pull is "maybe I'll win this time", which gives the user no reason about their money. Said aloud ("we add random prizes so you keep coming back to see offers"), many would not welcome it. It also serves the company's number more than the user's goal of saving.
>
> **6. Lenses:** *Consequentialism* weighs any enjoyment against time lost and extra spending; spending is not yet measured, so find out. *Care ethics* asks about users who are financially stretched and especially open to both the game and the offers. They depend on the app for help with exactly this weakness.
>
> **7. Crux:** is a small, freely accepted game harmless fun that adults may choose, or a way around their judgment inside a tool they trust with money?
>
> **8. Verdict:** remove the wheel as a default. Reward an act the user chose, such as reaching their own savings target. I would reconsider if informed users asked for the game and data showed no added spending or harm.
>
> **Why this reasoning works:** the flat savings row shows that the extra visits did not turn into the users' goal, at least this month. It does not by itself prove manipulation. The route check does that work.

#### Misconception repair: "They keep coming back voluntarily, so the design respects them"

Use **controlled case variation**: hold the usage number fixed and change one thing, the reason for returning.

|  | App X | App Y |
| --- | --- | --- |
| Still using it after 90 days | 700 of 1,000 | 700 of 1,000 |
| Why they return | Lessons help them reach their goal | Leaving erases their collection, shown with a countdown |
| Would they endorse the reason? | Plausibly yes | Plausibly no |

The usage figure is identical, so it **cannot tell the two designs apart**. "Voluntary" shows that nobody was forced. It does not show that the person's judgment was engaged, or that they would endorse what keeps them there.

The reverse shortcut also fails. Heavy use does not prove manipulation, because some products are used often simply because they help.

In *Same Camera, Two Residents* and *The Dial Is a Moral Choice*, you saw that one device or setting can affect people differently, and that choosing a setting assigns burdens. The same applies here: one warning may support a user who chose it and weigh on another who did not. Choosing the default decides who carries that burden.

---

### Exit Check (Production & Transfer)

Write your answers before opening either block. Try to recall the eight steps without scrolling up.

> [!question] 1. Explain the cause  
> How can a team that sincerely wants to help users still end up with a manipulative product? Give the chain of causes and one safeguard that breaks it.

> [!check]- Answer & Why  
> The company is paid for use, so the team is measured on use. It tests designs and keeps those that raise the measure. The test counts *that* people returned and ignores *why*. A design that presses on a weak spot can therefore win and stay, without anyone choosing to manipulate.
>
> A safeguard must change the loop: also measure the user's own goal, check the route before release, and give someone outside the bonus scheme the power to stop a design.
>
> "Hire kinder people" is not enough, because the keep-or-drop rule stays the same. Safeguards also have costs, such as slower releases and possibly less income.

> [!question] 2. Diagnose a new case  
> A delivery app is used by drivers. When a driver tries to stop for the night, a screen says: *"You're only $6 from $150 today. Keep going?"* The amounts are accurate. The $150 goal was set by the app, not the driver. The company takes a share of every delivery.
>
> In a test of 1,000 drivers planning to stop, 200 carry on without the screen and 320 carry on with it. Each driver who carries on works about 1.5 more hours.
>
> Diagnose the case: the measure and what it pulls against, the route, two lenses, the crux, and a conditional verdict. Calculate the extra driver-hours.

> [!check]- Answer & Why  
> **Arithmetic:** $320 - 200 = 120$ more drivers continue. $120 \times 1.5 = 180$ extra driver-hours.
>
> **Measure and tension:** deliveries or hours online raise company income. That pulls against the driver's own decision to stop.
>
> **Route:** the screen gives true information, but builds "almost there" pressure around a goal the driver never chose, at a moment of likely tiredness. It appears to work around a decision already made. Test this by asking drivers whether they welcome it once its purpose is stated plainly.
>
> **Stakeholders often missed:** the driver's household and other people on the road, who may face the risk of tired driving.
>
> **Lenses:** *Consequentialism* weighs extra pay and faster deliveries against fatigue and crash risk, which the test did not measure. *Deontology* asks whether drivers are being used merely as a means to more deliveries. A rule against false statements would not catch this.
>
> **Crux:** is showing an accurate gap to an app-made goal fair information to an adult, or pressure that undercuts a choice already made?
>
> **Conditional verdict:** turn the screen off by default. Let drivers set their own goal and stopping time, and respect the stop. I would reconsider the opt-in design if it led to unsafe hours. I would reconsider rejecting the default if informed drivers clearly preferred it and fatigue data showed no added risk.
>
> Your verdict may differ. A strong answer separates route from outcome, names what is unmeasured, and states what would change it.

---

### Retention Anchors

**Core primitives**

- **Persuasion:** changes action through judgment, using reasons you can examine.
- **Manipulation:** changes action around judgment, by pressing on a weak spot.
- **Engagement optimization:** keeping whatever design raises a measure of use.

**Causal edges**

- Paid for use → measured on use → designs selected for pull → the user's own goal can be left behind.
- No check on *why* people return → good intentions do not stop the drift.

**Boundary conditions**

- A true message can still press on a weak spot.
- Voluntary or continued use does not prove respect, and heavy use does not prove manipulation.
- Freely chosen, easily reversed prompts are much easier to defend than imposed defaults, though opt-in does not excuse everything.
- Shared facts may still leave a value disagreement.

**One line to carry:** *What number rises, by what route, and would the user sign off on that route?*
