## Pricing a Maybe: Should the Freelancer Sue?

### Advance Organizer

Dana, a freelance designer, sent a client an invoice (a bill) for $10,000. The client refuses to pay it.

After weeks of angry email, the client offers $4,500 to **settle**, which means both sides agree on a sum and no court decides. Dana replies, "You owe me ten thousand, and my lawyer says I'll probably win." The deal is stuck.

**Goal:** put one comparable money figure on an uncertain choice, then decide whether a sure offer is worth taking.

**Refresher from *Better Than What?*:** judge an option by its gain over your fallback, with both scored in money or a money-equivalent.

**When this procedure applies:**

- You are choosing between something sure and something whose result you cannot know yet.
- You can list the possible results and score each one in money.
- Someone can give a sensible estimate of how often each result would happen.

> [!question] Entry Prediction  
> Dana's lawyer says she has a 70% chance of winning $10,000. Going to court will cost Dana $2,000, win or lose. If she loses, she gets nothing.
>
> Before reading on, write down one number: what is suing worth to Dana? Is $4,500 an obviously bad offer?

> [!check]- Answer & Why  
> Suing is worth **$5,000 on average**, far less than $10,000.
>
> A common first answer is $8,000 ($10,000 minus costs), because winning is the most likely result. That ignores the times she loses and still pays $2,000. The offer is below the average, but only by $500, so it is not obviously bad.

### Conceptual Why + Worked Example

#### What "70% chance" means

Picture **10 lawsuits just like Dana's**. A 70% chance means we expect her to win about 7 of them and lose about 3. This is **chance as a count out of many tries**.

The 10 lawsuits are imaginary. Dana has only one, and she cannot know whether it is one of the 7 or one of the 3. Ten real cases also might not split exactly 7 and 3.

#### Step 1: Write down what each result puts in her pocket

- Win: $10,000 − $2,000 = **$8,000**
- Lose: $0 − $2,000 = **−$2,000**

*Why:* the offer is money Dana keeps, so each court result must also be money she keeps, after costs. We treat the $4,500 as having no costs taken out of it.

#### Step 2: Turn the chance into a count

Out of 10 cases, 7 are wins and 3 are losses.

*Why:* counts let you add up actual amounts. The two counts must total 10, so no result gets forgotten.

#### Step 3: Total all 10 cases

| Result | How many of 10 | Money per case | Group total |
| --- | --- | --- | --- |
| Win | 7 | $8,000 | $56,000 |
| Lose | 3 | −$2,000 | −$6,000 |
| **All cases** | **10** |  | **$50,000** |

*Why:* a result that happens more often should count more times.

#### Step 4: Divide by 10

$$
\frac{7 \times 8{,}000 + 3 \times (-2{,}000)}{10} = 5{,}000
$$

*Why:* this spreads the total evenly, giving one figure per lawsuit. It is called a **weighted average of outcomes**: each result is "weighted" by how often it happens.

The same sum in shorter form is $0.7 \times 8{,}000 + 0.3 \times (-2{,}000) = 5{,}000$.

```mermaid
flowchart LR
    D{"Dana chooses"} -->|Settle| S["4,500 for sure"]
    D -->|Sue| L{"10 lawsuits like hers"}
    L -->|"7 win"| W["8,000 each = 56,000"]
    L -->|"3 lose"| X["-2,000 each = -6,000"]
    W --> T["Total = 50,000"]
    X --> T
    T --> A["Divide by 10: average 5,000"]
```

#### Why the answer is not $8,000

