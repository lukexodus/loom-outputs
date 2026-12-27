## The Richer Story That Cannot Be Likelier

### Advance Organizer

You are learning how people judge "how likely?" using shortcuts. **Refresher:** in *It Looks the Part*, a description that resembled a group pulled judgment toward that group, even when the group was rare. That was **base-rate neglect**, which means overlooking how common something is to begin with.

This unit covers a related trap. A story gains detail, starts to *sound* more convincing, and can only stay as likely or become *less* likely. You will meet it in sales pitches, team forecasts and viral posts. Your tool for catching it is counting.

> [!question] Entry Prediction  
> Rosa is 29. She studied environmental science, carries a reusable bottle and spends weekends at river cleanups.
>
> Which is **more likely**?
>
> - **A.** Rosa works at a bank.
> - **B.** Rosa works at a bank and volunteers for an environmental group.
>
> Choose one, and write down what made you choose it.

> [!check]- Answer & Why  
> **A is at least as likely as B.** Everyone who fits B also fits A, because B *is* working at a bank, plus something more.
>
> If B pulled at you, notice why: it sounds like Rosa, while A alone does not. "Which sounds like her?" and "Which is more likely?" are different questions.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Concrete people

Picture 100 women who fit Rosa's description. These numbers are invented for illustration.

- 5 of them work at a bank.
- 4 of those 5 volunteer for an environmental group.
- 70 of the other 95 also volunteer.

Point to the women who **work at a bank**: there are 5. Now point to those who **work at a bank and volunteer**: there are 4, and all of them are among the 5 you already pointed to.

#### Step 2: The same people as a tree and a table

```mermaid
flowchart TD
    All["100 women like Rosa"] --> Bank["5 work at a bank"]
    All --> NotBank["95 do not work at a bank"]
    Bank --> Both["4 bank AND volunteer"]
    Bank --> BankOnly["1 bank, no volunteering"]
    NotBank --> VolOnly["70 volunteer"]
    NotBank --> Neither["25 do not volunteer"]
```

|  | Volunteers | Does not volunteer | Total |
| --- | --- | --- | --- |
| **Works at a bank** | 4 | 1 | **5** |
| **Does not work at a bank** | 70 | 25 | 95 |
| **Total** | **74** | 26 | 100 |

Volunteering is very common here (74 of 100). Even so, "bank **and** volunteer" (4) cannot beat "bank" (5). The common trait does not lift the rare one.

Watch the denominator. "4 of the 5 bank workers volunteer" is 80%. "4 of all 100 women work at a bank and volunteer" is 4%. Only the 4% answers the question about having both.

#### Step 3: The abstract rule

A claim joining two things with "and" is called a **conjunction**. Write $P(A)$ for "the probability of A," meaning its long-run share.

The **conjunction rule** says that having both can never be more probable than having either one:

$$
P(A \text{ and } B) \le P(A) \qquad P(A \text{ and } B) \le P(B)
$$

The reason is simple addition:

$$
\text{count of } A = \text{count of (A and B)} + \text{count of (A without B)}
$$

The last count can be zero, but never negative. So "A and B" can **tie** with A, and can never pass it.

### Worked Example: A Viral Post

A post asks which is more believable for next month:

- "Our supermarket will raise prices."
- "Our supermarket will raise prices because a storm damaged farms."

| Step | What you do | Why this step matters |
| --- | --- | --- |
| 1. Find the plain claim | "Prices rise." | It is the whole group you will count. |
| 2. Find the added detail | "A storm is the reason." | A reason is still an extra condition that must be true. |
| 3. Test containment | Can the detailed claim be true while the plain one is false? **No.** | So the detailed claim sits inside the plain one. |
| 4. Count 100 possible months | Suppose prices rise in 30, and a storm is the reason in 8 of those 30. | Counting puts the small group visibly inside the large one. |
| 5. Compare | 8 is less than 30. | The plain claim is more probable. |
| 6. Explain the pull | The storm gives a picture and a cause. | A story that is easy to picture can *feel* likely. |

The numbers in step 4 are made up. The ordering does not depend on them: any number you choose for the storm months must fit inside the price-rise months.

### Faded Example: A Club Meeting

A committee discusses its fundraiser and settles on this forecast: "We'll hit our target because a popular student will share the poster." Members rate it as more likely than simply "We'll hit our target."

