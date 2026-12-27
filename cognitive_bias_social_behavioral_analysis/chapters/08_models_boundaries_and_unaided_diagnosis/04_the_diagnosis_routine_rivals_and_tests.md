## The Diagnosis Routine: Rivals and Tests

**[Unverified] This label covers the whole unit.** The cases and numbers are invented for teaching unless stated otherwise, and nothing here was checked against research sources. Explanations marked **[Inference]** are candidates to test, not known causes.

### Advance Organizer

**Goal.** You will be able to take a campaign, price display, group failure, or viral story you have never seen and diagnose it without hints.

**What you need first**

- **What versus why:** "40 people ordered" is what happened, while "they trusted the brand" is a proposed reason.
- **Fair comparisons:** to learn whether one thing matters, compare groups that differ in that thing only, ideally with people assigned by chance.
- **A name is not a shield:** knowing what a bias is called does not stop it from affecting you, so you use a fixed procedure.
- **Findings have limits:** a result found with one kind of person in one setting may be weaker or absent elsewhere.

**When to use this.** Use it when someone asks, "Why did people do that?" Consider three scenes:

| Scene | A quick label | Another possible reason |
| --- | --- | --- |
| Shoppers flock to a "$0 delivery" offer | "The pull of free!" | The total price really is lower |
| Nobody in a meeting objects to a bad plan | "Conformity!" | Nobody had the facts showing it was bad |
| A scary food story spreads and sales fall | "The vivid story did it!" | The store also ran out of stock |

In each row, the quick label might be right. The scene alone cannot tell you.

> [!question] Entry Prediction  
> A music app adds an expensive "Max" plan. The share of new users choosing the middle "Plus" plan rises from 30% to 55%. A coworker says, "Adding a third option made the middle one look good. Diagnosis done."
>
> What could go wrong if you stop here?

> [!check]- Answer & Why  
> The label *fits*, but fitting is not the same as being shown. Perhaps Plus gained offline listening in the same week, which is a plain reason to choose it. Perhaps the page now highlights Plus, which works as a recommendation.
>
> The rise is 25 percentage points, and several explanations could produce it. You need other explanations and a result that would come out differently depending on which is true.

### Conceptual Why + Worked Example

#### Why one fitting label is not enough

Picture a car that will not start. "Dead battery" fits, and so does "empty tank." You check something on which the two disagree, such as the fuel gauge.

Diagnosing behavior works in a similar way. The comparison breaks in one place: a gauge reads one car directly, while for behavior you usually compare *groups* of people, and small gaps can arise by chance.

#### Three new tools

**1. Mechanism families** are five groups of possible causes. You scan all five so that the first idea in your head does not win by default. This is the lesson of "only looking for yes": if you search only for support, you can usually find some.

| Family | Ask yourself | Examples you know |
| --- | --- | --- |
| Framing | How was the choice worded or laid out? | gain or loss wording, anchor, default, decoy, drip pricing |
| Memory | What was noticed, held, or recalled? | attention limits, working-memory overload, familiar claims feeling true |
| Judgment | What shortcut was used to estimate? | easily recalled examples, ignoring base rates |
| Social | What did other people seem to do or expect? | social proof, pressure to fit in, obeying authority |
| Incentive | What was rewarded, charged, or paid? | more effort for reward, payment weakening goodwill, gaming a score |

**2. The ordinary-reason check** asks whether a plain cause, needing no bias at all, could produce the behavior. Examples are a better product, a lower price, a new need, the season, or a broken web page.

**3. A discriminating prediction** is a result that one explanation expects and its rival does not. It has this form: "If A, changing this will move the number. If B, it will not."

> [!question] Checkpoint  
> Two explanations for higher sales are "the countdown timer" and "the holiday season." Which statement separates them?
>
> (a) Both say sales will be higher in December.  
> (b) During December, hide the timer from a randomly chosen half of visitors and compare.

> [!check]- Answer & Why  
> **(b).** Both halves share the season. A large drop without the timer is expected if the timer matters, but not if the season alone explains the sales. Statement (a) is something both explanations already agree on, so seeing it teaches you nothing about which is right.

#### The routine

```mermaid
flowchart TD
    A["Step 1: Record the behavior"] --> B["Step 2: Check ordinary reasons"]
    B --> C["Step 3: Scan five families and pick rivals"]
    C --> D["Step 4: Write predictions that differ"]
    D --> E["Step 5: Run or find a fair comparison"]
    E -->|One prediction matches| F["Keep it, for this setting"]
    E -->|Nothing matches| C
    E -->|No comparison possible| G["Report as unresolved"]
```

