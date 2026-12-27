## Reconstructing the Real Decision

### Advance Organizer

**Goal.** Take a **memo** (a short written proposal asking someone to decide something) that you have never seen. Rebuild it into a tree in which every number has a stated origin, missing options are added, and everyone who could be hurt is named.

**Prerequisite refreshers**

- **ch01.it04, Known Chances, Contested Chances and Missing Branches:** some chances are well founded, some are disputed, and a tree can leave out things that might happen.
- **ch02.it04, Rolling Back the Tree:** work from the ends of the tree back to the start, averaging at chance points and choosing at decision points.
- **ch05.it01, Crowd Average Versus Lifetime Average:** the average across many people can differ greatly from what one person lives through.

**Spiral link (ch01.it02, Drawing a Decision Tree).** A square marks a choice you control, a circle marks a chance event you do not control, and each path ends in a consequence.

**When to use this procedure.** Use it before you judge any proposal where real money, safety or livelihoods are at stake. It comes first because later analysis can only examine what is in the tree.

> [!question] Entry Prediction  
> A bakery owner receives this memo:
>
> *"We should open a second shop. There is a 70% chance it succeeds and earns $200,000 over three years. If it fails, we lose $150,000. Expected value is +$95,000, so we should open."*
>
> The arithmetic is correct. Name at least two things that could still be badly wrong.

> [!check]- Answer & Why
>
> - **Options are missing.** The memo implies "open this shop, like this, now" or nothing. There may be smaller, later or shared versions.
> - **Numbers have no visible origin.** A firm "70%" could come from records of similar shops or from one person's hunch. Confident wording does not show which.
> - **The loser is not named.** Who pays the $150,000, and can they recover?
> - **The average is not anyone's result.** This owner gets +$200,000 or −$150,000. Neither path delivers +$95,000.

---

### Conceptual Why + Worked Example

#### The case

The memo above has an appendix:

- A consultant supplied the 70% and the $200,000, with no records attached.
- The $150,000 has no stated source.
- A bank statement shows the owner has $100,000 in savings.
- Any further loss becomes a loan **secured on** the current shop. This means the bank may take and sell that shop if the loan is not repaid.
- The current shop employs 8 people.

#### Step 1: Start a ledger of numbers and sources

A **ledger of numbers and sources** is a table listing every number in the decision and where it came from. Give each one a label:

| Label | Meaning |
| --- | --- |
| **Record** | Measured or documented |
| **Judgment** | A person's estimate (name the person) |
| **Calculated** | Worked out from other rows |
| **Assumption** | Added by you so the analysis can proceed |
| **No source** | Stated without any origin |

| Row | Number | Origin | Label |
| --- | --- | --- | --- |
| 1 | 0.70 chance of success | Consultant | Judgment |
| 2 | 0.30 chance of failure | 1 − row 1 | Calculated |
| 3 | +200,000 if success | Consultant | Judgment |
| 4 | −150,000 if failure | Not stated | No source |
| 5 | +95,000 expected value | Rows 1–4 | Calculated |
| 6 | 100,000 savings | Bank statement | Record |

**Why this works.** Row 5 looks precise, but it is built from two judgments and one unsourced figure. A calculated number is no more trustworthy than its inputs.

#### Step 2: Draw the memo's tree exactly as written

Do not improve it yet. A faithful drawing shows what the author included.

```mermaid
flowchart LR
  D["Choice: open a second shop?"] -->|Open| C(("Chance"))
  D -->|Do not open| Z(["Not discussed"])
  C -->|"Succeeds 0.70"| S(["+200,000"])
  C -->|"Fails 0.30"| F(["-150,000"])
```

Also ask whether the branches cover every case exactly once. "The shop barely breaks even" is absent. Record that as an open question, and do not invent a probability for it.

#### Step 3: Add the unstated alternatives, including doing nothing

**Unstated alternatives** are choices the decider could make that the memo never mentions.

**Misconception:** "The options a memo presents are the only options." A memo shows what its author chose to put in front of you. It does not show everything you are able to do.

Always add **doing nothing**, then ask four questions:

| Question | Bakery option |
| --- | --- |
| Keep things as they are? | Do nothing |
| Try something **smaller**? | Weekend market stall |
| Decide **later**, after learning something? | Run the stall first, then decide (staged commitment) |
| **Share** the stake? | Take a 50/50 partner |

