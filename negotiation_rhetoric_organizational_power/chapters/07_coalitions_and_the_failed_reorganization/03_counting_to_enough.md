## Counting to Enough

### Advance Organizer

A reorganization is announced. Every department head says they want what it promises. Months later, nothing has moved. One common reason is that nobody counted whether the people willing to say **yes to this plan** were enough to pass it.

**Goal.** Given who holds votes and who must sign, you will list which combinations can pass a proposal and which can stop it.

**What you bring.**

- From *Who Reports, Who Signs, Who Gets Hit*: the reporting line, the sign-off authority and the affected stakeholders can be three different sets of people.
- From *Killed Without a Single No*: a proposal can die with nobody rejecting it, because the **default** (what happens if nothing is approved) stays in place.

**When to use this.** Use it when a decision has a stated pass rule: a committee vote, a board approval, required signatures, or a contract that needs enough parties to join.

> [!question] Entry Prediction  
> Harbor Foods has a nine-seat committee deciding whether to reorganize its regional offices. Five yes votes pass it. Sales holds 4 seats, Operations 3 and Finance 2, and each department votes as one block.
>
> The Sales director says, "We're the biggest group at the table. Nothing happens here without us."
>
> Is she right? Which department has the most ways to reach five?

> [!check]- Answer & Why  
> She is wrong. Operations and Finance together hold $3 + 2 = 5$ seats, enough to pass a proposal without Sales.
>
> No department has more ways than another. Any two reach five (Sales + Operations = 7, Sales + Finance = 6, Operations + Finance = 5), and none reaches it alone. Each department appears in exactly two of the three pairs.
>
> Seat counts of 4, 3 and 2 look unequal, but under this rule they give **equal** ability to pass or stop. Size matters only through what it lets you reach when combined with others.

### Conceptual Why + Worked Example

#### Three terms

- A **coalition** is a set of players who act together on one particular decision. They need not like each other or agree on anything else.
- A **winning coalition** holds everything the rule requires to pass the proposal, even if everyone outside it refuses.
- A **blocking coalition** can stop the proposal by withholding its votes or signatures, even if everyone outside it says yes.

"Winning" and "blocking" describe what a group **could** do. Whether its members **will** do it is a separate question, and you answer it separately.

#### The case

Meridian Software proposes moving its customer support team into Engineering, to resolve customer problems faster. A committee of ten votes decides: Product has 4, Engineering 3, Support 2 and Human Resources (HR) 1. The Chief Financial Officer (CFO) has no vote but must countersign (add a required second signature).

The chief operating officer's memo reads: "All departments are aligned on faster resolution."

#### Step 1: Write down the pass rule and the default

**Rule:** at least 6 yes votes **and** the CFO's signature. **Default:** the teams stay separate.

*Why:* every later step tests combinations against this rule. Note that it asks for 6 *yes* votes, so an abstention (declining to vote either way) helps no more than a no.

#### Step 2: List the leanest winning coalitions

Test pairs of voting departments, then groups of three. Keep a group only if removing any member would make it fail. Then add the required signer.

| Winning coalition | Yes votes | Remove any member and... |
| --- | --- | --- |
| Product + Engineering + CFO | 7 | it fails |
| Product + Support + CFO | 6 | it fails |
| Engineering + Support + HR + CFO | 6 | it fails |

*Why only the leanest:* adding supporters to a winning coalition keeps it winning, so these three cover every larger one.

Look at the third row. Product is the largest bloc (group of votes acting together), yet the plan could pass without it.

#### Step 3: List the leanest blocking coalitions

There are two ways to break an "and" rule: withhold the signature, or withhold enough votes. To stop the vote, you need more than $10 - 6 = 4$ votes, so at least 5.

| Blocking coalition | Why the others cannot win |
| --- | --- |
| CFO alone | no signature |
| Product + Engineering | others have 3 votes |
| Product + Support | others have 4 votes |
| Product + HR | others have 5 votes |
| Engineering + Support | others have 5 votes |

