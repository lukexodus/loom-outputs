## Mandates That Wait for a Law

**Refresher (ch02.it02):** Branches check one another, so a court can declare that Congress gravely abused its discretion, but Republic Acts are still written through the lawmaking process.

*Legal status is as of December 30, 2026.*

### Advance Organizer

You already ask what the law permits (the **constitutional constraint**). This unit adds a harder question: **can a constitutional sentence actually do anything yet?**

A sentence can sit in the highest law of the land and still not be usable against a particular person. To diagnose that, you need to know what piece is missing, who can supply it, and what happens while they do not.

> [!question] Entry Prediction  
> It is 2027. In a made-up town in Iloilo, Ramon files a **certificate of candidacy** (the sworn form for running) for vice mayor in 2028. His sister is the sitting mayor. A rival asks **COMELEC** (the Commission on Elections) to disqualify him, citing the Constitution's ban on "political dynasties" and the 2026 Supreme Court ruling. Assume no new law has passed.
>
> What happens on this ground?
>
> - (a) He is disqualified because the Constitution says "prohibit."
> - (b) He is disqualified because the Supreme Court has now ruled.
> - (c) He is not disqualified.

> [!check]- Answer & Why  
> **(c).** The Constitution leaves the meaning of "political dynasties" to a law. The 2026 ruling told Congress to write that law, but did not write it. COMELEC has no legal test to apply to Ramon. The rest of this unit explains why.

---

### Intuition to Formalism

#### Concrete: two constitutional sentences

**Sentence 1 works on its own.** In 1987, a man named Valentin Legaspi asked whether two sanitarians working for Cebu City had passed the required civil service qualification. The Civil Service Commission refused to say. Article III, Section 7 recognizes the people's right to information on matters of public concern, subject to limits "as may be provided by law." In *Legaspi v. Civil Service Commission*, the Supreme Court applied that right directly, without waiting for Congress to pass an access law.

**Sentence 2 has a blank in it.** Article II, Section 26 reads:

> The State shall guarantee equal access to opportunities for public service, and prohibit political dynasties as may be defined by law.

What exactly is a "political dynasty"? The sentence does not say. Treat it for now as an **unfilled blank**; a later chapter takes the definition apart.

#### Representational: what does "by law" do?

| Test | Right to information | Dynasty prohibition |
| --- | --- | --- |
| Is the core thing stated? | Yes: a right to information | Named, but not defined |
| What is a later law for? | To **limit** the right | To **define** what is banned |
| Without that law | The right still applies | No candidate can be tested against it |

The phrase "by law" alone settles nothing. Ask what job the missing law would do.

#### Representational: the chain from text to ballot

```mermaid
flowchart TD
    A["1987: Art. II, Sec. 26<br/>prohibit, as defined by law"] --> B{"General law defining<br/>the prohibition?"}
    B -- "No" --> C["COMELEC has no test<br/>to apply to candidates"]
    C --> D["No disqualification<br/>on this ground"]
    B -- "No" --> E["Congress must write one"]
    E --> F["No law passed<br/>1987 to 2026"]
    F --> G["2026: Court declares breach<br/>and orders Congress to act"]
    G --> E
    E -- "If enacted" --> H["A rule that can be<br/>applied to candidates"]
```

Notice the loop: the ruling sends the problem **back to Congress**. It does not jump to the ballot.

#### Abstract: the rule

- A **self-executing** provision can be applied to a real case now, without any further law.
- A **non-self-executing** provision cannot be applied that way until a further law supplies something missing.
- An **enabling law** is the law that supplies the missing piece, such as a definition, a procedure, or a penalty.
- **Legislative inaction as a constraint** means that because the lawmaker has not acted, the piece stays missing and the old situation continues.

> **Invariant:** For each thing a provision commands, ask: *Can an official apply this to this person today? If not, what is missing, and who can supply it?*

---

### First-Principles Mechanism & Misconceptions

#### Why leave a blank at all?

