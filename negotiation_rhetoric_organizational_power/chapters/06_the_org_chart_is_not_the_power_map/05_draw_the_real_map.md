## Draw the Real Map

### Advance Organizer

Nadia, an operations manager, wants her food company to buy a $60,000 set of temperature sensors for its cold storage. On 3 March her boss Tom, the VP of Operations, writes: "Love it. I'll back this." By 14 April nothing has happened, and nobody has said no.

The company org chart shows that Nadia reports to Tom. It does not show what has to happen for this purchase to go through.

**Goal.** Turn emails and meeting notes into a map of who can affect one decision, how they can affect it, and how well you know that.

**What you bring**

- *Said, Done, or Guessed?*: keep what someone stated, what someone did, and what you inferred apart.
- *Killed Without a Single No*: a proposal can die because it never reaches the agenda and the default, "nothing changes," wins.
- *The Deal Both Firms Wanted and Nobody Signed*: "the company wants it" and "a particular person will and can sign it" are different claims.

**When to use this.** Use it when a decision passes through several people, especially if it has stalled or you are about to launch a change. A one-to-one bargain where the other person decides alone rarely needs it.

> [!question] Entry Prediction  
> Nadia plans to send Tom a longer, stronger case with more charts. Will that move the purchase? What would you want to know first?

> [!check]- Answer & Why  
> **Probably not.** Tom has already said he backs it, so a better argument aimed at him has little left to change. Something else may be holding it, such as a second required signature, a missing document, or a full agenda. The reporting line shows none of these clearly.
>
> "Probably" matters. A rival explanation is that "Love it" was politeness. You have what Tom *said*, not yet anything he has *done*.

---

### Conceptual Why + Worked Example

#### Two new tools

A **power map** is a dated diagram of who can affect **one particular decision**, and through what kind of link. It uses four kinds:

| Link | Question it answers | Why it matters |
| --- | --- | --- |
| **Formal line** | Who manages whom? Whose sign-off is required? | Rules assign real authority |
| **Dependence** | Who holds something needed that is hard to get elsewhere? | Low substitutability gives pull |
| **Broker or gatekeeper** | Who connects separate people, or controls what gets through? | Your case may have to pass through them |
| **Veto** | Who can stop this alone? | One refusal or missing signature is enough |

An **evidence grade** is a label on each link saying how strong your support for it is. This unit uses three grades, a working scale built on *Said, Done, or Guessed?*

| Grade | What earns it |
| --- | --- |
| **Done** | You see the link operate, or you have the written rule or chart that creates it |
| **Said** | Someone states it, but you have not seen it operate |
| **Guessed** | You connected the dots yourself |

The grades matter because a map looks equally certain everywhere once it is drawn. A rumor and a written rule become two identical arrows unless you label them.

#### The material

- **Org chart:** The CEO manages Tom, Grace (Finance Director), and Kofi (IT lead). Tom manages Nadia. Grace manages Dev (finance analyst).
- **E1, purchasing policy:** Purchases above $50,000 need sign-off from both the sponsoring VP and the Finance Director.
- **E2, Tom, 3 March:** "Love it. I'll back this."
- **E3, leadership meeting notes, 17 March:** "Sensors held over: no Finance cost sheet." Lena, who prepares the agenda, adds: "No cost sheet, no slot."
- **E4, a colleague:** "Only Dev builds those sheets, and he's buried in the audit."
- **E5, Ruben in Sales:** "Grace listens to Kofi on anything with a data feed."
- **E6, last September's records:** Grace declined a scanner purchase, Kofi emailed her, and she approved it a week later. That same week the supplier cut the price.

#### Step 1: Name the decision and date the map

"Will the company buy these sensors? As known on 14 April."

*Why:* Power depends on the question. Grace's signature is required for this purchase but might not be for a $5,000 one.

#### Step 2: Draw the formal lines first

Take the org chart and E1. Tom and Grace **each** have a veto, because both signatures are required. Tom does not manage Grace, so he cannot simply instruct her to sign.

*Why:* Formal lines are usually the easiest to verify, and they set conditions that informal pull does not erase.

#### Step 3: Add the other links, one sentence each

- No cost sheet means no agenda slot (a gate).
- Nadia needs a sheet that only Dev may be able to build (a dependence).
- Kofi may be a broker who can carry Operations' case to Grace.

*Why:* If you cannot write a link as "who affects whom, and how," you have an impression, not a link.

#### Step 4: Grade each link

| Link claimed | Source | Grade | Reason for the grade |
| --- | --- | --- | --- |
| The reporting lines | Org chart | **Done** | The chart sets them |
| Tom and Grace can each stop it | E1 | **Done** | A written rule creates the requirement |
| No sheet, no slot | E3 | **Done** | The item was actually held over |
| Only Dev can build the sheet | E4 | **Said** | One colleague says so; no one has tried another analyst |
| Kofi's view moves Grace | E5, E6 | **Said** | E6 fits, but the price cut is a rival explanation |

Grade the **exact sentence**. E3 shows that the rule was applied. It does not show that Lena *chooses* what gets on the agenda. That further claim would be only Guessed.

