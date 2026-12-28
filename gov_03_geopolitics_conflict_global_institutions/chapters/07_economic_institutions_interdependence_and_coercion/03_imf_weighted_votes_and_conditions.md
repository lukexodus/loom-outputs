## IMF: Weighted Votes and Conditions

### Advance Organizer

In "Who Decides, by What Rule, With What Tools", you learned to take an institution apart by asking those three questions. The UN Security Council then showed one answer: five named states can each veto a substantive resolution.

The International Monetary Fund (IMF) gives a different answer. It lends to governments that are running short of foreign money, for example when they can no longer pay for imports. Members have **unequal votes**, different decisions need **different majorities**, and loans come with **required policy changes**.

The problem this unit solves is this: given a vote table and a crisis, who can stop what, and whose interests are likely to show up in the loan terms?

> [!question] Entry Prediction  
> The IMF has 191 members. The largest holds about 16.5% of the votes. Which can it stop **acting alone**?
>
> - A. A loan to a government it dislikes
> - B. A change to members' financial stakes in the Fund
> - C. Both
> - D. Neither
>
> Commit to one and write down your reason.
>
> > [!check]- Answer & Why  
> > **B.** A change to the stakes needs 85% of all votes, so 16.5% opposed leaves at most 83.5% in favour. An ordinary loan needs only a majority of the votes cast, and 16.5% is far short of half. The same member can be decisive on one question and outvoted on another.

### Intuition to Formalism

#### Concrete: a five-member rescue fund

Meridia's central bank has almost run out of **reserves**, its stock of foreign money. It asks an invented five-member fund for a loan. Members vote in proportion to the money they put in.

| Member | Votes (out of 100) |
| --- | --- |
| Alder | 17 |
| Birch | 30 |
| Cedar | 28 |
| Dune | 15 |
| Elm | 10 |

The fund has two rules. A **loan** needs more than 50 votes. A **rule change** needs at least 85. Assume everyone votes.

**Worked example, step by step**

1. **Can Birch and Cedar approve Meridia's loan against the other three?** They hold $30 + 28 = 58$, which exceeds 50. Yes. Two members beat three because the rule counts votes, not heads.
2. **Can Alder alone stop a rule change?** The most the others can supply is $100 - 17 = 83$. That is below 85, so yes.
3. **Can Dune alone stop it?** The others supply $100 - 15 = 85$, which meets the bar. No. Dune needs a partner.
4. **Can Alder alone stop Meridia's loan?** The others supply 83, well above 50. No.

> [!question] Faded Example  
> Dune and Elm both oppose. (a) Can they stop a rule change? (b) Can they stop the loan? Show the subtraction.
>
> > [!check]- Answer & Why  
> > Together they hold $15 + 10 = 25$, so the others hold $75$.  
> > (a) **Yes**, because $75 < 85$.  
> > (b) **No**, because $75 > 50$.
> >
> > Why: a high bar for approval is a low bar for obstruction.

#### Representational: the same logic at the IMF

A member's **quota** is its assigned financial stake in the Fund. It largely sets how much the member pays in, how much it can normally borrow, and how many votes it has. This is **quota-weighted voting**.