A constitution can settle a **goal** while postponing **details**. Here, the 1986 drafting commission could not agree on which family relationships and public positions should be covered, so it left the definition to Congress. [sc.judiciary.gov.ph](https://sc.judiciary.gov.ph/press-briefer-september-16-2026/)

The benefit is flexibility. The cost is that the body filling the blank can stall.

#### Why the blank stayed empty

Four causes stacked up.

1. **Lawmaking has several gates.** A bill needs the House, the Senate, and then the President's signature or lapse into law (or a veto override). Failure at any gate stops it.
2. **Inaction is the default.** Passing a law takes repeated action. Letting a bill die takes none.
3. **Interests point against it.** Many lawmakers come from political families that a strict law could affect. The Court said the long inaction suggests lack of interest, convenient avoidance, or self-interest. [sc.judiciary.gov.ph](https://sc.judiciary.gov.ph/press-briefer-september-16-2026/)
4. **The courts did not break the deadlock.** Earlier rulings described the provision as non-self-executing. [manilatimes](https://www.manilatimes.net/2026/09/17/news/national/court-orders-congress-legislate-dynasty-ban/2426849)

Bills did exist. A 1987 Senate bill passed the Senate on third reading (the chamber's final vote) but not the House. The Court counted at least 71 bills from the 8th to the 19th Congress. Filing a bill, or passing it in one chamber, does not make a Republic Act. [sc.judiciary.gov.ph](https://sc.judiciary.gov.ph/wp-content/uploads/2026/09/263934.pdf)

**Apply the replacement test.** Put one honest representative in place of one self-interested one. That changes one vote among hundreds and none in the Senate. [Inference] The outcome is therefore better explained by rules and incentives than by any one person's character.

#### Misconception 1: "The Constitution says prohibit, so they are disqualified"

> [!question] Predict  
> "Supreme law outranks every statute. So its word *prohibit* must disqualify people even without a statute." Where does this argument break?

> [!check]- Refute and Repair  
> **Refute:** Rank and readiness are different questions. Rank says which rule wins when two clash. Readiness says whether a rule contains enough to decide a case. Section 26 ranks at the top, yet does not say whom the ban covers.
>
> **Repair:** "The prohibition is binding, but disqualifying a particular candidate needs a legal definition."

**Boundary condition:** Do not assume that everything in Article II (the list of principles and state policies) waits for a law. In *Oposa v. Factoran* (1993), the Court treated the Article II right to a balanced and healthful ecology as one people could invoke in court. Location is a clue, not the whole test.

#### What the 2026 ruling did

The case is *Kapatiran Party v. Congress*, decided August 26 and made public September 16, 2026. The Court unanimously held that the Constitution requires Congress to enact the law, and that 39 years of failure was grave abuse of discretion. A majority also granted **mandamus** (a court order to perform a legal duty), calling this a highly exceptional case. [sc.judiciary.gov.ph](https://sc.judiciary.gov.ph/press-briefer-september-16-2026/)

| Question | Before the ruling | After the ruling |
| --- | --- | --- |
| Is Congress in breach for not legislating? | No such declaration | **Yes** |
| Will the Court order Congress to act? | It had refused | **Yes**, by majority |
| Is the provision labeled non-self-executing? | Yes | **That label was abandoned** |
| Who defines "political dynasty"? | Congress | Congress |
| Can COMELEC disqualify on Section 26 alone? | No | **No** |
| Is there a fixed deadline? | No | No, but action is due at the earliest opportunity |

#### The subtle part: the label changed, the ballot did not

The Court vacated the earlier pronouncement that the provision is not self-executing. Yet it also held that COMELEC cannot be ordered to disqualify candidates while no law defines the prohibition. [sc.judiciary.gov.ph](https://sc.judiciary.gov.ph/wp-content/uploads/2026/09/263934.pdf)[sc.judiciary.gov.ph](https://sc.judiciary.gov.ph/press-briefer-september-16-2026/)

[Inference] The clearest way to hold both is to split the sentence by its audience:

- **The duty aimed at Congress** binds now, and a court can declare it breached.
- **The disqualification aimed at candidates** still cannot be applied without an enabling law.

So do not answer an exam or policy question with only "self-executing" or "non-self-executing." Say **which command** you mean.

#### Misconception 2: "The Supreme Court banned political dynasties in 2026"

> [!question] Predict  
> A post says: "Dynasties are now illegal. The Supreme Court said so." Name what is right and what is wrong.

> [!check]- Refute and Repair  
> **Right:** The Constitution commands a prohibition, and the Court said Congress must carry it out.
>
> **Wrong:** The Court left the definition, scope, and contents of the law to Congress. The ruling does not immediately disqualify candidates based on family connections.  
> [sc.judiciary.gov.ph](https://sc.judiciary.gov.ph/press-briefer-september-16-2026/)[newswav](https://newswav.com/article/court-orders-congress-legislate-dynasty-ban-A2609_vUhCgv)  
> **Repair:** "The Court ordered Congress to make the ban operational."

#### Where the bill stands

The House approved House Bill 8389 on third reading on June 3, 2026. The Senate counterpart was still pending on second reading (the stage for debate and amendment) in early October. My searches found no later Senate passage and no enacted law by December 30. [Unverified] I also did not establish whether any request to reconsider the ruling was filed. [bworldonline](https://bworldonline.com/the-nation/2026/09/17/778180/dynasty-bill-timeline-up-to-congress/)[manilatimes](https://www.manilatimes.net/2026/10/03/news/congress-urged-to-pass-true-anti-political-dynasty-law/2438315)

---

### Contrasting Cases

#### Worked example: a youth council candidacy

A candidate for chair of a Sangguniang Kabataan (the barangay youth council) swears that no close relative holds elected office there. In fact, his mother sits on the barangay council.

| Step | Finding | Why this step matters |
| --- | --- | --- |
| 1. Find the command | Relatives are restricted from this youth office | You need the exact office and rule |
| 2. Look for the supplying law | Republic Act 10742, passed in 2016 | It states who is barred |
| 3. Find who can apply it | COMELEC, subject to court review | A rule needs an enforcer |
| 4. Decide | His candidacy can be cancelled | The test can be applied to facts [sc.judiciary.gov.ph](https://sc.judiciary.gov.ph/wp-content/uploads/2026/09/263934.pdf) |

This happened: in *Calubag v. COMELEC* (April 2026), the Court upheld cancellation of such a candidacy. [sc.judiciary.gov.ph](https://sc.judiciary.gov.ph/wp-content/uploads/2026/09/263934.pdf)

**The limit:** Narrow restrictions in the youth council law and in Bangsamoro election and local government codes do not satisfy the broad constitutional command. A rule for one office or region does not fill the blank for the whole country. Iloilo does not borrow Bangsamoro's rule, and Manila's situation does not describe either. [sc.judiciary.gov.ph](https://sc.judiciary.gov.ph/press-briefer-september-16-2026/)

#### Faded example: you finish it

Article VI, Section 32 tells Congress to provide, as early as possible, a system of **initiative**, where voters directly propose and pass laws. It is 1988. No such system has been enacted. A group in Davao wants to start one.

> [!question] Complete steps 2 to 4
>
> 1. **Command:** Congress must set up a system for voters to propose laws.
> 2. **Missing piece:** ?
> 3. **Who supplies it:** ?
> 4. **Result for the Davao group today, and what would change it:** ?

> [!check]- Answer & Why  
> 2. The working system: how to petition, how signatures are checked, and how the vote is held.  
> 3. Congress, through an enabling law.  
> 4. The group cannot yet run the process. An enabling law would change that, and Republic Act 6735 arrived in 1989.
>
> **Why it matters:** An enabling law can also be incomplete. In *Santiago v. COMELEC* (1997), the Court found that the same Act was inadequate for initiatives to amend the **Constitution**, a different use from proposing ordinary laws.

This route is live today: retired Justice Antonio Carpio plans a signature drive from January 2027 for a stricter anti-dynasty law, bypassing Congress. A plan to gather signatures is not yet a law. [tribune](https://tribune.net.ph/2026/12/30/carpio-eyes-75-million-signatures-to-bypass-congress-on-anti-dynasty-law)

#### Side by side

| Case | Missing piece? | What follows |
| --- | --- | --- |
| Right to information (*Legaspi*) | None needed to invoke it | A court can apply it |
| Youth council restriction | Supplied, for that office | It can be enforced there |
| General dynasty disqualification | Definition missing | No disqualification yet |
| **Non-example:** an ordinary ferry-subsidy bill stuck in committee (hypothetical) | No constitutional command to pass it | Inaction blocks the subsidy, but is not by itself a constitutional breach |

The last row matters. **Legislative inaction can be a constraint without being a violation.**

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain in three or four sentences why the dynasty prohibition could stay unenforced for decades.

> [!check]- Answer & Why  
> The text left the definition to Congress. Without a definition, COMELEC had no test to apply. Congress could leave the blank empty simply by not completing a bill, and many members had interests against a strict one. Before 2026, the Court's position did not force action.
>
> A strong answer links **text, missing piece, actor, and incentive**. "Politicians are corrupt" skips the mechanism.

> [!question] 2. Discrimination  
> Classify each claim as true or false.
>
> - A. "Any constitutional provision containing *by law* is non-self-executing."
> - B. "A provision can bind Congress even when it cannot yet disqualify a candidate."
> - C. "Because 71 or more bills were filed, Congress had completed its duty."
> - D. "Every bill Congress fails to pass shows a constitutional violation."

> [!check]- Answer & Why
>
> - **A: False.** In the information clause, a later law limits a right that already applies.
> - **B: True.** The duty and the disqualification have different audiences.
> - **C: False.** A filed bill has no legal force as a law.
> - **D: False.** A violation needs a duty. Most bills are policy choices.

> [!question] 3. Novel transfer  
> Suppose a constitution said: "The State shall prohibit exploitative fish trading, as may be defined by law." (This clause is invented.) After 30 years there is no law. A fisher in Bikol asks a court to punish a trader, and also to declare that the legislature failed its duty. Diagnose both requests. Name the binding constraint on punishment and one thing that would change your answer.

> [!check]- Answer & Why  
> **Punishment:** Not available on this clause alone. "Exploitative" is undefined and no penalty is stated. The binding constraint is the missing enabling law.
>
> **Failed duty:** There is an argument, using reasoning like the 2026 ruling: "shall" creates a duty, and "as may be defined" governs its contents. Success is not automatic. The text, drafting history, and length of delay matter, and the Court called its order exceptional.
>
> **What would change the punishment answer:** An existing law that already bans the trader's specific conduct, or a new enabling law in force when the conduct happens. The first is a separate legal ground, so always check for it.

> [!question] 4. Spiral link: Rules With Ranks  
> COMELEC issues its own definition of "political dynasty" and uses it to disqualify Ramon, with no Republic Act. A supporter says, "It only carries out the Constitution." What is the problem?

> [!check]- Answer & Why  
> The Constitution assigns the definition to **law**. An election agency's rule ranks below a Republic Act and cannot take Congress's place. The ruling indicates that COMELEC cannot create its own grounds for disqualification. A higher-ranked goal does not give every lower body power to fill in its contents. [newswav](https://newswav.com/article/court-orders-congress-legislate-dynasty-ban-A2609_vUhCgv)

---

### Retention Anchors

**Primitives**

- **Self-executing:** can be applied now.
- **Non-self-executing:** needs a further law before it can be applied that way.
- **Enabling law:** supplies the missing piece.
- **Legislative inaction:** can block a result, with or without breaching a duty.

**Causal edges**

- Undefined term → no test for candidates → no disqualification.
- Several lawmaking gates + adverse interests → inaction persists.
- 2026 ruling → duty declared and Congress ordered to act → a law is still needed.

**Refuted**

- "*Prohibit* disqualifies immediately." The definition is missing.
- "The Court banned dynasties." It ordered Congress to legislate.
- "Bad individuals explain it all." Apply the replacement test.
- "One local or regional rule means the whole country has one." Check the office and place.

**Four-question diagnosis:** *Which command? What is missing? Who can supply it? What evidence would show it has been supplied?*
