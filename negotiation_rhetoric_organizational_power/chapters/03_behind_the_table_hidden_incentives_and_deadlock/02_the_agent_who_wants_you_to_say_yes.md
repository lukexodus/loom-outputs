## The Agent Who Wants You to Say Yes

### Advance Organizer

**Where you are:** Chapter 3 is about incentives that shape a negotiation without being discussed. The last unit showed that a firm's interest and a decision-maker's personal interest can differ. This unit looks at the person bargaining **for you**.

**Two refreshers:**

- Your **BATNA** (best alternative to a negotiated agreement) is what you will actually do if this deal does not happen.
- In *The Deal Both Firms Wanted and Nobody Signed*, a deal could help a firm and still be unattractive to the individual who had to push it through.

**The problem solved:** Your own representative says, "Take the offer." You need to know when that advice may lean toward their interest, and what to check before following it.

> [!question] Entry Prediction  
> Dana is selling a house. The talks are stuck: the buyer offers 300,000, and Dana is asking 310,000. Marco, who sells the house on her behalf, earns a **commission** (a share of the sale price, paid only if it sells) of 3%.
>
> 1. If Dana holds out and gets 310,000, how much extra does Marco earn?
> 2. What do you predict he will advise, and why?

> [!check]- Answer & Why
>
> 1. Marco earns $0.03 \times 10{,}000 = 300$ extra.
> 2. He is likely to lean toward "take it" **if** getting the extra 10,000 would cost him more than 300 in time, effort, and risk of losing the sale.
>
> **Why:** Dana receives most of the improvement. Marco receives a small slice of it but does much of the extra work.

### Concrete-to-Abstract Model

#### The case: a stalled sale

Marco tells Dana, "This is a solid offer. I wouldn't push it." First compare the two prices, ignoring other fees.

| Sale price | Marco gets (3%) | Dana gets (97%) |
| --- | --- | --- |
| 300,000 | 9,000 | 291,000 |
| 310,000 | 9,300 | 300,700 |
| **Difference** | **300** | **9,700** |

Both like a higher price. But a higher price is not free: they have to wait for it.

Suppose holding out takes two more months and leads to one of two results:

- 6 times out of 10, a sale at 315,000
- 4 times out of 10, this buyer is gone and the house sells at 295,000

The weighted average price is $0.6 \times 315{,}000 + 0.4 \times 295{,}000 = 307{,}000$, which is 7,000 more than today's offer.

Waiting also costs each of them something. Dana pays 2,000 more to keep owning the house (loan interest, utilities). Marco spends time and advertising money that he values at 800.

| Effect of waiting | Dana | Marco |
| --- | --- | --- |
| Share of the extra 7,000 | +6,790 | +210 |
| Own cost of waiting | −2,000 | −800 |
| **Result** | **+4,790: wait** | **−590: settle** |

Nobody has lied. The same facts produce opposite best choices.

#### The structure

```mermaid
flowchart TD
    P["Principal: Dana<br/>lives with the result"] -->|hires| A["Agent: Marco<br/>bargains for Dana"]
    A <-->|bargains| B["Buyer"]
    K["Marco knows the market<br/>better than Dana"] --> A
    I["Marco weighs<br/>3% of gain against his cost"] --> A
    A -->|advises: settle| P
    C["Dana should weigh<br/>97% of gain against her cost"] --> P
```

Two terms name what you just saw.

- **Principal and agent:** The **principal** is the person whose outcome is at stake. The **agent** is the person acting on the principal's behalf. Dana is the principal; Marco is the agent. The same pair appears when a company uses a lawyer, a recruiter, a project lead, or a public relations firm.
- **Information asymmetry:** One person knows something that matters and that the other does not know or cannot easily check. Marco has a better sense of whether a higher offer will arrive.

The two work together. Different payoffs give Marco a reason to lean one way. His better information makes that lean hard for Dana to notice. The commission rate may be fully disclosed. What stays hidden is what it does to the choice between settling and waiting.

#### The invariant: compare each person's own gain and cost

Let $s$ be the agent's share, $G$ the expected extra price from waiting, $C_A$ the agent's cost of waiting, and $C_P$ the principal's cost.

- The agent gains by waiting only if $sG > C_A$.
- The principal gains by waiting only if $(1-s)G > C_P$.

So they disagree, with the principal preferring to wait, when:

$$
\frac{C_P}{1-s} < G < \frac{C_A}{s}
$$

