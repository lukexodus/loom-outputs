## The Fiscal Multiplier

### Advance Organizer

**Goal.** Given a change in government spending, estimate how much total output (GDP) changes, and say which conditions could make your estimate wrong.

**Use this procedure when** someone claims that a spending plan will "add $X to the economy", or that a spending cut will "save $X with little harm".

**Refreshers**

- **Canada and Greece:** two governments tightened their budgets, and the surrounding conditions helped decide how much the economy suffered.
- **Reading formulas:** say each symbol in words, substitute numbers, then check that the result makes sense.

**Start with a concrete case.** A government pays a construction firm $100m to repair roads, money it would not otherwise have spent. The firm pays workers and suppliers. They buy lunches, haircuts and furniture. Those sellers now have extra income, and they spend some of it too.

> [!question] Entry Prediction  
> By how much does total output rise: exactly $100m, more, or less? Write down your answer and one reason.

> [!check]- Answer & Why  
> **It could be more or less.** The road work itself is $100m of output, and later purchases can add to it. But if the economy is already busy, or other policymakers push the opposite way, the repairs can displace other production and the total rises by less than $100m.
>
> "A dollar spent adds a dollar" counts only the first purchase and ignores everything that happens next.

### Conceptual Why: The Chain

One person's spending is another person's income. The **re-spending chain** is the sequence of purchases set off by the first one.

The chain fades because part of each round leaves it. These exits are called **leakages**:

- **Taxes:** the government takes a share of the new income.
- **Saving:** households keep a share of what is left after tax.
- **Imports:** a share of their spending buys goods made abroad, which adds to another country's output.

```mermaid
flowchart TD
    G["Government buys 100 of road repair"] --> Y["Someone earns new income"]
    Y -->|"tax share"| T["Leaves as tax"]
    Y -->|"after tax"| D["Take-home income"]
    D -->|"saved share"| S["Leaves as saving"]
    D -->|"spent share"| C["Household spending"]
    C -->|"import share"| M["Leaves as imports"]
    C -->|"local share"| L["Buys local output"]
    L -->|"next round, smaller"| Y
```

The **fiscal multiplier** is the change in total output per dollar of change in government spending, compared with what would have happened otherwise:

$$
\text{multiplier}=\frac{\text{change in GDP}}{\text{change in government spending}}
$$

### Worked Example, Part 1: Follow the Rounds

The government spends $100m. Out of each extra dollar of income:

- 20% goes in tax ($t=0.20$).
- 25% of take-home income is saved ($s=0.25$).
- 40% of household spending goes on imports ($m=0.40$).

**Step 1. Find the share passed to the next round.** Call it $c$.

$$
c=(1-t)\times(1-s)\times(1-m)=0.80\times0.75\times0.60=0.36
$$

*Why multiply?* Each leak applies only to what survived the one before. From $100: tax takes $20, leaving $80. Saving takes $20, leaving $60. Imports take $24, leaving **$36** for local sellers.

**Step 2. Add up the rounds.**

| Round | New local output ($m) | Running total ($m) |
| --- | --- | --- |
| 1 (road repair) | 100.00 | 100.00 |
| 2 | 36.00 | 136.00 |
| 3 | 12.96 | 148.96 |
| 4 | 4.67 | 153.63 |
| 5 | 1.68 | 155.31 |

*Why does the total settle?* Each round is only 36% of the one before, so later rounds become tiny.

**Step 3. Get the shortcut.** Let $K$ be the total output from $1 of first spending. It is that first dollar, plus a smaller copy of the whole chain that starts with $c$ dollars:

$$
K=1+cK \quad\Rightarrow\quad K(1-c)=1 \quad\Rightarrow\quad K=\frac{1}{1-c}
$$

In words: **one divided by the share that leaks out of each round.** This is the **simple multiplier**.

Here $K=1/0.64=1.5625$, so the total is about **$156m**.