*Why list these separately:* the people who can stop a plan may differ from the people who can pass it. Product **cannot** block alone. The CFO, with zero votes, can. This CFO is a **veto player**: someone whose refusal alone stops the decision.

```mermaid
flowchart LR
    A["Product + Engineering: 7"] --> G{"At least 6 yes votes?"}
    B["Product + Support: 6"] --> G
    C["Engineering + Support + HR: 6"] --> G
    G -->|Yes| S{"CFO countersigns?"}
    G -->|No| D["Default: teams stay separate"]
    S -->|Yes| P["Reorganization passes"]
    S -->|No| D
```

*Both gates must open. Failing either one leads to the default.*

#### Step 4: Mark who will actually join

Now check each player's position on **this plan**, with the evidence for it.

| Player | Position on this plan | Evidence | What the plan does to them |
| --- | --- | --- | --- |
| Product | Yes | wrote the proposal | fewer customer complaints |
| HR | Yes | written approval | simpler structure |
| CFO | Yes | written approval | lower cost |
| Support | No | written objection | director's role disappears |
| Engineering | Not committed | "Faster would be great" | inherits weekend on-call duty |

*Why:* the memo saw a shared goal and inferred shared support. **A shared goal is not a yes vote.** Support can sincerely want faster resolution and still oppose a plan that removes its director's job. More slides proving the speed gain would not change that cost.

#### Step 5: State the verdict

Confirmed yes votes are $4 + 1 = 5$, one short. **The plan cannot pass today.** With Support opposed, a winning coalition now has to include Product, Engineering and the CFO. Engineering never needs to say no. While it stays uncommitted, the default holds.

### Faded Example

Tolland Distribution proposes closing two warehouses and opening one. The founding family has 5 votes, an investment fund 3 and an employee trust (which holds shares for the staff) 2.

> [!question] Fill the missing steps  
> **Step 1 (given).** Passing needs at least 6 of 10 votes and the bank's written consent. The default is that both warehouses stay.
>
> **Step 2.** One lean winning coalition is Family + Fund + Bank. *Find any others.*
>
> **Step 3.** *List the lean blocking coalitions.*
>
> **Step 4 (given).**
>
> - Family: yes, in a signed memo.
> - Fund: yes, recorded in the meeting minutes.
> - Trust: "We want Tolland profitable for decades," but it will vote no because members would lose jobs.
> - Bank: "Materials received. Under review."
>
> **Step 5.** *Can the plan pass today? Why?*

> [!check]- Answer & Why  
> **Step 2:** Family + Trust + Bank (7 votes). Fund + Trust has only 5, so no winning coalition leaves out the Family.
>
> **Step 3:** You need more than $10 - 6 = 4$ votes to stop the vote.
>
> - Family alone (the others have 5).
> - Bank alone (no consent).
> - Fund + Trust (the Family alone has 5).
>
> **Step 5:** No. There are 8 yes votes, but "under review" is not consent. Until the bank consents, it is a blocking coalition of one. The Trust's wish for a profitable company does not put it behind this plan.
>
> **Compare with Meridian:** here the largest holder can block alone, while Product could not. The label "largest" told you neither result. The arithmetic did.

### Boundary Conditions & Failure Modes

**Approval is not delivery.** Your lists show who can authorize a change. If warehouse staff or engineers must carry it out, their exit, voice or quiet noncompliance can still sink it. Neither the vote count nor the organization chart captures all informal influence, so check your power map too.

**Blocs can split.** "Engineering has 3 votes" may mean three people who disagree. If they vote individually, list them individually.

**Fine print changes the count.** Check whether the threshold counts all seats or only votes cast. Check for a **quorum** (the minimum attendance for a vote to count). Where there is one, staying away may block a decision.

