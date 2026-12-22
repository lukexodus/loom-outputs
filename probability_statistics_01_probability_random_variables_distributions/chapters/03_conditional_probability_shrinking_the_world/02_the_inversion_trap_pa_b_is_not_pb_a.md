## The Inversion Trap: P(A | B) Is Not P(B | A)

### Advance Organizer

In the last unit you shrank the world: keep only the cases where something is true, then recount. This unit shows that you can shrink the world in **two different directions**, and the two answers can be far apart.

**The problem it solves:** "90% of spam says *free*" and "90% of emails that say *free* are spam" sound alike, but they are different claims. Mixing them up leads to wrong conclusions about spam filters, software bugs and security alarms.

**Two quick refreshers**

- **Filter, Then Recount:** to find $P(A \mid B)$, read "probability of $A$ given $B$", keep only the $B$ cases and count what share of them are also $A$.
- **A Fraction of a Fraction:** "90% of the 10% of emails that are spam" means $0.90 \times 0.10 = 0.09$ of all emails.

**Words used here**

- **Legit:** an email that is not spam.
- **Direction of conditioning:** which group you filter to (the one written after the bar).
- **Base rate:** the share of the *whole* collection that belongs to a group, before any filtering.

---

> [!question] Entry Prediction  
> An inbox holds 1,000 emails.
>
> - 100 are spam, and 90 of those contain the word *free*.
> - 900 are legit, and 360 of those also contain *free*.
>
> You pick an email that contains *free*. What share of such emails are spam: about **90%**, **50%**, **20%** or **10%**? Commit to one before opening the answer.

> [!check]- Answer & Why  
> **20%.** You are looking only at emails that contain *free*. There are $90 + 360 = 450$ of them, and 90 are spam: $90/450 = 0.20$.
>
> If you chose 90%, you answered a different question: "What share of *spam* contains *free*?" If you chose 10%, you gave the share of spam in the whole inbox and did not use the word at all.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: One table of counts

|  | says *free* | no *free* | **row total** |
| --- | --- | --- | --- |
| **spam** | 90 | 10 | **100** |
| **legit** | 360 | 540 | **900** |
| **column total** | **450** | **550** | **1,000** |

**Explicit assumption:** we pick one of these 1,000 emails at random, and each is equally likely to be picked. That lets a share of the count serve as a probability.

#### Step 2: Worked example, reading the same cell two ways

**Question 1: Of the spam, what share says *free*?**

1. Find the group you are already inside: **spam**. *Why:* "of the spam" tells you to discard all legit mail.
2. Read along the spam **row**. Its total is 100. *Why:* this is your new whole.
3. Count the *free* emails inside that row: 90.
4. Divide: $P(\text{free} \mid \text{spam}) = 90/100 = 0.90$.

**Question 2: Of the emails that say *free*, what share is spam?**

1. Find the group you are already inside: **says *free***. *Why:* now you discard all mail without the word.
2. Read down the *free* **column**. Its total is 450. *Why:* this is the new whole.
3. Count the spam emails inside that column: 90.
4. Divide: $P(\text{spam} \mid \text{free}) = 90/450 = 0.20$.

The cell **90** is on top both times. The first answer is a **row share** of that cell, and the second is a **column share** of it. (Which one is a row and which a column depends on how the table is laid out. What matters is which total you divide by.)

#### Step 3: The picture