Keep **stance** (what someone would do) apart from **links** (what someone can affect). Tom's power to sign is Done. His support is Said, because he has not signed. Grace's stance is unknown, so write "unknown," not "opposed."

#### The map

Arrows run from whoever has the pull to whoever or whatever it affects. Solid means Done. Dotted means Said or Guessed.

```mermaid
flowchart TD
    CEO["CEO"]
    Tom["Tom, VP Operations<br/>stance: says he backs it"]
    Grace["Grace, Finance Director<br/>stance: unknown"]
    Kofi["Kofi, IT lead"]
    Nadia["Nadia, proposer"]
    Dev["Dev, finance analyst"]
    Lena["Lena, prepares agenda"]
    D{"Buy the sensors?<br/>as of 14 April"}

    CEO -->|"manages: Done"| Tom
    CEO -->|"manages: Done"| Grace
    CEO -->|"manages: Done"| Kofi
    Tom -->|"manages: Done"| Nadia
    Grace -->|"manages: Done"| Dev
    Tom -->|"VETO by sign-off: Done"| D
    Grace -->|"VETO by sign-off: Done"| D
    Lena -->|"GATE, applies sheet rule: Done"| D
    Dev -.->|"DEPENDENCE for cost sheet: Said"| Nadia
    Kofi -.->|"possible BROKER to Grace: Said"| Grace
```

#### Step 5: Test the weak links that could change your plan

Ask two things of each dotted line: "If this is wrong, would I act differently?" and "What evidence would tell the explanations apart?"

The Dev link comes first. If another analyst can build the sheet, the delay may be shortened right away. Nadia can ask Finance, "Who can prepare a cost sheet for a purchase this size, and by when?" The answer is discriminating evidence, and asking accuses nobody. Because Grace manages Dev, she also has the formal authority to move the work to someone else.

#### Step 6: Write down what would make you redraw

Redraw if the policy changes, if Dev or Grace changes role, if the purchase becomes a lease, or if new evidence cuts against a link.

**What the map changed.** The visible block is the missing cost sheet, not a lack of argument aimed at Tom. Kofi might help Grace take the proposal seriously, but even a persuaded Kofi **cannot replace Grace's signature**. Informal influence works alongside formal authority here; it does not cancel it.

---

### Faded Example

A bakery labeled a batch of bars "nut-free" although they contained almonds. Mei, the communications lead, posted a statement at 10:00. It was pulled at 11:02. She now needs a map for releasing a corrected one.

- **Org chart:** Daniel (CEO) manages Mei, Ines (Food Safety Officer), and Paolo (Sales Director). Mei manages Raj (web administrator).
- **N1, policy:** No public statement about product safety goes out without Ines's written sign-off.
- **N2, Daniel, 9:54:** "Looks good, post it." (Mei had sent him the draft at 9:48.)
- **N3, web log:** Raj removed the statement at 11:02 after a message from Ines.
- **N4, Mei's own note:** "Raj is the only one with the website password."
- **N5, a colleague:** "Daniel never releases anything without checking with Paolo."

Steps 1 and 2 are done: the decision is "release the corrected statement, as known today," and the reporting lines are graded Done. Fill in the rest.

> [!question] Faded Steps 3 to 6
>
| Link | Type | Grade | Reason |
| --- | --- | --- | --- |
| Daniel manages Mei | Formal line | Done | Org chart |
| Ines can stop the statement | ? | ? | ? |
| Posting relies on Raj | ? | ? | ? |
| Paolo sways Daniel | ? | ? | ? |
>
> **Step 5:** Which weak link do you test first, and how?  
> **Step 6:** Name one change that would force a redraw.

> [!check]- Answer & Why
>
| Link | Type | Grade | Reason |
| --- | --- | --- | --- |
| Ines can stop the statement | Veto (formal) | **Done** | N1 creates it, and N3 shows her intervention taking effect |
| Posting relies on Raj | Dependence | **Said** | N4 states he is the only one. N3 shows he *can* remove a post, not that *nobody else* can |
| Paolo sways Daniel | Informal influence | **Said, disputed** | One colleague says it, while N2 shows approval within 6 minutes. A quick phone call is still possible, so the link is doubtful, not disproved |
>
> **Step 5:** Test the Raj link first. If he really is the only one and he is unavailable, an approved statement still cannot go up. Ask, "Who else can publish to the site right now?" The Ines veto needs no testing. It needs her signature.
>
> **Step 6:** Examples include a second person getting the password, or the policy changing. A different decision also needs a new map: a price announcement would not fall under N1.
>
> **The blunder:** Daniel sits above Ines on the org chart, but his "post it" was not the sign-off the policy required. Height on the chart did not tell Mei who could stop this statement.

---

### Boundary Conditions & Failure Modes