**The vote may never happen.** Whoever controls the agenda can leave a proposal unscheduled. Include that control in the rule you write down.

**A "yes" may be provisional.** A representative may need ratification by their own group. A friendly remark is weaker evidence than a signature.

**No stated rule.** If one executive decides informally, this count tells you little. Map dependence and influence instead.

**Winning does not end the bargaining.** Coalition members may create joint value and still fight over who gets how much of it. In Tolland, the Family and Fund can agree on the single warehouse and dispute how to divide the savings.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted Problem  
> A company wants to reorganize how it releases software. Platform has 5 votes, Apps 4, Data 3 and Design 2. Passing needs 9 of the 14 votes and the finance director's countersignature.
>
> Platform, Data and Design have committed to yes. Apps says, "We all want faster releases," but has not committed, since the plan removes its team-lead roles. The finance director has not replied.
>
> 1. List the lean winning coalitions.
> 2. List the lean blocking coalitions.
> 3. Can the plan pass today? What exactly is missing?

> [!check]- Answer & Why  
> **1. Winning** (each includes the finance director):
>
> - Platform + Apps (9 votes)
> - Platform + Data + Design (10)
> - Apps + Data + Design (9)
>
> **2. Blocking.** You need more than $14 - 9 = 5$ votes, so at least 6:
>
> - Finance director alone
> - Platform + Apps
> - Platform + Data
> - Platform + Design
> - Apps + Data
> - Apps + Design
>
> Data + Design has only 5. No voting department can block alone, including the largest.
>
> **3.** No. The votes are sufficient (10) without Apps, but the countersignature is missing. Apps' shared goal is irrelevant to the count. Its staff may still matter if the change depends on them to carry it out.

> [!question] Transfer: Read the Memo  
> A buyer's joint contract takes effect only if the growers who sign commit at least 70 of the region's 100 tonnes of fruit, **and** the only local packing house agrees.
>
> Growers' cooperatives supply: Alto 50 tonnes, Bravo 25, Cedar 15, Delta 10.
>
> Alto's chair writes: "All four cooperatives want a stable price, so the contract is secured. As the largest, Alto will see it through."
>
> Alto has signed and the packing house has agreed. Bravo declines because a juice maker offers it better terms. Cedar and Delta have not replied.
>
> Which combinations can pass or stop the contract, and what is wrong with the memo?

> [!check]- Answer & Why  
> **Winning:**
>
> - Alto + Bravo + packing house (75 tonnes)
> - Alto + Cedar + Delta + packing house (75 tonnes)
>
> **Blocking** (on tonnage, more than $100 - 70 = 30$ must be withheld):
>
> - Alto alone
> - Packing house alone
> - Bravo + Cedar
> - Bravo + Delta
>
> **The memo's errors:**
>
> - **"Secured"** is unsupported. Only 50 tonnes are committed. The remaining route needs both Cedar and Delta to sign.
> - **Shared goal** does not mean membership. Bravo may want a stable price, but its BATNA (the juice maker) is better for it than joining.
> - **Largest** does not mean in control. Alto can stop the contract alone but cannot pass it alone.
>
> The wording presents an inference (they want stability) as an observed result (they have joined).

### Retention Anchors

**Triggers: start counting when you hear...**

- "Everyone's aligned."
- "We're the biggest, so it'll go our way."
- "Nobody has objected."

**Procedure:** rule and default → winning coalitions → blocking coalitions → actual positions with evidence → verdict.

**Invariants**

- A coalition that contains a winning coalition is also winning.
- A group blocks when everyone outside it, together, still cannot pass the proposal.
- Every blocking coalition shares at least one member with every winning coalition. Use this to check your lists.

**Error traps**

- Ranking power by size instead of testing combinations.
- Forgetting signers who hold no votes.
- Counting support for the goal as support for the plan.
- Counting silence as consent when the rule requires a yes.
- Treating approval as proof the change will be carried out.