In this diagram, area stands for the number of emails. The top strip is spam and the large block below it is legit.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 360" width="100%" role="img" aria-label="(svg_diagram) The same 90 emails compared with two different wholes">  
<rect x="0" y="0" width="640" height="360" fill="`#ffffff`" />  
<g font-family="sans-serif" font-size="13" fill="`#111111`">  
<text x="320" y="18" text-anchor="middle" font-weight="bold">(svg_diagram) Same cell of 90, two different wholes</text>  
<text x="150" y="46" text-anchor="middle">Whole = spam (100)</text>  
<text x="490" y="46" text-anchor="middle">Whole = says "free" (450)</text>  
<rect x="20" y="60" width="260" height="260" fill="`#f3f4f6`" stroke="`#9ca3af`" />  
<rect x="20" y="60" width="260" height="26" fill="`#bfdbfe`" />  
<rect x="20" y="60" width="234" height="26" fill="`#1d4ed8`" />  
<rect x="20" y="60" width="260" height="26" fill="none" stroke="`#111111`" stroke-width="3" />  
<text x="137" y="78" text-anchor="middle" fill="`#ffffff`">spam + free: 90</text>  
<text x="267" y="78" text-anchor="middle">10</text>  
<line x1="124" y1="86" x2="124" y2="320" stroke="`#9ca3af`" />  
<text x="72" y="208" text-anchor="middle">legit, free: 360</text>  
<text x="202" y="208" text-anchor="middle">legit, no free: 540</text>  
<rect x="360" y="60" width="260" height="260" fill="`#f3f4f6`" stroke="`#9ca3af`" />  
<rect x="360" y="86" width="104" height="234" fill="`#bfdbfe`" />  
<rect x="360" y="60" width="234" height="26" fill="`#1d4ed8`" />  
<path d="M360 60 H594 V86 H464 V320 H360 Z" fill="none" stroke="`#111111`" stroke-width="3" />  
<text x="477" y="78" text-anchor="middle" fill="`#ffffff`">spam + free: 90</text>  
<text x="607" y="78" text-anchor="middle">10</text>  
<text x="412" y="208" text-anchor="middle">legit, free: 360</text>  
<text x="542" y="208" text-anchor="middle">legit, no free: 540</text>  
<text x="150" y="345" text-anchor="middle" font-weight="bold">90 / 100 = 0.90</text>  
<text x="490" y="345" text-anchor="middle" font-weight="bold">90 / 450 = 0.20</text>  
</g>  
</svg>

The dark cell is the same size in both panels. The heavy outline, which marks the whole you divide by, changes.

#### Step 4: Check it by simulation

> [!question] Predict the output  
> The script below draws one random email, over and over, 100,000 times. What two numbers will it print, roughly?
>
> 
>
```python
import random
random.seed(7)

# "[x] * 90" makes 90 copies; "+" joins the lists into one inbox
emails = ([("spam", "free")] * 90 + [("spam", "none")] * 10 +
          [("legit", "free")] * 360 + [("legit", "none")] * 540)

spam_draws = free_draws = both_draws = 0
for trial in range(100_000):
    kind, word = random.choice(emails)
    if kind == "spam":
        spam_draws += 1
    if word == "free":
        free_draws += 1
    if kind == "spam" and word == "free":
        both_draws += 1

print("free, given spam:", both_draws / spam_draws)
print("spam, given free:", both_draws / free_draws)
```

> [!check]- Answer & Why  
> The first is close to **0.90** and the second close to **0.20** (expect each within about 0.01). Run it to see your exact values.
>
> Both lines divide the same counter, `both_draws`. The first divides it by the number of spam draws and the second by the number of *free* draws.

#### Step 5: Translate English into a direction

To find the direction, ask: **"Which group am I already inside?"** That group goes after the bar.

```mermaid
flowchart TD
    S["English claim"] --> Q["Ask: out of what?"]
    Q --> G["That group goes AFTER the bar"]
    G --> H["The property being counted goes BEFORE the bar"]
    H --> D["Divide the overlap count by the AFTER group's total"]
```

| English claim | Out of what? | Notation |
| --- | --- | --- |
| "90% of spam says *free*" | spam | $P(\text{free} \mid \text{spam})$ |
| "If an email is spam, the chance it says *free* is 90%" | spam | $P(\text{free} \mid \text{spam})$ |
| "Emails saying *free* turn out to be spam 20% of the time" | *free* emails | $P(\text{spam} \mid \text{free})$ |
| "9% of all emails are spam and say *free*" | all emails | $P(\text{spam and free})$ |