**Step 4. Check it.** When the chain ends, all of the original $100m should have leaked out. Total income is $156.25m:

- Tax: $0.20\times156.25=31.25$
- Saving: $0.25\times125=31.25$
- Imports: $0.40\times93.75=37.50$

These add to **100**. ✓

### Worked Example, Part 2: Adjust for Real Conditions

The simple multiplier assumes that every order is met with *extra* production and that nobody else responds. Check both.

**Step 5. Is there idle capacity?** Idle capacity means unemployed workers and unused machines. Without it, a road firm has to pull workers off other jobs, or raise its prices. Higher prices raise money (nominal) GDP without raising real output.

Let $a$ be the share of the extra demand that becomes extra real output. Suppose $a=0.8$.

**Step 6. Does another policy push back?** The **central bank**, the public body that steers interest rates, may raise rates to restrain prices. That discourages private borrowing and spending. (How it does this belongs to Econ 02.)

Let $o$ be the share of the boost that gets cancelled. Suppose $o=0.25$.

**Step 7. Combine.**

$$
\text{adjusted multiplier}\approx\frac{a\times(1-o)}{1-c}=0.8\times0.75\times1.5625\approx0.94
$$

The $100m programme raises real output by about **$94m**. The chain alone said $156m.

This adjustment is a **rough teaching tool**. In real work, $a$ and $o$ are uncertain judgements, so try a range of values.

### The Multiplier Is Not a Constant

Here is the same $100m in three illustrative economies, each with $t=0.20$ and $s=0.25$:

| Conditions | $m$ | $a$ | $o$ | Output rise |
| --- | --- | --- | --- | --- |
| Deep slump, few imports, no pushback | 0.10 | 1.0 | 0 | about $217m |
| Worked example | 0.40 | 0.8 | 0.25 | about $94m |
| Boom, many imports, strong pushback | 0.60 | 0.3 | 0.5 | about $20m |

**What the evidence says.** A study of 44 countries found that the effect of government spending depends heavily on features such as a country's openness to trade and its exchange rate system. Multipliers were smaller in economies more open to trade. They were fairly large where the exchange rate was held fixed, and zero where it floated freely, a gap largely traced to how central banks responded. These are group averages, not a number to copy onto a particular country. [nber](https://www.nber.org/papers/w16479)[nber](https://www.nber.org/digest/mar11/country-characteristics-determine-effects-fiscal-stimulus)