For Dana's sale, the lower edge is $2{,}000 / 0.97 \approx 2{,}062$. The upper edge is $800 / 0.03 \approx 26{,}667$. Marco needs a far larger improvement than Dana does before waiting pays.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 680 190" width="100%" role="img" aria-label="(svg_diagram) Number line of expected extra price. Below 2,062 both prefer to settle. From 2,062 to 26,667 Dana prefers to wait and Marco to settle. Above 26,667 both prefer to wait. This sale sits at 7,000, inside the disagreement zone.">  
 <title>(svg_diagram) Where Dana and Marco disagree about waiting</title>  
 <rect x="40" y="70" width="41" height="30" fill="currentColor" opacity="0.12" />  
 <rect x="81" y="70" width="492" height="30" fill="`#d97706`" opacity="0.35" />  
 <rect x="573" y="70" width="67" height="30" fill="currentColor" opacity="0.12" />  
 <line x1="40" y1="100" x2="650" y2="100" stroke="currentColor" stroke-width="2" />  
 <line x1="40" y1="70" x2="40" y2="106" stroke="currentColor" />  
 <line x1="81" y1="70" x2="81" y2="106" stroke="currentColor" />  
 <line x1="573" y1="70" x2="573" y2="106" stroke="currentColor" />  
 <line x1="60" y1="36" x2="60" y2="68" stroke="currentColor" />  
 <g fill="currentColor" font-size="14" font-family="sans-serif" text-anchor="middle">  
 <text x="70" y="28">Both settle</text>  
 <text x="327" y="60">Dana: wait. Marco: settle.</text>  
 <text x="607" y="60">Both wait</text>  
 <text x="40" y="120">0</text>  
 <text x="81" y="120">2,062</text>  
 <text x="573" y="120">26,667</text>  
 <text x="180" y="154">This sale: 7,000</text>  
 <text x="340" y="182">Expected extra price from waiting (G)</text>  
 </g>  
 <circle cx="180" cy="100" r="6" fill="currentColor" />  
 <line x1="180" y1="106" x2="180" y2="138" stroke="currentColor" />  
</svg>

In *Reading the Other Side's Exits*, you asked what the other party would do without a deal. Ask the same about your own agent. With no sale, Marco gets no fee. His no-deal consequence is different from Dana's, even though they sit on the same side of the table.

**Field evidence:** Economists Steven Levitt and Chad Syverson compared Chicago-area home sales and found that agents selling their **own** homes waited about 10 days longer and got about 4% more than when selling comparable homes for clients. This fits the model. It shows a pattern across many sales, not the motive of any particular agent.

### Worked → Faded Practice + Misconception Repair

#### Worked example: a stuck reorganization

Lena, a division head, asks Raj to negotiate the merger of two support teams. The team leads will accept a version today that saves 400,000 a year. Raj reports to Lena and earns a bonus of 2% of the first year's savings.

Two more months of talks have a 5-in-10 chance of reaching 500,000 in savings and a 5-in-10 chance of staying at 400,000. Delay costs the company 20,000. It costs Raj 3,000, the value he puts on postponing his next assignment. Count the first year only.

| Step | Calculation | Why this step |
| --- | --- | --- |
| 1. Name the roles | Lena acts for the company (principal here); Raj is the agent | Fix whose outcome you are judging |
| 2. Find the expected gain | $450{,}000 - 400{,}000 = 50{,}000$ | Compare waiting with what is available now |
| 3. Company's result | $0.98 \times 50{,}000 - 20{,}000 = +29{,}000$ | Subtract the bonus share and delay cost |
| 4. Raj's result | $0.02 \times 50{,}000 - 3{,}000 = -2{,}000$ | Use only what reaches or burdens Raj |
| 5. Predict | Raj leans toward signing now | His result and the company's have opposite signs |
| 6. Check the inputs | Ask what the "5 in 10" rests on; ask a team lead what is still open | Raj knows more than Lena about the talks |

The reporting line says Raj works for Lena. It does not say that they gain from the same choices. Telling him "we're on the same team" leaves his −2,000 unchanged.

#### Faded example: your turn

> [!question] Complete the prediction  
> A client is offered 90,000 to settle a dispute. Her lawyer works for a **contingency fee** (a share paid only if the client receives money) of 30%.
>
> Continuing has a 5-in-10 chance of 150,000 and a 5-in-10 chance of 60,000. It costs the lawyer 25,000 in work and the client 2,000 in time and strain.
>
> **Given:** the weighted average of continuing is 105,000, so $G = 15{,}000$.
>
> **You complete:** each person's result, the likely advice, and one thing the client should check.