For the partner option, assume that the partner takes exactly half of every gain and loss. That goes in the ledger:

| Row | Number | Origin | Label |
| --- | --- | --- | --- |
| 7 | 50/50 split | My proposal, no partner found yet | Assumption |
| 8 | +100,000 and −75,000 | Rows 3, 4, 7 | Calculated |
| 9 | 0 change for doing nothing | Current profit assumed to continue | Assumption |
| 10 | Stall trial payoffs | Nothing available | Left blank |

**Why row 9 matters.** "Do nothing" is zero only *compared with today, if today continues*. A rival opening nearby would break that assumption.

**Why row 10 stays blank.** An empty cell tells the decider what to find out. A made-up number hides that need.

#### Step 4: Name who bears the downside

**Who bears the downside** means which people lose something on each bad path, whether they agreed to that risk, and whether they can recover.

Under "open alone", failure costs 150,000 against savings of 100,000. The remaining 50,000 is borrowed against the current shop.

| Party | Open alone, if it fails | Partner, if it fails | Chose the risk? |
| --- | --- | --- | --- |
| Owner | All savings, plus 50,000 debt | 75,000 of savings | Yes |
| 8 current staff | Jobs at risk if the loan is not repaid | No loan needed | No |
| Lender | Possible unpaid loan | No loan needed | Yes, if it lends |
| Partner | Not involved | Loses 75,000 | Yes |

**Why this works.** A leaf saying "−150,000" hides the staff completely. It also hides that losing the current shop could end the owner's ability to try again, which is an absorbing state.

#### Step 5: Fold back the rebuilt tree

Open alone:

$$
0.70 \times 200{,}000 + 0.30 \times (-150{,}000) = 95{,}000
$$

