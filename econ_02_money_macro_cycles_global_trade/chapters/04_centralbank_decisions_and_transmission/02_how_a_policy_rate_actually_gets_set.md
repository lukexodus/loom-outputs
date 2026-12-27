## How a Policy Rate Actually Gets Set

### Advance Organizer

On 17 September 2019, a key US overnight interest rate jumped above the range the Federal Reserve (the US central bank) was aiming for. The Fed had not decided to raise it. Large tax payments and purchases of new government debt had pulled money out of the banking system, and cash for one-night loans ran short. The Fed responded by lending cash into the market.

So announcing a rate is not enough. A central bank needs **machinery** that keeps the market rate near its announcement.

**Where this fits:** ch04.it01 showed *why* a central bank might force rates up (Volcker accepted a recession to break inflation). This unit shows *how* a rate is steered. The next unit follows that rate outward toward prices.

**One-line refreshers**

- **Reserves (ch01.it03):** banks hold deposits at the central bank, called reserves, and use them to pay each other.
- **Volcker (ch04.it01):** from 1979 the Fed tightened hard enough to bring inflation down, at a large cost in output and jobs.

> [!question] Entry Prediction  
> A central bank pays banks 5.25% on money left with it overnight and charges 6.25% to lend to them overnight. Banks are currently lending to each other at 5.75%. The central bank then adds a **huge** amount of reserves to the system but leaves both of its own rates unchanged. Where does the bank-to-bank rate go?  
> **A.** It stays at 5.75% **B.** It falls toward 5.25% **C.** It falls toward 0% **D.** It rises toward 6.25%
>
> Commit to one and give a reason before reading on.

> [!check]- Answer & Why  
> **B.** Many banks now have spare reserves and few need to borrow, so lenders compete by accepting less. They stop near 5.25% because they can earn that at the central bank without lending to anyone. That is why C fails.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: two banks at closing time

It is late afternoon. After the day's customer payments:

- **Bank A** has ₱1 billion more reserves than it wants.
- **Bank B** is ₱1 billion short.

A can lend to B until tomorrow. The yearly interest rate on such a one-night, bank-to-bank loan is the **overnight interbank rate**.

The central bank also offers two "windows" that are open every day at posted rates:

- A **deposit window**: a bank may leave spare reserves there and earn 5.25%.
- A **lending window**: an eligible bank may borrow there at 6.25%, after handing over **collateral** (an asset the central bank can keep if the loan is not repaid).

**Worked example.** Interest rates are quoted per year, so one night earns about 1/360 of the yearly amount (a 360-day year keeps the arithmetic simple).

| Step | Calculation | Why it matters |
| --- | --- | --- |
| 1. A's fallback: deposit at central bank | $1{,}000{,}000{,}000 \times 0.0525 / 360 \approx$ ₱145,833 | A will not accept less from B |
| 2. B's fallback: borrow from central bank | $1{,}000{,}000{,}000 \times 0.0625 / 360 \approx$ ₱173,611 | B will not pay more to A |
| 3. Trade with each other at 5.75% | $1{,}000{,}000{,}000 \times 0.0575 / 360 \approx$ ₱159,722 | Both beat their fallback |

At 5.75%, A earns about ₱13,889 more than at the deposit window, and B pays about ₱13,889 less than at the lending window. Both have a reason to deal.

#### Representational: what happens outside the range?

| Rate on offer between banks | Bank A (has spare) | Bank B (is short) | Result |
| --- | --- | --- | --- |
| 5.00% | Deposits at central bank for 5.25% | Would love to borrow | No lender |
| 5.75% | Lends to B | Borrows from A | Trade happens |
| 6.50% | Would love to lend | Borrows from central bank at 6.25% | No borrower |

The deposit rate acts as a **floor** and the lending rate as a **ceiling**. The space between them is often called the **corridor**.

<!-- tapestry-visual:start id=ch04.it02.v1 -->
![A corridor with the central bank lending rate as ceiling and deposit rate as floor. The overnight rate sits near the floor, pushed down by abundant reserves.](Attachments/ch04_it02_v1.jpg)
*The floor and ceiling contain the overnight rate; plentiful reserves press it toward the floor.*
<!-- tapestry-visual:end id=ch04.it02.v1 -->