Think of each of the 10 cases as an equal weight on a beam, placed at the money it pays. The average is where the beam balances.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 660 265" role="img" aria-label="Three weights at minus 2,000 and seven weights at plus 8,000 balance at 5,000, just right of the 4,500 offer" style="max-width:100%;height:auto" font-family="sans-serif" font-size="14" fill="currentColor">  
<title>Ten lawsuits on a balance beam (svg_diagram)</title>  
<text x="330" y="18" text-anchor="middle" font-weight="bold">Ten lawsuits on a balance beam (svg_diagram)</text>  
<line x1="60" y1="180" x2="600" y2="180" stroke="currentColor" stroke-width="3" />  
<rect x="71" y="160" width="18" height="18" /><rect x="71" y="140" width="18" height="18" /><rect x="71" y="120" width="18" height="18" />  
<rect x="571" y="160" width="18" height="18" /><rect x="571" y="140" width="18" height="18" /><rect x="571" y="120" width="18" height="18" /><rect x="571" y="100" width="18" height="18" /><rect x="571" y="80" width="18" height="18" /><rect x="571" y="60" width="18" height="18" /><rect x="571" y="40" width="18" height="18" />  
<line x1="180" y1="174" x2="180" y2="186" stroke="currentColor" stroke-width="2" />  
<text x="180" y="200" text-anchor="middle">0</text>  
<line x1="405" y1="135" x2="405" y2="180" stroke="currentColor" stroke-width="2" stroke-dasharray="4 4" />  
<text x="398" y="130" text-anchor="end">sure offer: 4,500</text>  
<polygon points="430,182 414,212 446,212" />  
<text x="430" y="232" text-anchor="middle" font-weight="bold">balance point (average): 5,000</text>  
<text x="80" y="200" text-anchor="middle">lose: −2,000</text>  
<text x="80" y="218" text-anchor="middle">3 cases</text>  
<text x="580" y="200" text-anchor="middle">win: 8,000</text>  
<text x="580" y="218" text-anchor="middle">7 cases</text>  
<text x="330" y="256" text-anchor="middle">3 weights × 7,000 away = 7 weights × 3,000 away</text>  
</svg>

The 3 losses sit far from the balance point, so they pull it well below $8,000. The picture stops matching at one point: a beam rests at its balance point, but Dana will never receive $5,000 from court. She gets either $8,000 or −$2,000.

Two tempting shortcuts fail here:

- **"The most likely result is what the lawsuit is worth."** The most likely result is $8,000, but that figure drops all 3 losses.
- **"70% means I will win."** It means losing happens in about 3 of every 10 such cases. If Dana loses, that alone does not show the estimate was wrong.

#### Step 5: Compare, then look at the bad case

Using suing's average as the comparison point, the offer's gain is $4,500 − $5,000 = **−$500**. On average, settling gives up $500.

Now suppose Dana needs this money for rent. Suing gives her a 3-in-10 chance of being $2,000 poorer, with the rent still due. Compared with settling, that bad case leaves her $6,500 worse off.

She may reasonably **accept $500 less than the average to get certainty**. That is not an arithmetic mistake. The average tells her what certainty costs, and her situation determines whether it is worth paying.

The figure also does not end the argument with the client. Every extra dollar Dana gets in a settlement is a dollar the client pays.

### Faded Example

A hotel chain's system has wrongly cancelled many bookings. The communications director says, "Stay quiet and deal with complaints one by one. It will probably blow over."

| Choice | What happens | Cost to the hotel |
| --- | --- | --- |
| Announce now and rebook everyone | Sure | $60,000 |
| Stay quiet | Stays small: 6 in 10 | $20,000 |
| Stay quiet | Spreads online: 4 in 10 | $150,000 |

> [!question] Fill the missing steps
>
> 1. *(Done)* These figures are costs, so **lower is better**.
> 2. *(Done)* In 10 such incidents, staying quiet ends small 6 times and spreads 4 times.
> 3. Total cost of all 10 quiet incidents = ______
> 4. Average cost per incident = ______
> 5. Which choice is cheaper on average, and what is wrong with "it will probably blow over"?

> [!check]- Answer & Why  
> 3. $6 \times 20{,}000 + 4 \times 150{,}000 = 720{,}000$  
> 4. $720{,}000 \div 10 = 72{,}000$  
> 5. Announcing is cheaper by **$12,000 on average** ($60,000 against $72,000), and its cost is certain.
>
> The director is right that staying small is the most likely result. The error is treating $20,000 as the cost of staying quiet, which leaves out the 4 expensive cases.
>
> Cost is also not the only issue. Guests need to know their rooms are gone, whatever the average says.