The size is also disputed. In advanced economies, Blanchard and Leigh found that larger planned budget cuts went with weaker growth than forecast, especially early in the crisis that followed 2008. This suggests forecasters had assumed multipliers that were too small. Economists writing for the European Central Bank later agreed the effect had been underestimated, but concluded that the true multiplier stayed below 1 even at the height of the crisis. [econpapers.repec.org](https://econpapers.repec.org/RePEc:aea:aecrev:v:103:y:2013:i:3:p:117-20)[ecb.europa.eu](https://www.ecb.europa.eu/press/research-publications/resbull/2018/html/ecb.rb180905.bg.html)

### Faded Example

> [!question] Fill the missing steps  
> A government spends an extra $70m on school repairs. $t=0.20$, $s=0.25$, $m=0.50$. There is some idle capacity ($a=0.9$), and the central bank holds interest rates steady.
>
> 1. From $100 of new income, take-home pay is $80. Household spending is ____ and local sellers receive ____. So $c=$ ____.
> 2. Simple multiplier $=1/(1-c)=$ ____, so the chain total is ____.
> 3. $o=$ ____. The adjusted output rise is ____, giving a multiplier of ____.
> 4. Leak check on the unadjusted chain: tax + saving + imports $=$ ____.

> [!check]- Answer & Why
>
> 1. Spending is $60 and local sellers receive $30, so $c=0.30$. Half of household spending leaks abroad.
> 2. $1/0.70\approx1.43$, and $70\times1.43\approx$ **$100m**.
> 3. $o=0$, because rates are held steady and nothing is said about any other pushback. Output rises $0.9\times100=$ **$90m**, a multiplier of about **1.29**.
> 4. Tax 20 + saving 20 + imports 30 = **70**, which matches the first spending.
>
> The multiplier is still above 1 despite heavy imports, because there is spare capacity and no offset.

### Boundary Conditions & Failure Modes

| What goes wrong | Why the shortcut misleads | Repair |
| --- | --- | --- |
| Adding the leak rates: $0.20+0.25+0.40$ | Each rate has a different base | Multiply the surviving shares |
| The first purchase is imported | Round 1 is not local output | Start the chain with the local part only |
| The money is handed to households, not used to buy something | Some leaks before any output is bought | Start counting at their first local purchase |
| The economy is at full capacity | Extra orders mostly displace output or raise prices | Use a low $a$ |
| Another government body cuts at the same time | The net push is smaller than announced | Count the combined change against the baseline |
| Households expect tax rises to pay for the plan and save more | $s$ changes because of the policy | Raise $s$ and recalculate |
| A large multiplier is treated as proof of a good project | More output is not the same as enough value | Still run the cost–benefit test |

**Cuts run the chain in reverse.** A spending cut removes someone's income, which reduces their spending, and so on. Do not assume a cut has the same multiplier as an earlier increase: capacity, imports and the central bank's room to respond may all differ.

### Exit Check (Unassisted Problem & Transfer)

> [!question] 1. Unassisted problem  
> During a slump, a government cuts purchases of local services by $30bn. $t=0.25$, $s=0.20$, and one third of household spending is on imports. Assume $a=1$. Lower interest rates from the central bank cancel 20% of the effect. How far does real output fall, and what is the multiplier?

> [!check]- Answer & Why
>
> - $c=0.75\times0.80\times\tfrac{2}{3}=0.40$
> - Simple multiplier: $1/0.60\approx1.67$, so the chain removes $50bn.
> - Adjust: $50\times1\times(1-0.20)=$ **$40bn fall**.
> - Multiplier: $40/30\approx$ **1.33**.
>
> The budget improves by less than $30bn once lost income reduces tax receipts. The next unit examines what this does to the debt-to-GDP ratio.

> [!question] 2. Transfer: an industrial policy claim  
> During a boom, a ministry plans to buy $10bn of solar panels, 80\% of them imported. It says: "The multiplier is 1.5, so GDP will rise by $15bn." Use $c=0.36$, $a=0.5$ and $o=0.25$. Evaluate the claim.

> [!check]- Answer & Why
>
> - Only **$2bn** of the first purchase is local output.
> - Simple chain: $2\times1.5625=3.125$ bn.
> - Adjust: $3.125\times0.5\times0.75\approx$ **$1.2bn**, a multiplier of about **0.12** on the $10bn.
>
> The claim borrows a number without checking the conditions behind it. It ignores the import leak in round 1, the busy economy and the offset.
>
> This does not show that the purchase is bad. Cleaner power may bring an external benefit. The case has to rest on that benefit compared with the cost, including the cost of raising the funds.

### Retention Anchors

**Decision triggers**

- "This spending will add $X": ask where each round leaks.
- "The multiplier is 1.5": ask in which economy, under what conditions and compared with what baseline.

**Procedure**

1. Find the local part of the first purchase.
2. Compute $c=(1-t)(1-s)(1-m)$.
3. Apply $1/(1-c)$.
4. Adjust for idle capacity and offsets.
5. State a range and the assumption that matters most.

**Invariants**

- In the completed simple chain, total leakages equal the first injection of spending.
- With everything else unchanged, more leakage, less idle capacity or more offset means a smaller multiplier.

**Error traps**

- "A dollar adds exactly a dollar."
- "The multiplier is a fixed number."
- "A multiplier above 1 means the project is worth it."
