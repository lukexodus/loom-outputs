## The Moderator's Sieve

### Advance Organizer

**Goal:** From post volume, violation base rate, and two error rates, count both kinds of moderation mistake and defend a cut-off for removal.

**When to use this:** any time a platform, regulator, or headline says a removal system is "accurate", "too strict", or "too weak".

**Refreshers**

- **Counts, Shares, and Base Rates:** a *base rate* is the share of all items that have some property before any test is applied.
- **The Meaningful-Interactions Change:** a platform changed which posts it pushed up and got side effects it did not want. This unit turns from *ordering* posts to *removing* them.

**Two real failures**

- **Removing too much.** Meta reported that in December 2024 it removed millions of pieces of content every day, and estimated that one to two out of every 10 of those actions may have been mistakes. [Confirmed: this is the company's own estimate, and it left out large spam attacks.] [transparency.meta.com](https://transparency.meta.com/reports/integrity-reports-q1-2025/)
- **Removing too little.** In 2018, Facebook accepted that in Myanmar it weren't doing enough to help prevent our platform from being used to foment division and incite offline violence. [Confirmed] [about.fb.com](https://about.fb.com/news/2018/11/myanmar-hria/?mod=article_inline)

A **violation** is a post that breaks the platform's rules. Each post either is or is not one, and is either removed or not.

|  | Removed | Stays up |
| --- | --- | --- |
| **Breaks a rule** | Correct catch | **Missed violation** |
| **Breaks no rule** | **Wrongful removal** | Correct pass |

A platform uses a **filter**, a program that judges posts automatically. Its two **error rates** are:

- the share of violating posts it misses
- the share of fine posts it wrongly removes

> [!question] Entry Prediction  
> A platform gets 2,000,000 posts a day, and 1 in 100 breaks a rule. Its filter is "99% accurate": it is right 99 times in 100 on violating posts *and* on fine posts.
>
> 1. About how many mistakes does it make each day?
> 2. Of the posts it removes, what share broke no rule?

> [!check]- Answer & Why  
> **20,000 mistakes a day, and 50% of removed posts broke no rule.**  
> The 1% error applies to every post. Fine posts vastly outnumber violating ones, so a tiny share of them is as large as nearly all the violations put together. The worked example shows each step.

### Conceptual Why + Worked Example

**Why it works:** each error rate acts on its own pile of posts. You must split the posts into two piles *before* applying either rate.

*All platform numbers from here on are invented for practice.*

**Step 1: Split by base rate.**  
$2{,}000{,}000 \times 1\% = 20{,}000$ violating. The other $1{,}980{,}000$ are fine.

**Step 2: Apply each error rate to its own pile.**  
Missed: $20{,}000 \times 1\% = 200$. Wrongfully removed: $1{,}980{,}000 \times 1\% = 19{,}800$.

**Step 3: Rebuild the removed pile.**  
Correct catches are $20{,}000 - 200 = 19{,}800$. Total removed is $19{,}800 + 19{,}800 = 39{,}600$. Half of it was fine.

```mermaid
flowchart TD
    A["2,000,000 posts per day"] -->|"1 percent break a rule"| B["20,000 violating"]
    A -->|"99 percent break no rule"| C["1,980,000 fine"]
    B -->|"99 percent caught"| D["19,800 correct catches"]
    B -->|"1 percent missed"| E["200 missed violations"]
    C -->|"1 percent removed"| F["19,800 wrongful removals"]
    C -->|"99 percent passed"| G["1,960,200 correct passes"]
```

Notice that a filter that removes **nothing** is right on 1,980,000 of 2,000,000 posts. It is also "99% accurate", while missing every violation. A single accuracy figure hides which mistakes are being made.

### The sieve: where the cut-off comes in

A filter usually does not answer just yes or no. It gives each post a **suspicion score** from 0 to 100. The **removal threshold** is the score at which a post gets removed: at or above it, out; below it, stays.

Picture a sieve that should hold back pebbles (violating posts) and let marbles (fine posts) fall through. Most pebbles are bigger than most marbles, but **some sizes overlap**.

<!-- tapestry-visual:start id=ch03.it05.v1 -->
![Two sieves with the same mix of marbles and pebbles. The fine-mesh sieve holds back all pebbles plus some marbles. The coarse-mesh sieve passes the marbles but also lets some small pebbles fall through.](Attachments/ch03_it05_v1.webp)
*Fine mesh traps good marbles too; coarse mesh lets pebbles through.*
<!-- tapestry-visual:end id=ch03.it05.v1 -->

**How the picture maps:**

- Held on top means removed; falling through means the post stays up.
- A **fine mesh** is a **low threshold** (remove more). A **coarse mesh** is a **high threshold** (remove less).
- Because sizes overlap, no mesh size separates the two perfectly.

**Where it breaks:** size is a plain physical fact, but "breaks a rule" is a judgment about meaning and context. Pebbles also do not reshape themselves to slip through, while posters often do.

**Step 4: Count both mistakes at each setting.** Take a new, more realistic filter on the same 20,000 violating and 1,980,000 fine posts.

| Setting | Threshold | Miss rate | Wrongful removal rate | Missed | Wrongful | Total mistakes |
| --- | --- | --- | --- | --- | --- | --- |
| Strict | 30 | 5% | 3% | 1,000 | 59,400 | 60,400 |
| Middle | 60 | 20% | 0.5% | 4,000 | 9,900 | 13,900 |
| Lenient | 90 | 60% | 0.05% | 12,000 | 990 | 12,990 |

Every step that reduces one mistake increases the other.

**Step 5: Find the exchange rate.** Ask how many *extra wrongful removals* you pay for each *extra violation caught*.

| Move | Extra catches | Extra wrongful removals | Price per extra catch |
| --- | --- | --- | --- |
| Lenient → Middle | $12{,}000 - 4{,}000 = 8{,}000$ | $9{,}900 - 990 = 8{,}910$ | about 1.1 |
| Middle → Strict | $4{,}000 - 1{,}000 = 3{,}000$ | $59{,}400 - 9{,}900 = 49{,}500$ | 16.5 |

**Step 6: Defend a threshold.** Decide how many wrongful removals one missed violation is "worth". Arithmetic cannot decide this; it is a judgment about harm.

| If one miss is as bad as... | Choose |
| --- | --- |
| less than about 1.1 wrongful removals | Lenient |
| between about 1.1 and 16.5 | Middle |
| more than 16.5 | Strict |

> **Model defense:** "I choose 60. I judge a miss to be about 5 times as bad as a wrongful removal. Moving down from 90 costs only 1.1 wrongful removals per extra catch, which is worth it. Moving down to 30 costs 16.5, which is not. I accept 4,000 misses and 9,900 wrongful removals a day."

Lenient has the fewest *total* mistakes. Picking it for that reason silently assumes both mistakes are equally bad.

### Faded Example

A community board gets **500,000** posts a day, and **2%** break a rule. One miss is judged **5 times** as bad as one wrongful removal.

| Quantity | Setting A (lower threshold) | Setting B (higher threshold) |
| --- | --- | --- |
| Miss rate / wrongful rate | 10% / 2% | 30% / 0.5% |
| Violating / fine posts | 10,000 / 490,000 | same |
| Missed violations | 1,000 | ______ |
| Wrongful removals | 9,800 | ______ |
| Share of removals that were fine | about 52% | ______ |

> [!question] Fill the gaps
>
> 1. Complete column B.
> 2. What is the price per extra catch when moving from B to A?
> 3. Which setting do you defend, and why?

> [!check]- Answer & Why
>
> 1. Missed: $10{,}000 \times 30\% = 3{,}000$. Wrongful: $490{,}000 \times 0.5\% = 2{,}450$. Catches are 7,000, so 9,450 posts are removed, and $2{,}450 \div 9{,}450$ is about **26%** fine.
> 2. Extra wrongful removals: $9{,}800 - 2{,}450 = 7{,}350$. Extra catches: $3{,}000 - 1{,}000 = 2{,}000$. Price: $7{,}350 \div 2{,}000$, about **3.7**.
> 3. **Setting A.** Each extra catch is worth 5 to you and costs about 3.7. B looks cleaner (fewer wrongful removals), but under your stated judgment its extra misses cost more than that saves.

### Boundary Conditions & Failure Modes

**The base rate moves.** Here is the first "99%" filter on 2,000,000 posts at three base rates:

| Base rate | Correct catches | Wrongful removals | Share of removals that were fine |
| --- | --- | --- | --- |
| 0.1% | 1,980 | 19,980 | about 91% |
| 1% | 19,800 | 19,800 | 50% |
| 10% | 198,000 | 18,000 | about 8% |

The filter is identical in every row. Recount for each rule type and each period.

**Other ways the count can mislead**

| Problem | What to do |
| --- | --- |
| Error rates may differ by language. A filter tested on English may behave differently on Taglish or Cebuano. [Inference] | Measure each language separately. |
| Missed violations do not announce themselves. | Have people check a random sample of posts that stayed up. |
| Posters adapt, including coordinated campaigns that reword posts to score lower. | Measure the error rates again over time. |
| One missed post from a hub can matter more than thousands that nobody saw. | Count views as well as posts. |
| The rule itself may be disputed. Facebook removed, then restored, a famous Vietnam War news photo in 2016. [Confirmed] | Argue about the rule separately from the filter's accuracy. |
| A better filter can reduce *both* errors. | Separate "moved the threshold" from "improved the filter". |

**What these counts cannot tell you**

- **That removed posts would have persuaded people.** Exposure is not automatic belief or action. Propaganda does not simply pour into a passive mind.
- **That correcting a claim will change someone's side.** Studies of fact-checks have found that they can improve accuracy about a claim while leaving support for the politician largely unchanged. [Confirmed for the settings studied, for example Nyhan and colleagues, 2020]
- **That feed ordering alone explains polarization** (political camps growing further apart or more hostile). In a three-month experiment during the 2020 US election, switching users to a chronological feed did not significantly change their measured polarization (Guess and colleagues, 2023). [Confirmed] This does not show that ranking never matters.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> A video app gets 1,000,000 uploads a day, and 0.5% break a rule. Setting X misses 8% of violations and wrongly removes 1% of fine uploads. Setting Y misses 40% and wrongly removes 0.1%. You judge one miss to be 10 times as bad as a wrongful removal. Count both mistakes at each setting, choose one, and say what would change your choice.

> [!check]- Answer & Why  
> There are 5,000 violating and 995,000 fine uploads.
>
|  | X | Y |
| --- | --- | --- |
| Missed | 400 | 2,000 |
| Wrongful | 9,950 | 995 |
| Share of removals that were fine | about 68% | about 25% |
>
> Moving from Y to X adds 1,600 catches and 8,955 wrongful removals, a price of about **5.6**. Since 10 is more than 5.6, **choose X**, even though most of what it removes is fine. If you judged a miss to be less than about 5.6 times as bad, you would choose Y.

> [!question] Transfer: the headline  
> A platform announces, "We cut wrongful removals in half." What do you need to know before calling this an improvement?

> [!check]- Answer & Why  
> Ask what happened to **missed violations**. Raising the threshold alone cuts wrongful removals but increases misses. A better filter or process could cut wrongful removals without that cost. Also ask who measured, how, and for which rules and languages.
>
> A real comparison: Meta reported a roughly 50% reduction in enforcement mistakes in the United States from late 2024 to early 2025. It also reported that the prevalence of violations (how often users saw them) remained largely consistent across most violation types, with two exceptions. That second figure is what lets you start checking the trade-off. Both are the company's own measurements. [about.fb.com](https://about.fb.com/news/2025/01/meta-more-speech-fewer-mistakes/?ftag=YHF4eb9d17)[transparency.meta.com](https://transparency.meta.com/reports/integrity-reports-q1-2025/)

### Retention Anchors

**Decision triggers**

- Hear "99% accurate"? Ask: accurate on *which pile*, and how big is each pile?
- Hear "too strict" or "too weak"? Ask for *both* counts.
- Hear "we fixed it"? Ask whether the threshold moved or the filter improved.

**Invariants**

- Missed = violating posts × miss rate.
- Wrongful removals = fine posts × wrongful removal rate.
- With the same filter and overlapping scores, moving the threshold trades one mistake for the other.

**Error traps**

- Applying an error rate to all posts when it belongs to one pile.
- Reading "1% of fine posts" as "1% of removals".
- Expecting some setting to remove all harm with no wrongful removals.
- Treating the lowest total as best without saying how bad each mistake is.
