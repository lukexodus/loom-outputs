## Who Decides, by What Rule, With What Tools

### Advance Organizer

Earlier you saw that states are sovereign and that no world police stands above them (ch00.it01). You also saw that promises can still be kept through reciprocity, reputation costs and countermeasures (ch05.it02). One more refresher: your best move often depends on what others will do (ch00.it03).

This chapter asks what changes when states build a **multilateral body**, meaning a standing organisation of three or more member states with shared rules. The problem to solve is this: a crisis breaks, someone says "the organisation must act," and you need to predict whether it *can*.

Three questions do most of the work:

1. **Who decides?**
2. **By what rule?**
3. **With what tools?**

> [!question] Entry Prediction  
> Five states, A to E, belong to a sea-security organisation. A state outside it, Karsa, has been seizing fishing boats. The proposal is to send a joint patrol. A, B, C and D support it. E, the smallest member, says no.
>
> Does the organisation send the patrol? Commit to **yes**, **no** or **it depends on ___** before reading on.

> [!check]- Answer & Why  
> **It depends on the rule, and then on the tools.** "Four out of five support it" does not settle anything by itself. Under one rule E's objection ends the proposal. Under another it barely matters. Even a passed proposal still needs ships, crews and money from someone.

---

### Intuition to Formalism

#### Concrete: one proposal, three rooms

All states and figures in this scenario are invented. Picture the same five members in three versions of the organisation. Each member has a **weight**, a number of votes reflecting its size or contribution.

| Member | A | B | C | D | E | Total |
| --- | --- | --- | --- | --- | --- | --- |
| Weight | 40 | 25 | 15 | 12 | 8 | 100 |

- **Room 1, blocking seats:** more than half the members must say yes, and a "no" from A or B stops the proposal.
- **Room 2, consensus:** the proposal passes only if no member formally objects.
- **Room 3, weighted vote:** yes votes must carry at least 70 of the 100 weight. Weights count only in this room.

Now let **B** say no while everyone else says yes.

<!-- tapestry-visual:start id=ch06.it01.v1 -->
![Three rooms receive one proposal with member B objecting. It stops in the blocking-seat room and the consensus room, and passes in the weighted-vote room because the yes stacks cross the pass line.](Attachments/ch06_it01_v1.webp)
*Same members, same objection. Only the rule differs.*
<!-- tapestry-visual:end id=ch06.it01.v1 -->

Rooms 1 and 2 both say **stopped**, but for different reasons. In Room 1 it matters *who* objected. In Room 2 any objector would have been enough.

#### Representational: change the objector

| Who says no | Room 1: blocking seats | Room 2: consensus | Room 3: weighted (yes weight) |
| --- | --- | --- | --- |
| Nobody | Passes | Passes | Passes (100) |
| E | Passes | Stopped | Passes (92) |
| B | Stopped | Stopped | Passes (75) |
| A | Stopped | Stopped | Stopped (60) |

Read across the E row, then down the Room 2 column. E has the least weight, yet in Room 2 its objection is as decisive as A's.

#### Passing is not the same as doing

Suppose the patrol passes. Two more features now matter.

- The members may have said in advance, "Our Maritime Chief may send up to two ships for up to 30 days without calling a new meeting." The Chief can then move fast, but only inside those limits.
- The organisation in this story owns no ships. Members must supply them. If those with ships do not, the decision stays largely on paper.

#### Abstract: three terms and one invariant

- **Decision rule:** the condition that members' positions must meet for something to count as the body's decision. It covers who has a say and how that say is counted.
- **Delegated authority:** power that members hand in advance to a smaller group or an official, to decide certain things within limits.
- **Means of implementation:** the people, money, equipment or national legal changes that turn a decision into action, together with whoever controls them.

> **Invariant:** A body produces an action when (a) the rule is satisfied, or a delegate acts within its limits, **and** (b) whoever controls the needed means actually supplies them.

```mermaid
flowchart TD
    P["Proposal or crisis"] --> Q{"Within delegated authority?"}
    Q -- "Yes" --> D["Delegate decides within limits"]
    Q -- "No" --> R{"Members satisfy the decision rule?"}
    R -- "No" --> N["No decision by the body"]
    R -- "Yes" --> M{"Are the needed means supplied?"}
    D --> M
    M -- "Fully" --> A["Action as decided"]
    M -- "Partly" --> W["Weaker action"]
    M -- "Not at all" --> X["Decision mostly on paper"]
    N --> O["Members may still act alone or in groups"]
```

---

### First-Principles Mechanism & Misconceptions