> [!check]- Answer & Why
>
> - **Client:** $0.70 \times 15{,}000 - 2{,}000 = +8{,}500$, so continuing is better on average.
> - **Lawyer:** $0.30 \times 15{,}000 - 25{,}000 = -20{,}500$, so settling is much better for the lawyer.
> - **Prediction:** The lawyer is likely to lean toward settling.
> - **Check:** Ask how many similar cases led to the higher and lower results.
>
> **Why:** A large share does not remove the difference when the agent carries a large cost of continuing. The client might still reasonably settle if ending up with only 60,000 would cause serious hardship, because an average does not show how badly a low result would hurt.

#### Misconception repair

**Misconception 1: "Someone paid a percentage wants exactly what I want."**

A percentage gives you a shared direction on price, other things being equal. It does not give you the same trade-off between price and time. Marco likes 310,000 more than 300,000, but not necessarily enough to work two more months for it.

**Misconception 2: "A hidden incentive means my agent is dishonest."**

Change one fact in Dana's sale: the chance of 315,000 is only 1 in 10. The weighted average becomes 297,000, below today's offer. Now Dana and Marco should **both** settle.

Marco says "take it" in either situation, so the sentence alone cannot tell you which one you are in. The incentive is a reason to check the advice. It is not proof that the advice is wrong or that he is lying. He may sincerely believe it, and he may be right.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> In two or three sentences, explain how an honest agent paid by percentage can advise a principal to settle too early.

> [!check]- Answer & Why  
> A strong answer links three things: the agent receives only a share of any improvement, the agent bears a separate cost of pursuing it, and the principal cannot easily check the agent's view of the chances. The agent's judgment can lean toward settling without any deliberate falsehood.
>
> **Why all three matter:** The share and cost create the difference in payoffs. The information gap lets that difference affect the decision unnoticed.

> [!question] 2. Apply it to a crisis  
> After a product fault, a company hires an outside public relations firm to negotiate a remedy with a customer group. The firm receives a flat 50,000 **when a joint statement is signed**, whatever its terms.
>
> The firm writes: "The window is closing. We strongly advise signing Friday." More talks might win terms that cost the company much less, but would occupy the firm for another month.
>
> a. Who is the principal, and who is the agent?  
> b. Which way might the firm's advice lean?  
> c. What is observed, and what still needs checking?  
> d. How might the lean change if the firm were instead paid a fixed fee every month, and each extra month were profitable for it?

> [!check]- Answer & Why  
> **a.** The company is the principal and the firm is its agent. The customer group is the other side.
>
> **b.** The lean is toward signing Friday. The firm's share of better terms is zero $(s=0)$, while another month costs it effort. A damaged relationship or reputation could still give it some reason to care about the terms.
>
> **c.** You observe that the firm advises signing and says time is short. You do not yet know that the window is closing. Ask what happens after Friday, who said so, and whether it can be verified. Compare the cost of delay, including harm to customers, with the likely improvement in terms.
>
> **d.** The lean could reverse toward longer talks, because each month now earns the firm money. The advice "we need more time" would need the same checking.
>
> **Why:** Predict advice from what reaches the agent and what burdens the agent. The job title "our representative" does not tell you either one.

### Retention Anchors

**Core primitives**

- **Principal:** the one whose outcome is at stake.
- **Agent:** the one acting on the principal's behalf.
- **Information asymmetry:** one knows relevant facts that the other cannot easily see or check.
- **The 3% test:** of an extra 10,000, only 300 reaches the agent.

**Causal edges**

- Small share of the gain + meaningful cost of waiting → lean toward settling.
- Different payoffs + better information → advice that can steer the principal unnoticed.
- Payment for time spent → possible lean toward taking longer.
- Suspected lean → check the chances, gains, costs, and deadline.

**Boundary conditions**

- An agent does not always favor settling too early. If waiting costs the agent little and the principal a lot, the disagreement can run the other way.
- Reputation, repeat business, professional duty, and care for the client can reduce the pull of the immediate payment.
- A weighted average is not the whole decision when one bad outcome would be severe.
- A lean is a prediction about advice. It does not establish dishonesty or show that settling is wrong.