With a partner (the owner's share):

$$
0.70 \times 100{,}000 + 0.30 \times (-75{,}000) = 47{,}500
$$

```mermaid
flowchart LR
  D["Owner's choice"]
  D -->|Open alone| A(("95,000"))
  D -->|"50/50 partner (assumed)"| B(("47,500"))
  D -->|Do nothing| N(["0 change (assumed)"])
  D -->|Stall trial first| T(["Not yet estimated"])
  A -->|"0.70"| A1(["+200,000"])
  A -->|"0.30"| A2(["-150,000: current shop at risk"])
  B -->|"0.70"| B1(["+100,000"])
  B -->|"0.30"| B2(["-75,000: within savings"])
```

**Reading the result.** Opening alone has the higher average. Picture 10 similar owners, with 7 succeeding and 3 failing. Their average gain is 95,000, but 3 of them have put their first shop in danger. One owner does not receive the group's average.

The rebuilt tree does not settle the choice. It exposes a trade-off the memo hid: a higher average against a failure that stays within savings. It also shows that the estimates behind both still need scrutiny.

---

### Faded Example

*"Switch all 10 hectares to a new chili variety. The seed supplier says there is an 80% chance of a good season, giving $30,000 extra profit, and a 20\% chance of a bad season, losing $40,000. Expected value is +$16,000. Switch everything."*

The household can absorb a loss of at most $25,000 before it must sell land. Six hired workers depend on the farm.

> [!question] Fill the blanks  
> **A. Ledger.** The 80% is labelled ______ and comes from ______, who gains if the answer is ______. The +16,000 is labelled ______.
>
> **B. Options.** Besides "switch all": (1) ______ and (2) switch 5 hectares. Assume gains and losses scale with area. This assumption gets the label ______.
>
> Half-switch expected value: 0.80 × ______ + 0.20 × ______ = ______
>
> **C. Exposure.** A bad season under "switch all" exceeds the household's limit by ______. Under "switch half" it is ______ the limit. A party who did not choose the risk: ______.

> [!check]- Answer & Why  
> **A.** *Judgment*, from the *seed supplier*, who gains if the answer is *yes*. That is a reason to record the origin clearly. It does not prove the number is wrong. The +16,000 is *Calculated*.
>
> **B.** (1) *Do nothing*, meaning keep the current crop. The label is *Assumption*.
>
> $$
> 0.80 \times 15{,}000 + 0.20 \times (-20{,}000) = 8{,}000
> $$
>
> **C.** It exceeds the limit by *$15,000*. Half is *within* it, with $5,000 to spare. The *hired workers* did not choose the risk. Household members who had no say would also count.
>
> **Why splitting is not diversification here.** Both halves face the same weather. A bad season is a common cause. Planting half shrinks the stake but does not create two independent bets.

---

### Boundary Conditions & Failure Modes

| Failure | What goes wrong | What to do |
| --- | --- | --- |
| Treating "do nothing" as automatically safe | The current situation may be getting worse | Give it its own chance branches if needed |
| Adding endless options | The tree becomes unreadable | Keep options that someone could carry out and that change size, timing or who loses |
| Filling blanks with guesses | A guess later looks like a fact | Label it Assumption, or leave it blank |
| Chances are deeply uncertain | No well-founded probability exists | Write "unknown" and list outcomes by choice and state |
| Two tidy branches | A middle case or rare huge loss may be missing | Record the possible missing branch |
| Harm does not convert to money | It silently counts as zero | Write it in words beside the leaf |

**Limit of this procedure.** A complete tree can still contain poor numbers. Reconstruction shows *what needs examining*. It does not establish that the estimates are accurate. Nor does a good or bad outcome later prove the decision was good or bad when it was made.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: Unassisted  
> *"Sign an exclusive contract with one large client. Our sales lead is certain: a 90% chance it renews, worth +$500,000, and a 10\% chance they cancel, costing −$800,000. Expected value +$370,000. Sign."*
>
> The company has $600,000 in cash, would close if losses exceeded it, and employs 25 people.
>
> Produce: (a) a ledger, (b) at least two added options, (c) a tree, (d) an exposure statement.

> [!check]- Answer & Why  
> **(a) Ledger**
>
| Number | Label |
| --- | --- |
| 0.90 renewal | Judgment (sales lead) |
| 0.10 cancellation | Calculated |
| +500,000 and −800,000 | No source |
| +370,000 | Calculated |
| 600,000 cash | Stated in case; ask for the record |
>
> "Certain" adds no evidence. How sure someone sounds does not show how often they are right.
>
> **(b) Options:** do nothing (keep current clients, if they are stable); a non-exclusive contract; an exclusive contract with a cancellation fee; a short trial contract.
>
> **(c) Tree:** one choice square leading to each option. "Sign as written" has a chance circle with 0.90 → +500,000 and 0.10 → −800,000:
>
> $$
> 0.90 \times 500{,}000 + 0.10 \times (-800{,}000) = 370{,}000
> $$
>
> Options without figures stay "not yet estimated". If you assume a fee version pays +450,000 or loses 500,000, label both figures Assumption. It then averages 355,000, and its stated loss is within the company's cash.
>
> **(d) Exposure:** cancellation exceeds cash by 200,000, so the company closes. The 25 employees bear job loss without necessarily having chosen it. Owners lose their investment, and suppliers may go unpaid.

> [!question] Problem 2: Transfer to a new setting  
> *"Move all 40 schools to online exams this year. There is a 95% chance it works, saving the district $2 million, and a 5\% chance it crashes on exam day, costing $1 million to rerun. Expected value +$1.85 million."*
>
> The contract for printing paper exams ends next year. Name two added options, explain why "do nothing" needs care, and find a loss that appears nowhere in the memo's numbers.

> [!check]- Answer & Why  
> **Added options:** pilot in 4 schools first; roll out in stages; go online with printed backup papers ready; renew the paper contract.
>
> **Doing nothing:** if no one acts, the printing contract simply ends. "Keep paper" requires an action, and "do nothing" may leave the district with no working exam method next year. These are two different branches.
>
> **Missing loss:** students may face delayed results, missed application deadlines and added stress. Teachers may lose time. The −$1 million counts only the district's rerun cost, and the students did not choose the risk.
>
> **Why this matters:** the arithmetic can be correct while the leaf describes only one party's consequences.

---

### Retention Anchors

**Decision triggers**

- "We should do X" → What else could we do, including nothing?
- A number appears → Who or what produced it?
- A loss appears → Who pays, did they choose it, and can they recover?

**Invariants**

- Every number gets a ledger row, including yours.
- Every tree considers doing nothing, with its consequences stated.
- A calculated result is only as strong as its inputs.
- A group average is not one decider's guaranteed result.

**Common error traps**

- Accepting the memo's list of options as complete.
- Reading confident wording as accuracy.
- Writing 0 for "do nothing" without stating what is assumed to continue.
- Counting only the decider's money and missing other people.

**Next:** ch08.it02, Auditing Probabilities and Evidence, examines the numbers your ledger has exposed.