| Failure | What goes wrong | Guard |
| --- | --- | --- |
| "Informal power is the real power, so skip the chart" | You win over an adviser and still lack the required signature | Draw formal lines first |
| "The map is finished" | You act on links that no longer exist | Date it and list redraw triggers |
| One map for every decision | A veto on safety statements gets assumed for budgets too | One decision per map |
| Counting repeats as proof | Three people repeat one rumor and it looks solid | Trace each claim to its source |
| Reading silence as absence | No email between two people, so you assume no tie | Mark "unknown"; many talks leave no record |
| Careless sharing | A guess about a colleague reads like an accusation | Keep grades visible and limit who sees it |

**Where the map stops.** It shows who can affect the decision, not what will satisfy them. A logical case may still fail against someone's incentive or a threat to their identity. Even a well-designed package trade can leave a real fight over who gets how much.

> [!question] Predict: does the map survive?  
> On 2 May the company raises the two-signature threshold in E1 from $50,000 to $75,000. Nothing else changes. What happens to Nadia's map?

> [!check]- Answer & Why  
> Grace's veto **under E1** no longer applies to a $60,000 purchase. Check what the new rule requires instead, and whether it covers requests already pending. The agenda rule may still require a Finance cost sheet, so the Dev link can remain. One changed rule can remove an arrow without anyone changing jobs.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: The reorganization that missed its date  
> A clinic group plans to move appointment booking from each clinic to one central desk.
>
> - **Org chart:** The CEO manages Amara (Operations Director) and Dr. Haddad (Medical Director). Amara manages Sofia (project lead) and Joel (a clinic manager). Bea is a senior nurse with no staff reporting to her.
> - **Rule:** Any change to how patients get appointments needs the Medical Director's written approval.
> - **Amara, all-staff email:** "Central booking starts 1 June."
> - **Project notes, 20 May:** "Start moved to September. Dr. Haddad has not signed."
> - **Sofia:** "Joel says Haddad won't move until Bea has looked at it."
> - **Email records:** On the last two proposals, Haddad forwarded them to Bea and replied only after her comments.
> - **Attendance lists:** Joel attends both the clinic managers' call and the doctors' meeting.
>
> Build the map as a list or sketch. Grade every link, choose the first one to test, say how, and name a redraw trigger.

> [!check]- Answer & Why  
> **Decision:** adopt central booking, as known on 20 May.
>
| Link | Grade | Why |
| --- | --- | --- |
| CEO manages Amara and Haddad; Amara manages Sofia and Joel | Done | Org chart |
| Haddad can stop it (veto) | Done | Written rule, and the date moved while unsigned |
| Haddad consults Bea before replying | Done | Seen twice in the records |
| Haddad will not sign without Bea's review | Said | Secondhand, from Joel through Sofia. The two past cases fit but do not prove it |
| Joel has access to both groups | Done | Attendance lists |
| Joel actually carries messages between them (broker) | Guessed | Attending is not the same as passing things on |
>
> **First test:** the Bea link, since it changes what Sofia does next. She could ask Haddad, "What do you need in order to decide, and is there anyone whose review you would like?" This lets him name Bea without implying he cannot decide alone. A rival explanation to check is that the two earlier proposals were simply about nursing.
>
> **Redraw if:** the Medical Director or Bea changes role, the rule changes, or the plan no longer changes how patients get appointments.
>
> **Key trap:** Amara's email announced a date. It did not supply the approval. Also, Bea's lack of reports does not show that she lacks influence.

> [!question] Problem 2 (Transfer): A stalled deal with another firm  
> Your March map showed Owen, a distributor's purchasing manager, as your route to a three-year supply contract. In May you receive:
>
> - Owen's auto-reply: "I've moved to logistics. For contracts, contact Hana."
> - Hana's email: "Anything longer than two years goes to our regional board."
>
> What changes on the map, how do you grade it, and what do you do next?

> [!check]- Answer & Why
>
> - **Retire Owen's contracting link** from the current map, and keep the March version as a dated record. He may still know people and be able to introduce you, but that would be Guessed.
> - **Add Hana** as the contact for contracts, based on Owen's message. Her own sign-off authority is unknown.
> - **Add a possible board veto** (ratification) for terms over two years, graded **Said**. It may be a real rule, or a commitment tactic to limit what you can ask for. Request the written rule or the board's review date.
> - **Next:** verify the rule, then compare options. A two-year contract might avoid the board, but giving up the third year could cost you something, and price still has to be bargained.
>
> **Why:** The people changed, so the map had to change. A statement from the other side about its own limits is evidence, but not yet a demonstrated link.

---

### Retention Anchors

**Decision triggers**

- "They said yes, and nothing happened" means: map the decision.
- "We announced it" means: check who had to approve it.
- Someone changes role, or a rule changes, means: redraw.

**Invariants**

- One map covers one decision on one date.
- Every link is a sentence with a grade: Done, Said, or Guessed.
- Informal pull and formal authority both go on the map.
- "Unknown" is a valid entry.

**Error traps**

- Treating a job title as proof of who can stop something
- Treating a friendly adviser as a substitute for a required signature
- Grading a whole person when you should grade one specific claim
- Upgrading a link because it makes a neat story

**One-line recall:** *Name the decision, draw the formal lines, add the other pulls, grade each link, test what matters, and date it.*