### Boundary Conditions & Failure Modes

**The chance is shaky.** Dana's "7 in 10" is a judgment, not a measurement. At 6 in 10, the average falls to $4,000, below the offer. The two choices are equal at 65 in 100. Test nearby numbers before relying on the answer, and ask whether the person estimating gains if you choose one way.

**A result is missing.** Dana might win and still be unable to collect. That is a third result, and it needs its own count and money score.

**Money alone misses something.** Waiting, stress, lost future work or a matter of principle may count. Score them in money-equivalent terms where you honestly can.

**One loss would be ruinous.** An average can look good while one of the results is something you could not recover from. A business with many separate, similar disputes can rely on the average more than a person with one.

**The other person is not arguing about arithmetic.** If Dana feels insulted, a correct $5,000 figure may not move her. Likewise, a manager whose bonus depends on "never backing down" may reject it. The calculation informs a decision but does not guarantee agreement.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> Priya is owed $20,000 and is offered $9,000 to settle. Court costs her $4,000, win or lose. Her chance of winning the full $20,000 is 60%. If she loses, she gets nothing.
>
> What is suing worth on average? How does the offer compare? Will Priya win if she sues?

> [!check]- Answer & Why  
> Net results are $16,000 for a win and −$4,000 for a loss. In 10 cases:
>
> $$
> \frac{6 \times 16{,}000 + 4 \times (-4{,}000)}{10} = 8{,}000
> $$
>
> The offer is **$1,000 above** the average and is certain. On money and caution, settling looks better, even though the most likely court result is $16,000. Someone who can afford the loss might still sue for a reason such as principle or a real preference for the chance at $16,000.
>
> Nobody can say whether Priya will win. We expect wins in about 6 of 10 such cases, and she has one.

> [!question] Transfer: a risky reorganization  
> A vice president has sign-off authority to merge two support teams. An earlier merger at the company failed when staff quit. All figures below already include costs and are compared with leaving things as they are.
>
> - Full merger, 5 in 10: gain $400,000
> - Full merger, 3 in 10: nothing improves, lose $100,000
> - Full merger, 2 in 10: key staff quit, lose $500,000
> - Smaller change: sure gain of $50,000
>
> Find the full merger's average. Would a cautious choice of the smaller change be a mistake?

> [!check]- Answer & Why
>
> $$
> \frac{5 \times 400{,}000 + 3 \times (-100{,}000) + 2 \times (-500{,}000)}{10} = 70{,}000
> $$
>
> The full merger averages $70,000, which is $20,000 more than the smaller change. Its most likely result, a $400,000 gain, greatly overstates that value.
>
> Choosing the sure $50,000 need not be a mistake. It gives up $20,000 on average to avoid the losses, including a 2-in-10 chance of losing $500,000.
>
> Also check where the counts came from. The vice president can approve the merger, but approval does not keep staff from leaving. People without sign-off authority, such as trusted team leads, may strongly affect the real chances.

### Retention Anchors

**Decision trigger:** when you hear "we'll probably win" or "it will probably be fine", ask: *What happens the other times, and what does it cost?*

**Procedure:**

1. Score every result as money gained or lost after costs.
2. Convert chances into counts out of 10 (or out of 100 for figures such as 65%).
3. Multiply each result by its count and add.
4. Divide by the number of tries.
5. Compare with the sure option, then check whether you can bear the bad results.

**Invariants:** the counts add up to the number of tries. The average cannot be above the best result or below the worst.

**Error traps:**

- Treating the most likely result as the average value.
- Treating "70% chance" as "will happen".
- Forgetting costs paid even when you lose.
- Expecting the average to be what you actually receive.
- Calling someone irrational for paying something to get certainty.