Words such as *of*, *among*, *if* and *when* often point to the group. Treat them as clues and confirm with "out of what?"

> [!question] Faded Example  
> In the same inbox, suppose 80 spam emails and 120 legit emails contain a link. There are still 100 spam emails.
>
> 1. Overlap (spam **and** link): **80** (done for you)
> 2. $P(\text{link} \mid \text{spam})$: the whole is ____, so the share is ____
> 3. $P(\text{spam} \mid \text{link})$: the whole is ____, so the share is ____

> [!check]- Answer & Why  
> 2. The whole is the spam group, **100**: $80/100 = 0.80$.  
> 3. The whole is every email with a link, $80 + 120 =$ **200**: $80/200 = 0.40$.
>
> The top stays 80. The bottom doubles from 100 to 200, so the share is halved.

---

### First-Principles Mechanism & Misconceptions

#### Why the two differ: same top, different bottom

$$
P(A \mid B) = \frac{P(A \text{ and } B)}{P(B)} \qquad\qquad P(B \mid A) = \frac{P(A \text{ and } B)}{P(A)}
$$

"$A$ and $B$" is the same set of cases as "$B$ and $A$", so the tops match. The bottoms are the two base rates. With $A$ = spam and $B$ = *free*:

$$
P(\text{spam} \mid \text{free}) = \frac{0.09}{0.45} = 0.20 \qquad P(\text{free} \mid \text{spam}) = \frac{0.09}{0.10} = 0.90
$$

**When do they agree?** Two fractions with the same top are equal in exactly two situations:

- **The top is zero.** $A$ and $B$ never occur together, so both answers are 0.
- **The bottoms are equal.** $P(A) = P(B)$. The events can still be different: two groups of 200 that share 50 cases give $50/200 = 0.25$ both ways.

**Boundary:** both $P(A)$ and $P(B)$ must be above zero. If the group after the bar is empty, there is nothing to take a share of, and that conditional probability is undefined.

#### Base rates: the source of the gap

Keep the writing habits fixed: 90% of spam says *free*, and 40% of legit mail does. Change only how much of the inbox is spam. Holding those two percentages fixed is an **assumption** we are choosing for this experiment.

| Spam per 1,000 | Spam with *free* | Legit with *free* | All with *free* | $P(\text{free} \mid \text{spam})$ | $P(\text{spam} \mid \text{free})$ |
| --- | --- | --- | --- | --- | --- |
| 100 | 90 | 360 | 450 | 0.90 | 0.20 |
| 500 | 450 | 200 | 650 | 0.90 | about 0.69 |
| 900 | 810 | 40 | 850 | 0.90 | about 0.95 |

The first share never moves. The second goes from 0.20 to about 0.95, although no email is written any differently.

**Base-rate neglect** means judging $P(\text{spam} \mid \text{free})$ while ignoring how common spam is. In the first row, legit mail is so plentiful that its 40% (360 emails) swamps the spam's 90% (90 emails).

#### Misconception 1: "The two directions are the same number"

> [!question] Predict  
> A friend says: "100% of spam in this inbox says *free*. So 100% of emails saying *free* are spam." Does the second sentence have to follow from the first?

> [!check]- Answer & Why  
> **Refute:** no. Suppose all 1,000 emails say *free*, and 100 are spam. Then $P(\text{free} \mid \text{spam}) = 100/100 = 1.00$, while $P(\text{spam} \mid \text{free}) = 100/1000 = 0.10$. One counterexample is enough to break an "always" claim.
>
> **Repair:** the first sentence says no spam lacks the word. It says nothing about how much legit mail has it. To reverse the direction, you need that count.

#### Misconception 2: "Most bugs come from module X, so most of X is buggy"

A **module** is one section of a program's code. A **function** is a small named piece of that code.