#### Why the rule matters

A body has to balance two dangers you already know. An easy rule lets it act quickly, but a member may be pulled into something it opposes (**entrapment**). A demanding rule protects each member from that, but a threatened member may find that help never gets approved (**abandonment**).

A challenger can read the rule too. Under consensus, Karsa does not need to win over all five states. Persuading or pressuring **one** may be enough. That can weaken deterrence, because a threat is less credible when the challenger doubts it will ever be approved.

#### Worked example: the IMF through all three questions

The International Monetary Fund (IMF) lends to countries in financial trouble. Voting there is weighted.

**Step 1: Who decides?** The top body, the Board of Governors, has handed daily authority over lending and operational policy to a 25-member Executive Board. That is delegated authority. *Why it matters:* a loan does not require a fresh meeting of every member government's governor. [congress](https://www.congress.gov/crs_external_products/IF/PDF/IF10676/IF10676.14.pdf)

**Step 2: By what rule?** Major policy decisions need 85% of voting power, and the United States holds 16.49%. If the US says no, the most that can say yes is: [congress](https://www.congress.gov/crs_external_products/IF/PDF/IF10676/IF10676.11.pdf)

$$
100\% - 16.49\% = 83.51\% < 85\%
$$

So the US alone can block those major decisions. *Why it matters:* the threshold, combined with the share, creates the block.

**Step 3: Change the subject, recheck the rule.** Individual loan programmes need only a simple majority, so the US cannot block one by its own votes. It may still have great influence through persuasion and coalitions. [atlanticcouncil](https://www.atlanticcouncil.org/blogs/econographics/why-congress-should-approve-the-imf-quota-increase/)

**Step 4: With what tools?** The main tool is money that members have committed to the Fund. *Why it matters:* a lending body without resources could approve a loan and have nothing to send.

#### Faded example

Return to the invented patrol in Room 3. **B** objects. The patrol needs 6 ships. A has 2 available, B has 8, and the others have none. No delegated authority covers this mission.

- **Step 1 (done):** The members decide, since nothing was delegated.
- **Step 2 (your turn):** Does it pass?
- **Step 3 (your turn):** Can it be carried out as written?

> [!question] Complete steps 2 and 3  
> Give the yes weight, then count the available ships. Assume B will not supply ships for a mission it opposed.

> [!check]- Answer & Why  
> **Step 2:** It passes: $40 + 15 + 12 + 8 = 75$, which is at least 70.  
> **Step 3:** It cannot be carried out as written: only 2 of the 6 ships are available. The rule let the majority outvote B, but it did not give the organisation B's ships. Expect a smaller patrol, a delay, or bargaining to win B's cooperation.

#### Misconception 1: "The body acts on its own, apart from member power"

> [!question] Predict  
> Most NATO members wanted Sweden admitted soon after it applied in 2022. NATO is a large, permanent organisation with its own headquarters. Could it simply admit Sweden?

> [!check]- Answer & Why  
> **Refute:** No. Admitting a member needs every existing member's agreement. Turkey and Hungary delayed approval, and Sweden did not join until March 2024.  
> **Repair:** The headquarters and officials can prepare, persuade and broker. The decision still runs through member governments under the rule. More broadly, NATO reaches its decisions by consensus and holds no votes. [nato](https://www.nato.int/cps/em/natohq/topics_49178.htm)

#### Misconception 2: "The body is just a puppet and changes nothing"

> [!question] Predict  
> If an organisation only did whatever its strongest member wanted, what should happen when you change its decision rule but keep the members and their preferences the same?

> [!check]- Answer & Why  
> **Refute:** A pure puppet would give the same result every time. In our rooms it does not. When E objects, Room 2 stops the patrol although A, the strongest, wants it. The NATO delay shows the real-world version: members with less power than the United States could hold up something it supported.  
> **Repair:** Power shapes which rules get written and how members bargain under them. The rules then change who can block, who must be persuaded, and how fast action can happen.

#### Boundary conditions

- **Paper rule and practice can differ.** At the World Trade Organization (WTO), consensus is the usual practice, although the founding agreement also provides for voting. Check both. [wto](https://www.wto.org/english/thewto_e/acc_e/cbt_course_e/c2s2p1_e.htm)
- **Consensus is not everyone cheering.** At the WTO it holds if no member present formally objects. A reluctant member can stay silent and let a decision through. [wto](https://www.wto.org/English/thewto_e/acc_e/cbt_course_e/c2s2p1_e.htm)
- **One body can use different rules** for different subjects, as the IMF example showed.
- **Not every decision needs ships or loans.** For a new trade or legal commitment, the means may be each government changing its own conduct or law.
- **A passed decision is not world police.** Compliance still depends on members and on pressures such as reciprocity and reputation.
- **Trade ties do not guarantee restraint.** Britain and Germany traded heavily with each other before 1914 and still went to war. A trade body's decision rule does not give it any control over armies.

---

### Contrasting Cases

| Feature | NATO | IMF | APEC (Asia-Pacific Economic Cooperation) |
| --- | --- | --- | --- |
| Who decides | All member governments | Governors, with much delegated to a Board | Member economies |
| Rule | Consensus | Weighted votes, with higher bars for some matters | Consensus |
| Main tools | Mostly what members supply, plus some shared assets | Pooled financial commitments | Each economy's own voluntary action |
| Prediction question | Will any ally formally block, and who will contribute? | Which votes reach the required share? | Will each economy follow through by choice? |

NATO and APEC both use consensus, yet they are not the same design. APEC's commitments are **non-binding**: members accept no legal duty to carry them out. The same rule can sit on top of very different tools.

The Association of Southeast Asian Nations (ASEAN) adds a further twist. Its charter makes consultation and consensus the basis for decisions, and lets the leaders' summit take up cases where consensus fails. [cambridge](https://cambridge.org/core/product/identifier/CBO9789814620628A062/type/BOOK_PART)

**Non-example:** Three governments separately choose to send ships to the same waters and announce it on the same day. There may be real power on the water, but no multilateral body has decided anything. No shared rule turned their positions into one organisation's decision.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, state the three questions. Then explain why a "yes" to the first two may still produce no action.

> [!check]- Answer & Why  
> Who decides, by what rule, and with what tools. A valid decision can still lack means of implementation, because the ships, money or legal changes may be controlled by members who do not supply them.

> [!question] 2. Discrimination  
> Label each as **decision rule**, **delegated authority** or **means of implementation**.  
> (i) "The director may release emergency funds up to a set limit without a meeting."  
> (ii) "A measure passes with two-thirds of members."  
> (iii) "Two members have offered transport aircraft."

> [!check]- Answer & Why  
> (i) Delegated authority: power handed over in advance, with a limit.  
> (ii) Decision rule: it says when positions count as a decision.  
> (iii) Means of implementation: it says what is available to carry a decision out, and from whom.

> [!question] 3. Novel transfer: test an intelligence estimate  
> An analyst writes: "It is very likely the River League will send its joint monitoring force this month, because 9 of 11 members support it. Moderate confidence."
>
> You learn that the League decides by consensus. One of the other two members says it will formally object. The other dislikes the plan but will not object. The League's secretary may send up to 10 unarmed observers without a vote, and members have already provided them.
>
> Find the faulty key assumption, rewrite the judgment, and name one indicator to watch.

> [!check]- Answer & Why  
> **Faulty assumption:** that broad support is enough. It fails the linchpin test, since removing it collapses the conclusion.  
> **Rewrite:** "It is unlikely the League will approve the full force this month unless the objector changes position. The secretary could send up to 10 observers." How confident you are should depend on how reliable and credible the reporting on the objection is.  
> **Indicator:** the objector signals a condition under which it would stay silent, or a bargain is offered to it. Under consensus it needs only to stop objecting, not to become a supporter.

> [!question] 4. Spiral link  
> A weighted vote passes a rule, and an outvoted member ignores it. Does the successful vote mean a higher enforcer will now compel it? What else could move it?

> [!check]- Answer & Why  
> No. A decision rule settles what the body has decided; it does not remove anarchy, meaning there is still no higher enforcer. Compliance may come from reciprocity, reputation costs, lawful countermeasures or benefits the member does not want to lose. Whether these are enough depends on the case.

---

### Retention Anchors

**Primitives**

- **Decision rule:** what turns members' positions into the body's decision.
- **Delegated authority:** advance permission to decide within limits.
- **Means of implementation:** what carries the decision out, and who controls it.

**Causal edges**

- More members able to block → more ways to stop action, and more protection against entrapment.
- Wider delegation → faster action within the limits.
- Decision without supplied means → weak or paper action.
- Challenger sees an easy block → may target that member → credibility can fall.

**Refuted**

- "Bodies act apart from member power." Members decide, delegate and supply.
- "Bodies are mere puppets." Rules change who can block and what can pass.
- "A vote creates enforcement from above." It does not.

**Field card:** *Who decides? By what rule? With whose tools?*