In the picture, **Ceiling: lending rate** and **Floor: deposit rate** are offers from the central bank, and the **Overnight interbank rate** moves between them. The arrow is only a metaphor. Nothing physically pushes the rate: many lenders chasing few borrowers bid it down. The walls can also leak, as you will see below.

#### The second lever: changing how many reserves exist

The central bank can change the total quantity of reserves by trading **securities** (tradable IOUs, such as government bonds) with the market. These trades are **open market operations**.

**Worked example: the central bank buys ₱50 billion of government bonds from Bank A.**

| Balance sheet | Change in assets | Change in liabilities |
| --- | --- | --- |
| Central bank | Bonds +₱50bn | Bank A's reserves +₱50bn |
| Bank A | Bonds −₱50bn, reserves +₱50bn | No change |

1. The central bank pays by **crediting** Bank A's reserve account: an electronic entry.
2. The system now holds more reserves. No banknote was needed.
3. More spare reserves means more willing lenders and fewer desperate borrowers.
4. The overnight rate tends to **fall**, but the floor still limits how far.

A sale does the reverse. A temporary version is a **repo** (a short loan made against a security, which reverses on an agreed date).

> [!question] Faded Example  
> The central bank **sells** ₱20 billion of bonds to banks. Fill in: (1) total reserves go ___; (2) the number of banks needing to borrow tends to go ___; (3) the overnight rate tends to move ___; (4) it should normally not move beyond the ___.

> [!check]- Answer & Why  
> (1) **Down**, because banks pay for the bonds with reserves. (2) **Up**, because more banks end the day short. (3) **Up**, because borrowers compete for fewer spare funds. (4) **Lending rate (ceiling)**, because an eligible bank with collateral can borrow from the central bank instead.

#### Abstract: the reserve market

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 360" role="img" aria-label="Reserve market corridor (svg_diagram)" font-family="sans-serif" font-size="13">  
<title>Reserve market corridor (svg_diagram)</title>  
<rect x="0" y="0" width="640" height="360" fill="`#ffffff`" />  
<text x="320" y="22" text-anchor="middle" fill="`#111111`" font-weight="bold">Overnight reserve market (svg_diagram)</text>  
<line x1="80" y1="310" x2="610" y2="310" stroke="`#111111`" stroke-width="1.5" />  
<line x1="80" y1="310" x2="80" y2="40" stroke="`#111111`" stroke-width="1.5" />  
<line x1="80" y1="90" x2="600" y2="90" stroke="`#b91c1c`" stroke-width="2" stroke-dasharray="7 4" />  
<line x1="80" y1="240" x2="600" y2="240" stroke="`#1d4ed8`" stroke-width="2" stroke-dasharray="7 4" />  
<text x="600" y="80" text-anchor="end" fill="`#b91c1c`">Ceiling: lending rate 6.25%</text>  
<text x="600" y="260" text-anchor="end" fill="`#1d4ed8`">Floor: deposit rate 5.25%</text>  
<path d="M90,92 L170,92 C250,92 250,238 370,238 L590,238" fill="none" stroke="`#111111`" stroke-width="3" />  
<text x="290" y="150" fill="`#111111`">Banks' demand for reserves</text>  
<line x1="200" y1="55" x2="200" y2="310" stroke="`#6b7280`" stroke-width="1.5" />  
<line x1="255" y1="55" x2="255" y2="310" stroke="`#6b7280`" stroke-width="1.5" />  
<line x1="480" y1="55" x2="480" y2="310" stroke="`#6b7280`" stroke-width="1.5" />  
<circle cx="200" cy="100" r="5" fill="`#111111`" />  
<circle cx="255" cy="165" r="5" fill="`#111111`" />  
<circle cx="480" cy="238" r="5" fill="`#111111`" />  
<text x="200" y="50" text-anchor="middle" fill="`#111111`">Scarce</text>  
<text x="262" y="50" text-anchor="middle" fill="`#111111`">Middle</text>  
<text x="480" y="50" text-anchor="middle" fill="`#111111`">Abundant</text>  
<text x="345" y="335" text-anchor="middle" fill="`#111111`">Quantity of reserves (open market operations move the vertical supply line) →</text>  
<text x="30" y="175" text-anchor="middle" fill="`#111111`" transform="rotate(-90 30 175)">Overnight rate</text>  
</svg>