> [!question] Predict  
> A report says 80% of buggy functions are in module X. Does this show that most of X is buggy? Does it even show that X is buggier than the rest of the code?

> [!check]- Answer & Why  
> **It shows neither.** Here is a counterexample with 1,000 functions, each counted once as buggy or clean:
>
|  | buggy | clean | total |
| --- | --- | --- | --- |
| **module X** | 40 | 860 | 900 |
| **rest** | 10 | 90 | 100 |
| **total** | 50 | 950 | 1,000 |
>
> **Refute:** $P(\text{X} \mid \text{buggy}) = 40/50 = 0.80$, but $P(\text{buggy} \mid \text{X}) = 40/900 \approx 0.044$. The rest of the code is buggy at $10/100 = 0.10$, more than twice X's rate.
>
> **Repair:** X holds most of the bugs here because X holds most of the code. To judge how buggy X is, divide by the number of functions in X.

#### What a conditional probability does not tell you

- **It does not show cause or time order.** $P(\text{spam} \mid \text{free})$ does not mean the word *made* the email spam. The bar only says which cases you kept.
- **It describes the collection you counted.** Using 0.20 for next week's mail assumes next week's mail has a similar mix and similar wording.

---

### Contrasting Cases

| Case | Overlap | Size of $A$ | Size of $B$ | $P(A \mid B)$ | $P(B \mid A)$ | What to notice |
| --- | --- | --- | --- | --- | --- | --- |
| $A$ = spam, $B$ = *free* | 90 | 100 | 450 | 0.20 | 0.90 | Unequal sizes, large gap |
| Two groups of equal size | 50 | 200 | 200 | 0.25 | 0.25 | Equal bottoms |
| Two groups that never meet | 0 | 100 | 200 | 0 | 0 | Zero top |
| $A$ = buggy, $B$ = module X | 40 | 50 | 900 | about 0.044 | 0.80 | Small group inside a lopsided table |

**Non-examples: pairs that look like a reversal but are not**

| Pair | What actually changed |
| --- | --- |
| $P(\text{spam} \mid \text{free}) = 0.20$ and $P(\text{legit} \mid \text{free}) = 0.80$ | The property **before** the bar became its complement ("not spam"). The group is the same, so the two add to 1. |
| $P(\text{spam} \mid \text{free}) = 0.20$ and $P(\text{spam and free}) = 0.09$ | The whole changed from the 450 *free* emails to all 1,000. |

A reversal **swaps the two sides of the bar**. The two reversed values need not add to 1: here $0.90 + 0.20 = 1.10$.

---

### Exit Check (Unassisted Production)

Write each answer before opening its key.

> [!question] 1. Mechanism recall  
> Without looking back, explain why $P(A \mid B)$ and $P(B \mid A)$ can differ, and state exactly when they are equal (assume both are defined).

> [!check]- Answer & Why  
> Both have the same top, the overlap of $A$ and $B$. The first divides by $P(B)$ and the second by $P(A)$. They are equal exactly when $P(A) = P(B)$, or when the overlap is zero. No other case works, because a nonzero top divided by two different bottoms gives two different results.

> [!question] 2. Discrimination  
> Let $U$ = "the support ticket is urgent" and $N$ = "the ticket is from a new user". Write each claim in notation.
>
> 1. "30% of urgent tickets come from new users."
> 2. "New users' tickets are urgent 30% of the time."
> 3. "30% of tickets are urgent ones from new users."

> [!check]- Answer & Why
>
> 1. $P(N \mid U)$. You are inside the urgent tickets.
> 2. $P(U \mid N)$. You are inside the new users' tickets.
> 3. $P(U \text{ and } N)$. The whole is all tickets, so nothing is filtered.
>
> The number 30% is identical in all three. Only the whole tells them apart.

