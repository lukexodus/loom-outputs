## What Stops Banks Lending Without Limit?

### Advance Organizer

You have seen that a bank creates a new deposit when it makes a loan. You have also seen that banks pay *each other* in **reserves**, which are money in accounts at the central bank.

That raises an obvious problem. If a bank can create money by typing a number into your account, why doesn't it type forever?

The answer tells you what a central bank can and cannot make happen. It bought enormous amounts of assets after the 2008 financial crisis and raised interest rates sharply in 2022. Those actions work through different limits.

**Two quick refreshers**

- A loan is an IOU that charges interest, and **default** means the borrower fails to pay as promised.
- When a payment moves from one bank to another, the paying bank must hand over reserves.

**Four new ideas:** bank capital, capital requirement, creditworthy loan demand, and policy interest rate.

> [!question] Entry Prediction  
> Between mid-2008 and mid-2014, the US central bank (the Federal Reserve, or "the Fed") increased bank reserves about **60-fold**.
>
> What do you think happened to broad money over the same period?
>
> - **A.** It also rose about 60-fold.
> - **B.** It rose, but by only about half.
> - **C.** It did not change at all.
>
> Commit to one answer and give a one-sentence reason.

> [!check]- Answer & Why  
> **B.** Reserves went from roughly $45 billion to roughly $2.8 trillion, while broad money rose only about 50%.
>
> If reserves mechanically set the amount of money, the two should have grown together. Something else must limit lending. A is the natural guess if you picture reserves as raw material that banks automatically turn into loans.

---

### Intuition to Formalism

#### Step 1: One bank, concretely

Harbor Bank is an invented bank. Its **balance sheet** lists what it owns (assets) and what it owes (liabilities). Figures are in millions of dollars.

| What Harbor owns |  | What Harbor owes, and what is left |  |
| --- | --- | --- | --- |
| Reserves | 20 | Deposits (owed to customers) | 108 |
| Loans (IOUs from borrowers) | 100 | **Bank capital** | **12** |
| **Total** | **120** | **Total** | **120** |

**Bank capital** is the bank's net worth: what it owns minus what it owes. It is the owners' stake.

$$
\text{Capital} = 120 - 108 = 12
$$

Capital is **not** a pile of cash in a vault. Reserves are something the bank *has*. Capital measures how much of the bank's assets would be left for the owners after all debts.

Capital matters because it takes losses first. If a loan goes bad, the bank still owes its depositors the same amount, so the owners' stake shrinks.

#### Step 2: The rule on capital

A **capital requirement** is a rule that a bank's capital must be at least a set fraction of its assets.

We will use a simplified rule: **capital must be at least 10% of loans.** Real rules count riskier assets more heavily. The international standard, called Basel III, sets a minimum of 8% of this risk-adjusted total, plus extra cushions.

Harbor has 12 of capital, so the most it can lend is:

$$
\frac{12}{0.10} = 120
$$

It currently lends 100, so it has room for 20 more. Will it use that room?

#### Step 3: The borrowers

A bank cannot lend to nobody. **Creditworthy loan demand** is the amount of borrowing wanted by people and firms who:

1. want to borrow at the current interest rate, **and**
2. look likely enough to repay that the bank will accept them.

Both conditions matter. A person who badly wants money but cannot repay it does not count.

Suppose that at a 5% loan rate, creditworthy borrowers want to owe Harbor exactly 100. The capital rule would allow 120, but there are no good borrowers for the extra 20. **Demand is what stops Harbor here.**

The limit that actually stops you is called the **binding constraint**. The other limit still exists, but you have not reached it.

---

#### Worked Example A: Loan losses

**Event:** A borrower who owes 4 defaults, and Harbor recovers nothing.

**Step 1: Remove the worthless loan.** Harbor "writes it off", meaning it stops counting it as an asset. Loans fall from 100 to 96.

**Step 2: Find who bears the loss.** Depositors are still owed 108. Capital therefore falls from 12 to 8.

Notice that the default did **not** destroy any deposits. The money created by that loan was spent and is still in someone's account. *Repayment* destroys money; *default* destroys capital.

**Step 3: Recalculate the ceiling.**

$$
\frac{8}{0.10} = 80
$$

**Step 4: Compare the limits.** Borrowers still want 100, but the rule allows 80. **Capital now binds.**

**Step 5: Adjust.** Harbor has 96 of loans, which is 16 too many. One way to comply is to collect repayments and not lend that money out again.

|  | Before default | After default | After shrinking |
| --- | --- | --- | --- |
| Reserves | 20 | 20 | 20 |
| Loans | 100 | 96 | 80 |
| Deposits | 108 | 108 | 92 |
| Capital | 12 | 8 | 8 |