Step 1 is done: the plain claim is "We hit the target." Step 2 is done: the added detail is "because a popular student shares the poster."

> [!question] Finish steps 3 to 6  
> Test containment, invent counts out of 100 fundraisers, compare them, and say what made the longer forecast attractive. What could go wrong if the committee plans around it?

> [!check]- Answer & Why  
> **Containment:** every fundraiser that hits its target because of the share is also one that hits its target.
>
> **Counts (one possible set):** 50 of 100 hit the target, and in 20 of those the share is the reason. 20 is less than 50.
>
> **Pull:** the detail supplies a clear, pictureable route to success.
>
> **Planning risk:** the committee may treat one route as *the* route and neglect other ways to reach the target. Agreeing as a group does not change which count sits inside which.

### First-Principles Mechanism & Misconceptions

#### Why the error happens

Ranking a conjunction as more probable than one of its own parts is called the **conjunction fallacy**.

A leading explanation uses two ideas you already know. With **question substitution**, the mind swaps a hard question ("How many cases are there?") for an easier one ("How well does this fit?"). With **representativeness**, fit is judged by resemblance. A well-chosen detail pushes resemblance up while the count can only hold or fall.

```mermaid
flowchart LR
    D["Add a fitting detail"] --> C["One more condition must be true"]
    C --> N["Matching cases stay equal or shrink"]
    D --> R["Story resembles the person or event more"]
    R --> S["Fit is answered in place of likelihood"]
    S --> F["Detailed claim is ranked higher"]
```

#### What the experiments show

- **The Linda problem.** Tversky and Kahneman (1983) described a woman whose background suggested social activism. In one direct comparison, about 85% of students judged "bank teller and active feminist" more probable than "bank teller."
- **Asking for counts.** In another of their studies, about a health survey, asking for percentages produced the error in about 65% of people. Asking how many out of 100 participants lowered it to about 25%.

So when the question changes to "how many out of 100?", **predict fewer errors, not zero**. A likely reason is that counting makes one group visibly sit inside the other. A contributing explanation is that "probable" can be heard as "believable," while "how many" is harder to hear that way.

#### Misconception: "Adding believable detail makes a claim more probable"

- **Predict:** A forecast grows from "sales will rise" to "sales will rise after a celebrity post, during a heat wave." Does its probability go up?
- **Refute:** No. Each added part is another thing that must happen. Out of 100 possible summers, those with a sales rise *and* the post *and* the heat wave all sit inside those with a sales rise.
- **Repair:** Detail can make a claim more **vivid**, more **specific** and easier to **check**. None of those makes it more probable than the plain claim it contains.

#### Misconception: "Now that I know the name, I'm protected"

In ranking versions of Tversky and Kahneman's task, people with advanced statistics training erred about as often as beginners. Having learned a rule does not mean you will notice when it applies. The useful habit is an action: **ask whether one claim sits inside the other, then count**. Even that lowers risk without guaranteeing success.

#### Misconception: "Offer money and people will think it through"

Tversky and Kahneman let people bet real money on which color sequence would appear in rolls of a die. One option was simply a shorter piece of another, so the shorter one had to be at least as likely to appear. Most people still chose a longer, more typical-looking one.

Later work by Charness and colleagues (2010) found that rewards *did* reduce errors on the Linda problem, and so did working in small groups. The fair conclusion is that incentives can help, but their effect depends on the task and they are no guarantee.

#### Boundaries: when the rule does not convict anyone

- **Separate claims.** If neither claim sits inside the other, this rule cannot rank them.
- **New evidence.** Learning a new fact can raise the probability of a claim. That differs from adding a condition *to* the claim.
- **Unclear wording.** Someone may read "works at a bank" as "works at a bank and does *not* volunteer." Check this rival explanation by saying "works at a bank, whether or not she volunteers."
- **Lab to life.** Error rates from one task do not transfer automatically to an advertisement or a meeting. Treat the fallacy as a candidate mechanism and test it.

### Contrasting Cases