#### Worked example: the meal box

**Invented case.** Last month, 40 of 500 page visitors ordered a box of 8 meals. The page showed "$57 per box."

This month, January, 75 of 500 ordered. The page now shows "$6 per meal" and adds a $9 delivery fee only at checkout. A new banner says "Join 20,000 households."

**Step 1: Record the behavior.** Orders went from $40/500 = 8\%$ to $75/500 = 15\%$, a rise of 7 percentage points.  
*Why:* this states what happened, with its denominator, before any "why" slips in.

**Step 2: Check ordinary reasons.** Did the price drop? $8 \times 6 + 9 = 57$, so the total is the same. January cooking resolutions remain possible.  
*Why:* checking the arithmetic costs little and can remove an explanation early.

**Step 3: Pick rivals.**

- **[Inference]** Framing: *drip pricing* (part of the price appears late). Shoppers may start because $6 looks small, then finish despite the fee.
- **[Inference]** Social: *social proof* (following what others appear to do). The banner may suggest that ordering is a safe choice.

The memory, judgment, and incentive families show no clear trigger in this description. That does not prove they play no part.  
*Why:* each rival you keep should point to something visible in the case.

**Step 4: Write predictions that differ.** Randomly assign January visitors to three pages. B and C each change one thing from A.

| Page | Price display | Banner | If drip pricing | If social proof | If season alone |
| --- | --- | --- | --- | --- | --- |
| A | fee shown late | yes | high | high | high |
| B | total shown first | yes | **falls** | stays high | stays high |
| C | fee shown late | no | stays high | **falls** | stays high |

*Why:* each column has a different pattern, so the results can tell them apart.

**Step 5: Compare.** Suppose A gets 75 of 500 (15%), B gets 45 of 500 (9%), and C gets 72 of 500 (14.4%).

**[Inference]** This supports the late fee as a cause of higher orders. Removing it cost 6 points, while removing the banner cost only 0.6, a gap that could easily be chance. All three groups were in January, so season cannot explain why B differs from A.

This is one run on one page. Repeating it would make you more confident. A result showing that late fees raise orders also does not show that hiding fees is fair to customers or good for later trust.

### Faded Example

**Invented case: the silent training session.**

**Step 1 (done).** A trainer explains a 10-step closing procedure to 12 new staff and asks, "Any questions?" None of the 12 ask. One hour later, 9 of the 12 skip step 7.

**Step 2 (done).** The plain reasons "the handout was wrong" and "step 7 was never mentioned" were checked and ruled out.

> [!question] Your turn: Steps 3 and 4  
> Give two rivals from different families to explain the skipped step. Then name one comparison or measurement on which they disagree.

> [!check]- Answer & Why  
> **[Inference] Memory rival:** staff understood step 7 but lost it before the task, because 10 new steps are a lot to hold.
>
> **[Inference] Social rival:** staff never understood step 7, but each stayed silent because the others looked sure. This is *pluralistic ignorance* (each person is privately unsure and assumes the others are not).
>
> **Discriminating prediction:** give a private quiz right after the talk.
>
> - The memory rival expects most answers about step 7 to be **right** then, with failures later.
> - The social rival expects many to be **wrong** right away. A private note might also say, "I was unsure, but the others seemed to get it."
>
> *Why this works:* the two accounts disagree about what people knew *before* any time passed. A private answer also removes the need to look sure in front of others. Your rivals may differ. Check that each points to something in the case and that your test could come out against either one.

> [!question] Your turn: Step 5  
> In a new session of 12, a private quiz right after the talk shows 10 correct on step 7. One hour later, only 3 of those 12 perform it. What can you say, and how strongly?

> [!check]- Answer & Why  
> **[Inference]** The pattern favors the memory rival: most showed that they knew the step and later did not do it. It counts against "they never understood."
>
> Say it cautiously. There are only 12 people, and a task can be missed for other reasons, such as being rushed. A fair next test would randomly give some staff a checklist at the task. If forgetting is the problem, skips should fall.

### Boundary Conditions & Failure Modes

#### A surprising choice may not be a bias