> [!question] 3. Construct a drastic table  
> Build a two-way table of 1,000 cases where $P(A \mid B) \ge 0.95$ and $P(B \mid A) \le 0.05$. Compute both values.

> [!check]- Answer & Why  
> One solution:
>
|  | $B$ | not $B$ | total |
| --- | --- | --- | --- |
| **$A$** | 10 | 490 | 500 |
| **not $A$** | 0 | 500 | 500 |
| **total** | 10 | 990 | 1,000 |
>
> $P(A \mid B) = 10/10 = 1.00$ and $P(B \mid A) = 10/500 = 0.02$.
>
> **Why it works:** $B$ is tiny and sits almost entirely inside a much larger $A$. Any table is correct if the overlap is at least 95% of the $B$ total and at most 5% of the $A$ total.

> [!question] 4. Novel transfer  
> A security system records 1,000 logins, of which 20 are break-ins. The alarm sounds on 19 of the break-ins and on 49 of the 980 normal logins. One login is picked at random, each equally likely. Find $P(\text{alarm} \mid \text{break-in})$ and $P(\text{break-in} \mid \text{alarm})$. Then say which one you need when the alarm has just sounded.

> [!check]- Answer & Why  
> $P(\text{alarm} \mid \text{break-in}) = 19/20 = 0.95$.
>
> All alarms: $19 + 49 = 68$. So $P(\text{break-in} \mid \text{alarm}) = 19/68 \approx 0.28$.
>
> When the alarm has sounded, you know "alarm" and are asking about "break-in", so you need **0.28**. Normal logins so outnumber break-ins that their few alarms (49) are more than the alarms from real break-ins (19).

> [!question] 5. Make the two directions agree  
> Keep 90% of spam and 40% of legit mail saying *free*, in an inbox of 1,000. How many spam emails make $P(\text{spam} \mid \text{free})$ equal $P(\text{free} \mid \text{spam})$? Assume there is at least one spam email.

> [!check]- Answer & Why  
> The overlap is not zero, so the two totals must match. Let $s$ be the number of spam emails:
>
> $$
> \text{number saying free} = 0.9s + 0.4(1000 - s) = 400 + 0.5s
> $$
>
> Set this equal to $s$: $400 + 0.5s = s$, so $s = 800$.
>
> **Check:** $720 + 80 = 800$ emails say *free*, and $720/800 = 0.90$ in both directions.

> [!question] 6. Spiral link: "Out of what?" and "Filter, then recount"  
> A company states that 25% of complaints come from new customers. A manager concludes that 25% of new customers complain. Name the whole in each statement. Then invent counts showing that the conclusion can be badly wrong.

> [!check]- Answer & Why  
> The company's whole is **complaints**. The manager's whole is **new customers**.
>
> Example: 80 complaints, 20 of them from new customers, and 2,000 new customers. Assume each complaint comes from a different customer. Filtering to complaints gives $20/80 = 25\%$. Filtering to new customers gives $20/2000 = 1\%$.
>
> The original statement never mentions how many new customers there are, so it cannot settle the manager's claim.

---

### Retention Anchors

**Primitives**

- After the bar = the group you are inside = the bottom of the fraction.
- Before the bar = the property you count inside that group.
- Base rate = a group's share of the whole, before filtering.

**Causal edges**

- Same overlap on top → any difference between the two directions comes from the bottoms.
- Unequal base rates, with some overlap → $P(A \mid B) \neq P(B \mid A)$.
- Smaller group after the bar → larger conditional share, when the overlap is not zero.
- Changing the mix of the inbox → can change $P(\text{spam} \mid \text{free})$ a great deal while $P(\text{free} \mid \text{spam})$ stays fixed.

**Refuted misconceptions**

- ✗ "90% of spam says *free*, so 90% of *free* emails are spam."
- ✗ "Most bugs are in X, so most of X is buggy."
- ✗ "Most bugs are in X, so X is the buggiest code."

**The one question to carry forward:** *Out of what?*