| Case | Comparison | Is one inside the other? | Diagnosis |
| --- | --- | --- | --- |
| **Pricing trap** | Flight insurance for death by terrorism vs. death from any cause | Yes: terrorism is one of all causes | In a study by Johnson and colleagues (1993), people offered to pay more for the narrower cover (about $14 vs. $12). |
| **Team forecast** | "The launch succeeds" vs. "succeeds because reviews go viral" | Yes | Preferring the second *as more likely* is a conjunction fallacy. |
| **Viral narrative** | "The chain closes stores" vs. "closes stores because of a secret deal" | Yes | A dramatic cause narrows the claim. |
| **Non-example: separate claims** | "Rosa works at a bank" vs. "Rosa teaches and volunteers" | No | The two-part claim may well be more probable. |
| **Non-example: new evidence** | Chance Rosa works at a bank, before and after seeing her bank staff badge | Same claim both times | The chance should rise. No error. |

The insurance case is a close relative of the fallacy: it compares a part with a whole instead of joining two traits. It also measures willingness to pay, not stated probability, so vivid worry is a candidate mechanism rather than a proven one.

### Exit Check (Unassisted Production)

Answer each from memory before opening it.

> [!question] 1. Mechanism recall  
> Explain why "both" cannot outnumber "one," and why the two-part claim can still feel more likely.

> [!check]- Answer & Why  
> Everyone with both traits is already counted among those with the first trait. The first group equals those with both **plus** those with the first trait only, and that second number cannot be negative.
>
> It can feel otherwise because the added trait improves the resemblance, and "how well does this fit?" gets answered in place of "how many are there?"

> [!question] 2. Discrimination  
> For which pairs does the conjunction rule alone settle the ranking?
>
> - (a) "The train is late" vs. "The train is late and it is raining"
> - (b) "The train is late" vs. "The bus is late and it is raining"
> - (c) "The train is late" before vs. after you hear the track has flooded

> [!check]- Answer & Why  
> **Only (a).** The second claim sits inside the first.
>
> In (b), the claims concern different vehicles, so neither contains the other. In (c), the claim stays the same while your evidence changes, so a higher probability is reasonable.

> [!question] 3. Novel transfer  
> A phone shop advertises: "Cover for a screen cracked while you're rushing to work: $6 a month." Beside it is "Cover for any screen crack: $5 a month." Assume the terms are otherwise identical. Many shoppers pick the $6 plan.
>
> Diagnose the choice, name one rival explanation, and propose a test.

> [!check]- Answer & Why  
> **Containment:** cracks while rushing to work are some of all cracks. The $6 plan costs more and covers less.
>
> **Candidate mechanism:** the rushing scene is vivid and resembles the shopper's life, so "can I picture this happening?" may replace "how many cracks does each plan cover?"
>
> **Rival explanation:** shoppers may think the $6 plan also covers other cracks, or pays out faster.
>
> **Test:** randomly assign shoppers to the current ad or to one stating "covers *only* this situation; the $5 plan covers it and all others." If confusion about terms drove the choice, the share picking $6 should fall sharply. Also ask, "Out of 100 cracked screens, how many would each plan cover?" If people give the narrow plan the smaller number yet still choose it, a counting error is not the whole explanation.

> [!question] 4. Spiral link: counting people  
> Of 100 shoppers, 20 are members. Of those members, 15 use a coupon. Of the 80 non-members, 24 use one.
>
> How many are members? Coupon users? Both? Why does "75% of members use coupons" not break the rule?

> [!check]- Answer & Why  
> **Members:** 20. **Coupon users:** 15 + 24 = 39. **Both:** 15, which is no more than 20 or 39.
>
> The 75% is 15 out of **20 members**. The probability of being a member *and* using a coupon is 15 out of **all 100 shoppers**, or 15%. Different denominators answer different questions.

### Retention Anchors

**Primitives**

- **Conjunction rule:** "A and B" is never more probable than A, or than B.
- **Conjunction fallacy:** judging the joined claim as more probable than one of its parts.

**Causal edges**

- Added condition → matching cases stay equal or shrink.
- Fitting detail → stronger resemblance → possible question substitution → inflated judgment.
- "How many out of 100?" → containment easier to see → usually fewer errors.

**Refuted**

- "More believable detail means more probable."
- "Knowing the name protects me."
- "Payment guarantees careful answers."
- "A lab error rate applies everywhere."

**One-line check:** *Can the detailed claim be true while the plain one is false? If not, it cannot be more likely.*