**Invented case:** a shopper buys a small pack that costs more per item. This looks odd until you learn that she has no storage space and little cash this week. "Bias" is something to support with evidence, not the starting assumption.

#### Payment does not have one fixed effect

Paying people can raise effort, lower it, or move it toward whatever is counted. Paying per envelope stuffed might produce more envelopes and more errors.

**[Unverified]** A well-known study of Israeli daycare centers (Gneezy and Rustichini) reported that late pickups *increased* after a small fine was introduced. It is one setting, so it does not show that all fines backfire. Try a small comparison before relying on either guess.

#### Other ways the routine fails

| Failure | Warning sign | What to do |
| --- | --- | --- |
| Stopping at one label | "That's clearly anchoring." | Name a rival and an ordinary reason |
| Predictions agree | Every account says "sales rise" | Find a change that only one cares about |
| Before-and-after only | Several things changed at once | Treat them as confounds (mixed-up causes) |
| Borrowing a lab result | "A study showed it, so it applies here." | Check people, setting, stakes, and repeat studies |
| Feeling immune | "I know this bias, so I judged fairly." | Write what would count against you before looking |
| No test possible | A one-time past event | List rivals and report the question as open |

### Exit Check (Unassisted Problem & Transfer)

Write all five steps before opening either answer.

> [!question] Unassisted problem: the viral water story  
> **Invented case.** A post saying "This water brand made my whole family sick" is shared widely. At one store, daily sales of the brand fall from 200 bottles to 140. Diagnose it.

> [!check]- Answer & Why  
> **Behavior:** sales fell by 60 bottles a day, or 30%. We do not yet know whether fewer people bought it or each person bought less.
>
> **Ordinary reasons:** check for a real safety recall, empty shelves, or a rival brand's discount. A real recall would make avoiding the brand sensible.
>
> **[Inference] Judgment rival:** the vivid story comes to mind easily, so illness seems more likely than it is (*availability*).
>
> **[Inference] Social rival:** shoppers think others have stopped buying and follow them.
>
> **Discriminating prediction:** if the shelves, price, and safety records show nothing unusual, randomly vary a sign by day. Compare no sign with a *true* sign saying how many bottles shoppers here bought last week. The social rival predicts that sales recover somewhat with the sign, provided the number shows that many people still buy. The availability rival predicts little change, because the sick-family image is still easy to recall.
>
> **Limits:** a flat result would not prove availability. The sign might have gone unnoticed, or a third cause might be at work. Check that people saw it. One store also says little about other places.

> [!question] Transfer: the paid volunteers  
> **Invented case.** A student club offers $2 per shift for its food drive. At the same time, it replaces a short notice with a long web page that has the sign-up link at the bottom. Last term, 30 of 100 members signed up. This term, 18 of 100 did. Diagnose it.

> [!check]- Answer & Why  
> **Behavior:** sign-ups fell from 30% to 18%. That is 12 percentage points, or a 40% drop relative to the starting rate.
>
> **Ordinary reasons:** exam dates, shift times, or a broken link. Check these first.
>
> **[Inference] Incentive rival:** the small payment turns a favor into a poorly paid job (*crowding out*).
>
> **[Inference] Memory and attention rival:** members miss or lose the key information in the long page.
>
> **Discriminating prediction:** randomly assign members to three versions.
>
| Version | If payment is the cause | If the long page is the cause |
| --- | --- | --- |
| Long page with pay (current) | low | low |
| Long page without pay | **rises** | stays low |
| Short notice with pay | stays low | **rises** |
>
> If all three stay low, neither rival is supported as the explanation, so return to other causes. With about 33 members per version, modest gaps could be chance.
>
> *Why this counts as transfer:* there is no shopping and no product, yet the same moves apply. Record, check plain causes, set up rivals, and find where they disagree.

### Retention Anchors

**Decision triggers**

- When you hear yourself say "That's just [bias name]," ask, "What else would produce this?"
- When a choice surprises you, ask what the person might know or need that you do not.
- When two things changed at once, plan to vary them separately.

**Invariants (true every time you run the routine)**

1. Behavior comes before explanation.
2. An ordinary reason gets a fair hearing.
3. Rivals must make different predictions.
4. A supported answer applies first to the people and setting tested.

**Common traps:** treating a good fit as proof, treating every odd choice as bias, assuming payment always helps, and carrying a lab result anywhere.

**One-line recall:** *Record, ordinary reason, rivals, split them, test.*