The US voting share is 16.49%, and major policy decisions need 85% of the total. [congress](https://www.congress.gov/crs_external_products/IF/PDF/IF10676/IF10676.14.pdf)

**One member against all others: US opposed (svg_diagram)**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 210" role="img" aria-label="With the United States opposed, at most 83.5 percent can vote yes. This passes a 50 percent bar but falls short of an 85 percent bar.">  
<rect x="0" y="0" width="640" height="210" fill="`#ffffff`" />  
<text x="20" y="24" font-size="14" fill="`#111111`">Rule change: needs 85% (svg_diagram)</text>  
<rect x="20" y="36" width="501" height="34" fill="`#9ecae1`" />  
<rect x="521" y="36" width="99" height="34" fill="`#fdae6b`" />  
<text x="30" y="58" font-size="13" fill="`#111111`">Everyone else: 83.5% yes</text>  
<text x="532" y="58" font-size="13" fill="`#111111`">US: 16.5%</text>  
<line x1="530" y1="30" x2="530" y2="80" stroke="`#b30000`" stroke-width="3" />  
<text x="530" y="95" font-size="12" text-anchor="middle" fill="`#b30000`">85% bar: not reached</text>  
<text x="20" y="128" font-size="14" fill="`#111111`">Ordinary loan: needs more than 50%</text>  
<rect x="20" y="140" width="501" height="34" fill="`#9ecae1`" />  
<rect x="521" y="140" width="99" height="34" fill="`#fdae6b`" />  
<text x="30" y="162" font-size="13" fill="`#111111`">Everyone else: 83.5% yes</text>  
<text x="532" y="162" font-size="13" fill="`#111111`">US: 16.5%</text>  
<line x1="320" y1="134" x2="320" y2="184" stroke="`#006d2c`" stroke-width="3" />  
<text x="320" y="200" font-size="12" text-anchor="middle" fill="`#006d2c`">50% bar: cleared</text>  
</svg>

#### Abstract: the invariant rule

Let $T$ be the percentage needed to approve, and $s$ the percentage held by those opposed. Approval fails when what remains is too small:

$$
100 - s < T \quad\Longleftrightarrow\quad s > 100 - T
$$

So for an 85% decision, any member or group holding **more than 15%** can stop it. This is **supermajority blocking power**: the ability to stop a decision because its approval bar is well above half.

It is a power to say no. Holding 16.5% does not let anyone pass something alone.

### First-Principles Mechanism & Misconceptions

#### Why weight the votes?

The Fund needs large economies to supply money. Those governments are reluctant to hand control of it to a majority that contributes little, so votes follow stakes. A formula based mainly on economic size and openness guides quotas, but the final numbers are negotiated.

Votes have two parts. Every member gets the same small block of **basic votes**, plus one vote for each 100,000 SDR of quota. An **SDR** (Special Drawing Right) is the IMF's accounting unit, based on a basket of major currencies. Basic votes total only about 5.5% of all votes.

| Member | Approximate voting share |
| --- | --- |
| United States | 16.5% |
| Japan | 6.1% |
| China | 6.1% |
| Germany | 5.3% |
| France | 4.0% |
| United Kingdom | 4.0% |

> [!question] Misconception 1: "Each IMF member has one equal vote"  
> **Predict:** If 100 of the 191 members support a measure, has it passed?
>
> > [!check]- Answer & Why  
> > **Refute:** You cannot tell. A hundred small members can hold far less than half the votes, just as three of the five members in the toy fund were outvoted by two.
> >
> > **Repair:** Add voting shares, then compare the total with the rule for that decision. Basic votes are equal, but they are a small slice.
> >
> > **Boundary:** Some special procedures also count members. Amending the IMF's founding treaty needs three-fifths of members holding 85% of votes.

#### A real case: the quota increase

In December 2023 members' governors approved a 50% increase in quotas, keeping each member's share the same. Approval was not enough to start it. Members holding 85% of quotas also had to give written consent.

By April 2026, consents covered only 76.66%, and the deadline was moved to November 15, 2026. The United States had not consented, and changing its quota requires authorization from Congress. [thereporterethiopia](https://www.thereporterethiopia.com/53410)[legis1](https://legis1.com/news/us-imf-seats-vacant-as-quota-reform-deadline)

The arithmetic matters. The US share of **quotas** is about 17.4%, slightly different from its share of votes. Without it, consents can reach at most $100 - 17.4 = 82.6\%$. So one legislature's inaction can hold up the whole increase. [tresor.economie.gouv.fr](https://www.tresor.economie.gouv.fr/Articles/34a0fd2c-39b9-43cb-852f-f14b96016885/files/c3f405bb-fcb8-4b69-a0fd-e85e8214d5c3)

[Unverified] My searches found no report of what happened at the November 15 deadline, so check the current status before relying on it.

#### Loan conditionality

**Loan conditionality** means the money depends on the borrower carrying out agreed policies. The loan arrives in installments, called **tranches**. Before releasing each one, the IMF reviews progress. Typical conditions include narrowing the gap between government spending and revenue, changing how the exchange rate is managed, or publishing audits.

```mermaid
flowchart TD
    A[Borrower runs short of foreign money] --> B[IMF staff and borrower negotiate terms]
    H[Major shareholders' interests] -.->|can shape| B
    B --> C[Executive Board votes, weighted by quota]
    H -.->|cast as votes| C
    C --> D[First tranche with conditions]
    D --> E{Review: conditions met?}
    E -->|Yes| F[Next tranche released]
    E -->|No, waiver granted| F
    E -->|No waiver| G[Money paused]
```

The **Executive Board** is the smaller body that represents all members and handles daily business, including loans. It often acts by consensus, but everyone knows the vote shares behind each seat. A **waiver** is the Board's permission to continue despite a missed condition.

Note the limit of this tool. There is still no higher enforcer. The IMF cannot make a sovereign government change a law. It can withhold the next tranche, and the government must weigh that loss against the political cost of complying.

#### Why politics can get in

> [!question] Misconception 2: "IMF lending is purely technical"  
> **Predict:** Two borrowers have equally weak economies. One has just taken an elected seat on the UN Security Council. Will their conditions differ?
>
> > [!check]- Answer & Why  
> > **Refute:** A study of up to 314 IMF arrangements with 101 countries from 1992 to 2008 found that Security Council members got about 30 percent fewer conditions. The authors infer that major shareholders exchange easier terms for political influence on the Council.
> >
> > **Why the test is informative:** An elected Council seat is temporary and raises a country's political value without directly changing its economic problem.
> >
> > **Repair:** Economic analysis matters, and political interest can shift terms as well. This is an average pattern from past data. It does not show that every Council member gets an easy loan, or that a particular deal was struck. [collaborate.princeton.edu](https://collaborate.princeton.edu/en/publications/politics-and-imf-conditionality/)

How can a shareholder with no solo stop on loans still matter? The United States, Japan, Germany, France, the United Kingdom, Italy and Canada together hold about 41%. When they agree, they need only modest support to reach a majority. [Inference] Staff and management are also likely to anticipate what large shareholders will accept before a proposal reaches the Board.

#### Worked analytic judgment

**Case:** Tarsus needs a loan. It hosts a military base that the largest shareholder considers vital. Other major shareholders broadly agree.

| Step | Reasoning | Why this step |
| --- | --- | --- |
| 1. Decision rule | A loan needs a majority of votes cast | Stops you claiming a solo veto |
| 2. Interests | The largest shareholder wants Tarsus stable and friendly | Identifies a motive to influence terms |
| 3. Coalition | Other large shareholders agree | Shows the votes are probably available |
| 4. Competing hypotheses | H1: terms follow economics only. H2: strategic value also eases terms | Gives the evidence something to separate |
| 5. Diagnostic evidence | Compare conditions and waivers with similar borrowers lacking strategic value | Approval alone fits both hypotheses |
| 6. Judgment | Easier terms or waivers are **likely**; confidence **low to moderate** | The pattern is general and case evidence is thin |

What would count against H2: Tarsus receives conditions as strict as comparable borrowers, and a missed target pauses its money.

### Contrasting Cases

|  | Case A: Lumen | Case B: Orro | Case C: Sable |
| --- | --- | --- | --- |
| Economy | Severe shortage of reserves | Same | Same |
| Major shareholders | Strongly support it | Little interest | Split into two large camps |
| Expected terms | More room on conditions and waivers | Closer to the staff's economic assessment | Depends on bargaining and which camp can assemble a majority |
| What to watch | Waivers after missed targets | Pauses after missed targets | Delays before Board review |

These are tendencies, not certainties. Strategic support cannot create foreign money in Lumen or guarantee that its government carries out the program.

**Contrast the institutional designs:**

| Body | How votes work | Who can stop a decision |
| --- | --- | --- |
| IMF | Weighted by quota; bar varies | Depends on shares and threshold |
| UN Security Council | Nine of 15 votes needed on substantive matters | Any one of five permanent members, or enough members to deny nine votes |
| UN General Assembly (**non-example** of weighting) | One state, one vote | No single state has a veto |
| EU qualified majority | Combines a count of states with population | A large enough coalition |

The Security Council's veto is written as a right of named states. The IMF's 85% rule names no state. Its effect comes from arithmetic, so it would move if shares or thresholds changed.

### Exit Check

Answer from memory before opening each block.

> [!question] 1. Mechanism recall  
> Explain in two sentences how quota affects votes, and why 16.5% matters for some decisions only.
>
> > [!check]- Answer & Why  
> > A larger quota adds more votes on top of the equal basic votes. A share of 16.5% stops an 85% decision because only 83.5% remains, but cannot by itself stop a majority decision.

> [!question] 2. Discrimination  
> Which opposition is enough to stop the decision? Assume everyone votes.
>
> - (a) China, India, Russia and Brazil (6.1, 2.6, 2.6, 2.2) oppose an 85% decision.
> - (b) Those four plus Saudi Arabia (2.0) oppose it.
> - (c) The group in (b) opposes an ordinary loan.
> - (d) EU members, together about a quarter of votes, oppose an 85% decision.
>
> > [!check]- Answer & Why
> >
> > - (a) **No.** They hold 13.5%, leaving 86.5%.
> > - (b) **Yes.** They hold 15.5%, leaving 84.5%.
> > - (c) **No.** 15.5% is far below half.
> > - (d) **Yes**, if they vote together. A quarter exceeds 15%.
> >
> > Why: supermajority blocking power belongs to any large enough coalition. Holding it alone differs from needing partners who may disagree.

> [!question] 3. Novel transfer  
> Kestrel, an elected Security Council member, seeks an IMF loan. The Council will soon vote on a Chapter VII sanctions resolution. The largest IMF shareholder wants Kestrel's support. Other major shareholders have not taken a position.
>
> Give a judgment on the loan terms, one rival explanation, one piece of diagnostic evidence and your confidence.
>
> > [!check]- Answer & Why  
> > **Judgment:** Easier terms are a realistic possibility, perhaps likely if other shareholders do not object. The largest one has a motive but cannot approve the loan alone.
> >
> > **Rival:** Any lenient terms reflect Kestrel's economy, such as a temporary shock that needs less policy change.
> >
> > **Diagnostic evidence:** Compare Kestrel with economically similar borrowers, and with its own earlier programs under similar conditions. Unusual waivers around the Council vote would favour the political account.
> >
> > **Confidence:** Low. You have a motive and a general pattern, but no observed terms. A motive is not proof of a bargain.

> [!question] 4. Spiral link  
> A state says, "We have a veto at the IMF, just like a permanent member of the Security Council." It holds 16% of IMF votes. Test the claim using who decides, by what rule, and with what tools.
>
> > [!check]- Answer & Why  
> > **Partly right, for 85% decisions only.** At the IMF, members or their Board representatives cast weighted votes, and the threshold depends on the question. The state can stop an 85% decision but not an ordinary loan by itself. A permanent Council member can veto any substantive draft resolution. The IMF's distinctive tool is financing released in stages; it is not a general power to command states.

### Retention Anchors

**Primitives**

- **Quota-weighted voting:** equal basic votes plus votes that rise with financial stake.
- **Supermajority blocking power:** opposition $s$ stops approval when $s > 100 - T$.
- **Loan conditionality:** money released in stages as agreed policies are reviewed.

**Causal edges**

- Larger quota → more votes.
- Higher approval bar → smaller share needed to stop a decision.
- Shareholder interest plus enough support → possible influence on terms.
- Withheld tranche → pressure to comply, without sovereign enforcement.

**Refuted**

- "One member, one vote." Count shares.
- "16.5% controls everything." Check the threshold.
- "Lending is purely technical." Test economic and political explanations against each other.
- "Approval proves favouritism." Compare terms across similar borrowers.