This is a stylized model. Each vertical line is a possible **supply** of reserves, and the dot where it meets demand is the market-clearing overnight rate.

**Invariant rule** (for eligible banks, when the windows work smoothly):

$$
\text{deposit rate} \;\le\; \text{overnight interbank rate} \;\le\; \text{lending rate}
$$

- **Move both window rates** and the whole corridor moves.
- **Change the quantity of reserves** and the rate moves *within* the corridor.

### First-Principles Mechanism & Misconceptions

#### Why the bounds hold

Nobody knowingly takes a worse deal when a better one is open to them. The central bank can offer these better deals because it creates reserves itself: it cannot run out of its own currency to pay deposit interest or to lend against good collateral.

#### Which lever does the work?

| Situation | What holds the rate in place | How a rate increase is carried out |
| --- | --- | --- |
| Reserves kept **limited** | Quantity of reserves, adjusted often, within the corridor | Raise the window rates and keep reserves suitably limited |
| Reserves **abundant** | The deposit rate (rate sits at or near the floor) | Raise the deposit rate; no need to drain reserves first |

In the abundant case, adding or removing a modest amount of reserves barely changes the rate, because you are on the flat part of the demand line.

#### When the walls leak

- **Lenders without a deposit window.** An institution that cannot deposit at the central bank may accept *less* than the floor.
- **Borrowers who cannot or will not use the lending window.** Some lack access or collateral. Some fear that borrowing there signals trouble. They may pay *more* than the ceiling. In September 2019, one broad US overnight secured rate reached about 5.25% while the Fed's lending window for banks charged 2.75%.
- **Doubtful borrowers.** If lenders suspect a bank is insolvent, not merely short of cash, they charge it more or refuse.

#### Three misconceptions

**1. "The central bank dictates every interest rate."**

- *Predict:* if the overnight rate is 5.75%, must a five-year business loan be 5.75%?
- *Refute:* no. That loan lasts far longer, may default, and costs money to arrange and monitor.
- *Repair:* the central bank sets its own rates and steers a very short market rate. Other rates are negotiated. They are influenced by that anchor but not fixed by it.

**2. "The central bank changes rates by printing banknotes."**

- *Predict:* to lower the overnight rate, must the mint run faster?
- *Refute:* banks settle with each other in electronic reserves. The bond purchase above needed no paper.
- *Repair:* rates are steered by the **window rates** and, where relevant, the **quantity of reserves**. Banknotes are mainly supplied as the public asks for them.

**3. "Banks just lend out deposits, so more reserves automatically means more loans."**

- *Predict:* if reserves double, do loans double?
- *Refute:* a bank creates a deposit when it lends (loan-created deposit). It still needs enough capital, a creditworthy borrower who wants the loan, and a profit after funding costs.
- *Repair:* the policy rate affects the **price** at which banks can obtain reserves. It is one limit on lending, not an automatic multiplier.

### Contrasting Cases

**Case A: Philippines, December 2026 (move the corridor).** On 17 December, the Bangko Sentral ng Pilipinas (BSP) raised its Target Reverse Repurchase (RRP) Rate by 25 basis points to 5.75 percent, and the overnight deposit and lending facility rates to 5.25 percent and 6.25 percent. A basis point is 0.01 percentage point. The headline rate sits mid-corridor: it applies to a BSP operation that takes in banks' cash overnight against securities. These are the numbers used in this unit. [businessmirror](https://businessmirror.com.ph/2026/12/17/mb-delivers-25-bps-rate-hike-5th-this-year/)

**Case B: United States, September 2019 (quantity runs short).** Reserves were drained, overnight rates spiked, and the Fed lent cash through repos. It later bought short-term government debt to rebuild reserves.