The 16 of repayments removes 16 of deposits, so broad money falls. (We assume the repayments come from Harbor's own depositors.)

Harbor could instead raise 1.6 of new capital from owners, since 96 of loans needs 9.6. It could also rebuild capital over time by keeping its profits.

**The causal point:** under a 10% rule, each 1 of lost capital removes 10 of *lending capacity*.

---

#### Worked Example B: A higher policy rate

The **policy interest rate** is a very short-term interest rate that the central bank sets or steers. It anchors what it costs banks to borrow reserves, and what they can earn by holding them.

When it rises, banks' costs and alternatives change, so loan rates usually rise too, though not always one-for-one.

**One household first.** A family earns $40,000 a year and wants a $200,000 home loan. The bank requires yearly interest to be no more than 25% of income, which is $10,000. To keep the arithmetic simple, ignore repaying the principal.

| Loan rate | Yearly interest | Passes the test? |
| --- | --- | --- |
| 3% | $6,000 | Yes |
| 7% | $14,000 | No |

The family's income and wishes are the same, but at 7% this loan is no longer creditworthy. The most it could now borrow is $10,000 ÷ 0.07, or about $143,000.

**Now the whole bank.** Start again from healthy Harbor, with loans of 100 and capital of 12.

1. The policy rate rises, and Harbor's loan rate goes from 5% to 8%.
2. Creditworthy demand falls from 100 to 70.
3. The capital ceiling is still 120, so **demand binds**.
4. Old loans do not vanish overnight. Suppose 20 is repaid this year and only 8 of new loans are made.
5. Loans fall by 12, from 100 to 88. Deposits fall by 12, from 108 to 96.

Lending has not stopped. It is just slower than repayment.

---

#### Step 4: The picture

In the diagram, the downward line shows creditworthy demand at each loan rate. Each vertical line is a capital ceiling. **At a given loan rate, lending heads toward whichever limit you hit first, moving from left to right.**

**Figure (svg_diagram): Which limit does Harbor hit first?**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 360" role="img" style="max-width:100%;height:auto">  
<title>Loan demand and capital ceilings (svg_diagram)</title>  
<rect x="0" y="0" width="640" height="360" fill="`#ffffff`" />  
<line x1="80" y1="300" x2="600" y2="300" stroke="`#222222`" stroke-width="2" />  
<line x1="80" y1="300" x2="80" y2="40" stroke="`#222222`" stroke-width="2" />  
<line x1="80" y1="170" x2="340" y2="170" stroke="`#999999`" stroke-dasharray="3 4" />  
<line x1="80" y1="92" x2="210" y2="92" stroke="`#999999`" stroke-dasharray="3 4" />  
<line x1="427" y1="45" x2="427" y2="300" stroke="`#b42318`" stroke-width="3" />  
<line x1="253" y1="45" x2="253" y2="300" stroke="`#b42318`" stroke-width="3" stroke-dasharray="8 5" />  
<line x1="167" y1="66" x2="513" y2="274" stroke="`#1d4ed8`" stroke-width="3" />  
<line x1="123" y1="118" x2="383" y2="274" stroke="`#1d4ed8`" stroke-width="3" stroke-dasharray="8 5" />  
<circle cx="340" cy="170" r="6" fill="`#111111`" />  
<circle cx="210" cy="92" r="6" fill="`#111111`" />  
<circle cx="210" cy="170" r="6" fill="`#111111`" />  
<circle cx="253" cy="170" r="6" fill="`#111111`" />  
<g font-family="sans-serif" font-size="13" fill="`#111111`">  
<text x="348" y="163" font-weight="bold">A</text>  
<text x="216" y="85" font-weight="bold">B</text>  
<text x="192" y="190" font-weight="bold">C</text>  
<text x="261" y="163" font-weight="bold">D</text>  
<text x="434" y="55" fill="`#b42318`">ceiling 120</text>  
<text x="260" y="55" fill="`#b42318`">ceiling 80</text>  
<text x="505" y="262" fill="`#1d4ed8`">demand</text>  
<text x="270" y="288" fill="`#1d4ed8`">weaker demand</text>  
<text x="52" y="174">5%</text>  
<text x="52" y="96">8%</text>  
<text x="202" y="318">70</text>  
<text x="245" y="318">80</text>  
<text x="330" y="318">100</text>  
<text x="417" y="318">120</text>  
<text x="230" y="345">Total loans (millions of dollars)</text>  
<text x="20" y="28">Loan interest rate</text>  
</g>  
</svg>

| Point | What happened | Lending heads to | Binding limit |
| --- | --- | --- | --- |
| **A** | Starting position | 100 | Demand |
| **B** | Loan rate rises to 8% (movement *along* demand) | 70 | Demand |
| **C** | Borrowers turn cautious at 5% (demand *shifts* left) | 70 | Demand |
| **D** | Losses cut capital to 8 | 80 | Capital |

#### Step 5: The abstract rule

Let $D$ be creditworthy loan demand, $K$ be capital, and $k$ be the required capital fraction.

$$
\text{Capital ceiling} = \frac{K}{k}
$$

$$
\text{Loans head toward the smaller of } D \text{ and } \frac{K}{k}
$$

$$
\text{Change in broad money from bank lending} = \text{New loans} - \text{Repayments}
$$

```mermaid
flowchart TD
    P["Policy rate rises"] --> R["Loan rates rise"]
    R --> D["Creditworthy loan demand is lower"]
    W["Borrowers' prospects worsen"] --> D
    L["Loan losses"] --> K["Bank capital falls"]
    K --> C["Capital ceiling falls"]
    D --> M{"Which limit is smaller?"}
    C --> M
    M --> F["Compare new loans with repayments"]
    F -->|"New loans smaller"| DOWN["Broad money falls"]
    F -->|"New loans larger"| UP["Broad money rises"]
```

---

#### Now you complete one

> [!question] Faded Example: Cedar Bank  
> Cedar has reserves 20, loans 180, deposits 180, and capital 20. The requirement is 10% of loans. Creditworthy demand is 180. Then 6 of loans default with nothing recovered.
>
> 1. Before the default, the ceiling was ___, so the binding limit was ___.
> 2. After the default, loans are ___, deposits are ___, and capital is ___.
> 3. The new ceiling is ___.
> 4. The binding limit is now ___.
> 5. If Cedar complies only by not relending repayments, deposits end at ___.

> [!check]- Answer & Why
>
> 1. Ceiling **200**, so **demand** (180) bound.
> 2. Loans **174**, deposits **180**, capital **14**. The loss falls on owners, not depositors.
> 3. $14 / 0.10 =$ **140**.
> 4. **Capital**, because 140 is below demand of 180.
> 5. Loans must fall by 34, from 174 to 140, so deposits fall from 180 to **146**. Check: reserves 20 + loans 140 = deposits 146 + capital 14.

---

### First-Principles Mechanism & Misconceptions

A loan is worth making only if the bank expects to earn more from it than it costs, including likely losses. Three facts follow.

- **The new deposit can leave.** The borrower spends it, and Harbor may have to send reserves to another bank. Getting or giving up those reserves has a price tied to the policy rate.
- **The loan may not be repaid.** The deposit Harbor promised remains a debt even if the matching IOU becomes worthless.
- **The owners must have enough at stake.** The capital requirement caps lending relative to what can absorb losses.

#### Misconception 1: "Reserves times a fixed multiplier sets the money supply"

> [!question] Predict  
> A textbook shortcut says that with a 10% reserve requirement, money equals reserves × 10. In March 2020 the Fed cut the reserve requirement to **zero**. What would the shortcut predict, and did it happen?

> [!check]- Answer & Why  
> The multiplier would be 1 ÷ 0, which has no limit. Banks did not create unlimited money.

**Refute.** The 2008–2014 episode shows reserves rising about 60-fold while broad money rose about half. Some of that rise came directly from the Fed's purchases from non-banks, which created deposits without any bank loan. Japan is a second case: its central bank greatly increased reserves from 2001 to 2006, yet bank lending kept shrinking for most of that period.

**Repair.** Adding reserves does not by itself add capital or create a creditworthy borrower. In normal modern practice, the central bank steers the *price* of reserves, and lending depends on whether loans make sense at the resulting rates.

**Boundary.** Reserve rules can still matter. Some central banks, including China's, actively change reserve requirements, which can affect banks' costs and room to lend. That still does not guarantee a fixed multiple.

#### Misconception 2: "Loans create deposits, so banks can create money without limit"

> [!question] Predict  
> Harbor types a $1 billion deposit for a borrower who will probably never repay. The borrower sends it all to another bank. What goes wrong?

> [!check]- Answer & Why  
> Harbor must find $1 billion of reserves to settle the payment. It is left with an IOU that is probably worthless. When it recognizes the loss, its 12 million of capital is far too small to absorb it.

**Repair.** Typing a deposit is easy. Making a loan that will be repaid, can be funded profitably, and fits within the capital rule is the hard part.

**A related trap: "Banks just lend out savers' deposits."** The loan *creates* a deposit at the moment it is made. Deposits and reserves still matter because payments can leave the bank, but the loan is not a handover of one saver's money.

---

### Contrasting Cases

| Episode | What changed | Main limit | Result |
| --- | --- | --- | --- |
| **Japan, 1990s:** property and share prices collapsed | Loan losses weakened bank capital, and many firms wanted to repay debt | Both tightened; their relative importance is debated | Lending stalled and later shrank |
| **United States, 2022–23:** the Fed raised its policy rate from near zero to above 5% | Typical home loan rates went from about 3% to about 7% | Mainly demand, working through price | New home borrowing fell sharply |
| **Non-example:** a central bank swaps new reserves for government IOUs that banks already own | Reserves rise; capital and creditworthy demand are assumed unchanged | Whichever bound before | No automatic increase in lending |

The non-example *looks* like it should expand lending because reserves rise. In this stripped-down case, neither $D$ nor $K/k$ changes. In real life such purchases can also push down some interest rates, which could raise demand. That would work through $D$, not through a fixed multiplier.

**Diagnostic question:** did the event change borrowers, loan rates, or capital? Then ask which limit is now smaller.

---

### Exit Check (Unassisted Production)

Answer without looking back.

> [!question] 1. Mechanism recall  
> Why can one loan default reduce future lending by much more than the size of the loss, while leaving total deposits unchanged at that moment?

> [!check]- Answer & Why  
> The loss comes out of capital. Because capital must be a fraction of loans, each unit of capital supports several units of lending. With a 10% rule, losing 1 removes 10 of capacity.
>
> Deposits are unchanged because the bank still owes depositors what it owed before. Lending and deposits fall later if the bank must shrink. If it had plenty of spare capital, it might not need to shrink at all.

> [!question] 2. Discrimination  
> Name the binding limit, or explain why you cannot.
>
> - **(a)** A bank has spare capital. Loan rates jump and applications from good borrowers dry up.
> - **(b)** A bank has suffered large losses, is at its minimum capital level, and has a queue of good borrowers.
> - **(c)** A bank's reserves double. You are told nothing else.

> [!check]- Answer & Why
>
> - **(a) Demand.** The bank is allowed to lend more but lacks willing, qualified borrowers.
> - **(b) Capital.** Good borrowers exist, but the rule stops further lending.
> - **(c) Cannot tell.** Reserves reveal neither $D$ nor $K/k$. You need information about borrowers, loan rates, and capital.

> [!question] 3. Novel transfer  
> After a property bust, banks in the invented country of Veltria have total capital of 5 billion and a 10% requirement. Loans are 45 billion. Creditworthy demand is 40 billion at today's 9% loan rate.
>
> The central bank cuts its policy rate, and loan rates fall to 5%. At 5%, creditworthy demand would be 60 billion.
>
> Where was lending heading before the cut, and where is it heading after? What happens to broad money, and what binds?

> [!check]- Answer & Why  
> **Before:** the ceiling is $5 / 0.10 = 50$ billion and demand is 40. Demand binds, so lending heads down from 45 toward 40, shrinking broad money.
>
> **After:** demand is 60 but the ceiling is still 50. Capital binds, so lending can head up toward 50 and no further on current capital. Broad money from lending rises when new loans exceed repayments.
>
> The rate cut works, but only partly. It also **changes which limit binds**. More lending beyond 50 would need more capital. This assumes banks are willing to use all the room; in practice they often keep a cushion above the minimum.

> [!question] 4. Spiral link: tubs and taps  
> Over one year after a rate rise, banks make 90 billion of new loans and receive 100 billion of repayments. A reporter says, "Banks are still lending billions, so they are still adding to the money supply." Evaluate this claim.

> [!check]- Answer & Why  
> It confuses a flow with the change in a stock. New loans are the tap filling the tub, and repayments are the drain. The drain is larger by 10 billion, so bank lending **reduced** broad money by 10 billion that year.
>
> This is the loan-creates-deposit mechanism running alongside its reverse, repayment-destroys-deposit. Other sources could still change total broad money.

---

### Retention Anchors

**Primitives**

- **Bank capital:** assets minus liabilities, the owners' cushion against losses.
- **Capital requirement:** a minimum ratio of capital to assets (here simplified to loans).
- **Creditworthy loan demand:** borrowing that is both wanted and likely enough to be repaid.
- **Policy interest rate:** the short-term rate the central bank uses to steer borrowing costs.

**Causal edges**

- Loan losses → lower capital → lower ceiling → possibly less lending.
- Higher policy rate → higher loan rates → lower creditworthy demand → slower lending.
- Weaker borrower prospects → demand shifts left → slower lending.
- New loans smaller than repayments → broad money from lending falls.

**Refuted**

- ✗ Reserves × a fixed number automatically gives the money supply.
- ✗ Banks can create unlimited money because loans create deposits.
- ✗ Capital and reserves are the same thing.
- ✗ Banks simply pass savers' deposits on to borrowers.

**One-line test:** *Who wants to borrow and can repay, how much does capital allow, and which is smaller?*