**Case C: Sweden, September 1992 (ceiling raised to defend a peg).** A **peg** is a promise to hold a currency's exchange rate (its price in other money) at a set level. Traders were betting the Swedish krona would fall. The central bank raised its marginal lending rate to **500% a year**, making it very expensive to borrow krona and sell them. The peg was still abandoned that November. Controlling an overnight rate does not guarantee that the larger goal survives.

**Non-example: a legal cap on loan interest.** A law saying "no loan above 6.25%" *forbids* a higher price. A central bank lending window makes a higher price *pointless* for those who can use it, because a cheaper source is open. Only the second is a corridor.

|  | Corridor moved? | Reserve quantity central? | Main lesson |
| --- | --- | --- | --- |
| Philippines 2026 | Yes, up 0.25 points | Not the headline action | Announced window rates reposition the market |
| US 2019 | Not the initial fix | Yes | Scarcity can push rates out of bounds |
| Sweden 1992 | Ceiling raised drastically | Not the headline action | The lending rate can be used as a defence |
| Legal cap | No | No | A ban is not an incentive |

**Link to Volcker:** from 1979 the Fed aimed more at the *quantity* of reserves and let the overnight rate swing, reaching roughly 19% in 1981. Central banks today usually announce a target for the *price* (the rate) and arrange their tools around it.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain why an eligible bank has little reason to lend below the deposit rate or borrow above the lending rate.

> [!check]- Answer & Why  
> Lending below the deposit rate gives up a better return available at the central bank. Borrowing above the lending rate pays more than the central bank would charge. The argument depends on the bank having **access** to those windows and, for borrowing, acceptable collateral.

> [!question] 2. Discrimination  
> Reserves are very abundant and the overnight rate sits at the floor. The central bank wants it about 0.50 points higher. Which action does this most directly?  
> **A.** Print fewer banknotes  
> **B.** Raise the lending rate only  
> **C.** Raise the deposit rate by 0.50 points (and keep the ceiling above it)  
> **D.** Sell a small amount of bonds

> [!check]- Answer & Why  
> **C.** The floor is what is holding the rate. **A** confuses paper cash with the steering tool. **B** raises a ceiling that the market is not touching. **D** removes too little to leave the flat part of the demand line.

> [!question] 3. Novel transfer  
> Before Christmas, households withdraw a very large amount of cash. Reserves were already limited. Banks obtain the notes from the central bank and pay with reserves. What happens to the overnight rate if the central bank does nothing, and what could it do to hold the rate steady?

> [!check]- Answer & Why  
> Reserves **fall**, so more banks are short and the rate tends to **rise** toward the ceiling. The central bank can add reserves by lending against securities (a repo) or buying securities. Here more banknotes go out while market rates tend to **rise**, which contradicts the idea that "printing money" is how rates get lowered.

> [!question] 4. Spiral link (ch01.it04)  
> A central bank adds reserves, and the overnight rate falls to the floor. A colleague says, "Banks can now lend without limit." Evaluate the claim.

> [!check]- Answer & Why  
> It is false. Reserves are only one consideration. **Capital requirements** limit how much risk a bank can carry, lending needs **creditworthy demand**, and each loan must be expected to pay for its funding, costs and default risk. A floor rate above zero also means reserves can earn something by sitting still.

### Retention Anchors

**Primitives**

- **Overnight interbank rate:** the price of a one-night loan of reserves between banks.
- **Deposit floor and lending ceiling:** central bank offers that bound what eligible banks will accept or pay.
- **Open market operations:** central bank securities trades that change the quantity of reserves.

**Causal edges**

```mermaid
flowchart LR
    D["Window rates changed"] --> C["Corridor moves"]
    O["Open market operations"] --> Q["Reserve quantity changes"]
    Q --> P["Pressure within corridor"]
    C --> R["Overnight interbank rate"]
    P --> R
```

**Refuted**

- The central bank does **not** dictate every interest rate.
- Rate changes do **not** mainly work through printing banknotes.
- More reserves do **not** automatically become more loans.
