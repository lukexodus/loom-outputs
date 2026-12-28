## EU: Pooled Sovereignty and Supranational Law

### Advance Organizer

You have asked of any institution **who decides, by what rule, and with what tools**. You have seen ASEAN answer with consensus and non-interference, and you have seen how international law seeks compliance with no police force.

The European Union (EU), a union of 27 European states, is the hard test case. In a crisis, an analyst needs to know two things:

1. **Can one objecting government stop this measure?**
2. **If the measure passes, what happens when that government's own law says otherwise?**

Some players you need first:

| Body | Plain description |
| --- | --- |
| **European Commission** | The EU's executive. It proposes most laws and can take members to court. |
| **Council of the EU** ("the Council") | One government minister from each member. They vote. |
| **European Parliament** | Directly elected. It must also approve most EU laws. |
| **Court of Justice of the EU** (CJEU) | The EU's top court. It has the final word on what EU law means. |

> [!question] Entry Prediction  
> In early 2026, Hungary opposed two measures aimed at Russia:
>
> - **A:** a law phasing out imports of Russian gas
> - **B:** a new round of sanctions on Russia
>
> Write down which of these Hungary could stop on its own: A, B, both, or neither. Add one sentence saying why.

> [!check]- Answer & Why  
> **Only B.** The gas law was passed as trade and energy law, where members can be outvoted. Sanctions are foreign policy, where each member can say no. The same country and the same adversary gave opposite results because the **voting rule attaches to the legal subject**. It does not attach to how important or political the issue feels.

---

### Intuition to Formalism (Concreteness Fading)

#### Concrete: two files, two outcomes

**File A, the gas ban.** On 26 January 2026, ministers approved it. Twenty-four members voted in favour, Hungary and Slovakia voted against, and Bulgaria abstained. It became law anyway. Hungary then challenged it at the Court of Justice. [spglobal](https://www.spglobal.com/energy/en/news-research/latest-news/lng/012626-eu-finalizes-ban-on-russian-gas-lng-by-2027)[telex](https://telex.hu/english/2026/02/02/hungary-challenges-eu-ban-on-russian-gas-at-eu-court-of-justice)

**File B, sanctions.** In February 2026, Hungary and Slovakia vetoed a new sanctions package, and Hungary also held up a €90 billion loan to Ukraine. Both measures stayed stuck until 23 April, after the two lifted their vetoes and a pipeline carrying Russian oil to them reopened. [ansa](https://www.ansa.it/nuova_europa/en/news/countries/hungary/2026/02/24/eu-sanctions-and-90-billion-for-ukraine-fail-vetoed-by-budapest-and-bratislava_c569a519-8301-465c-9413-3dd42e66fa82.html)[kyivpost](https://www.kyivpost.com/post/74597)

#### Representational: two voting rules

A **qualified majority** is a vote that passes only if it clears a set bar for the number of countries *and* a set bar for the share of people they represent. Using this method is called **qualified majority voting (QMV)**.

|  | **Unanimity** | **QMV** |
| --- | --- | --- |
| To pass | No member votes against | At least 55% of members (15 of 27), representing at least 65% of the EU population |
| Can one member stop it? | **Yes** | **No** |
| Effect of abstaining | Does not stop adoption | Counts the same as voting no |
| Typical subjects | Foreign and security policy, admitting new members, long-term budget, most taxation | Trade, the single market (the shared rulebook for buying, selling and working across members), energy, most asylum law [consilium.europa.eu](https://www.consilium.europa.eu/en/council-eu/voting-system/qualified-majority/) |

QMV is the ordinary case. It covers about 80% of EU legislation. [consilium.europa.eu](https://www.consilium.europa.eu/en/council-eu/voting-system/qualified-majority/)

One extra clause matters. A group stopping a measure must contain at least four states. With fewer than four against, the measure counts as passed. Such a group is called a **blocking minority**. [consilium.europa.eu](https://www.consilium.europa.eu/en/council-eu/how-does-the-council-vote/qualified-majority/)

#### Worked Example: the gas ban

**Step 1. Find the subject.** The ban was a Commission proposal built on trade and energy powers, so QMV applies. *Why first:* the rule decides whether counting is even needed.

**Step 2. Count the states in favour.** $24 \ge 15$, so the first bar is cleared. *Why:* this stops a few very populous states from legislating alone.

**Step 3. Check the population bar.** Only 3 states did not vote yes. That is fewer than four, so the bar counts as met. (Their actual population share was small, roughly 5%.) *Why:* this stops a few large states from blocking everyone else.

**Step 4. State the legal result.** The law binds all 27, including the two that voted no.

**Step 5. Find the objector's remaining move.** Hungary could not veto, so it argued in court that choosing the energy mix belongs to national governments. *Why it matters:* under QMV the fight often shifts to **which legal power the measure rests on**, because that selects the voting rule. [spglobal](https://www.spglobal.com/energy/en/news-research/latest-news/lng/012626-eu-finalizes-ban-on-russian-gas-lng-by-2027)

#### Faded Example: your turn

> [!question] Three giants say no  
> Germany, France and Italy hold roughly 19%, 15% and 13% of the EU population. All three vote **no** on a Commission proposal. The other 24 vote yes.
>
> 1. Does it pass?
> 2. Malta, with about 0.1% of the population, switches to no. Now what?

> [!check]- Answer & Why
>
> 1. **It passes.** The yes side has 24 states but only about 53% of the population. However, only three states oppose, and stopping a measure requires at least four.
> 2. **It fails.** There are now four opponents, so the population bar applies. The yes side has about 53%, which is below 65%.
>
> Tiny Malta changed the result because it completed the group of four. Under QMV, a member's vote matters through **the coalition it completes**.

#### Abstract: the invariant rule

For a Commission proposal with all 27 voting, let $Y$ be the number of states voting yes and $P_Y$ their share of the population:

$$
\text{Adopted under QMV} \iff Y \ge 15 \;\text{ and }\; \big(P_Y \ge 65\% \;\text{ or }\; 27 - Y \le 3\big)
$$

$$
\text{Adopted under unanimity} \iff \text{number voting against} = 0
$$

Some proposals that do not come from the Commission or the EU's foreign policy chief face a higher bar. The formula above does not cover them.

---

### First-Principles Mechanism & Misconceptions

#### Why would a state agree to be outvoted?

A shared market works only if a rule means the same thing in all member states. If each could veto every update, or cancel a rule later at home, others could not rely on it. Reciprocity would fray.

So members tie their hands in advance. Each accepts that it will sometimes lose, in exchange for confidence that the others cannot walk away from rules *they* dislike.

This is **supranationalism**: states give common institutions authority to make law that binds them, in agreed areas even over their objection, with a court whose rulings they must follow. "Pooled sovereignty" describes the same bargain.

Its opposite is an **intergovernmental** arrangement, in which governments decide among themselves and each keeps its own final say.

The boundaries are important:

- The authority comes from **state consent**, written into treaties.
- It covers only the subjects those treaties hand over.
- A member can still leave, as the United Kingdom did in 2020.

#### Primacy: which law wins?

**Primacy of EU law** means that when valid EU law conflicts with national law, EU law applies. National courts must set the conflicting national rule aside, even if it was passed later.

The CJEU established this in *Costa v ENEL* (1964). A declaration attached to the current treaties acknowledges that case law.

Primacy is contested at the edges. Some national constitutional courts claim the last word where their own constitution is concerned. In December 2025 the CJEU ruled that Poland's Constitutional Tribunal had breached EU law by rejecting primacy, and that Poland could not use its constitutional identity to escape shared obligations. [curia.europa.eu](https://curia.europa.eu/site/upload/docs/application/pdf/2025-12/cp250157en.pdf)

#### Two separate questions

```mermaid
flowchart TD
    A[A member objects to an EU measure] --> B{Which voting rule does the treaty set for this subject?}
    B -->|Unanimity| C{Does it vote against?}
    C -->|Yes| X[Measure stops]
    C -->|No, it abstains| D[Adopted if nobody else votes against]
    B -->|QMV| E{Is the QMV test met without it?}
    E -->|No| X
    E -->|Yes| F[Adopted over its objection]
    D --> G{National law conflicts?}
    F --> G
    G -->|Yes| H[EU law applies: primacy]
    H --> I{Government still does not comply?}
    I -->|Yes| J[Commission sues, CJEU can later impose fines]
```

The top half asks **can I stop it?** The bottom half asks **how hard does it bind?** A tax law needs unanimity to pass, but once passed it has primacy like other EU legislation. Foreign and security policy is the major exception on the second question, because the CJEU's role there is mostly excluded.

#### Misconception 1: "The EU decides everything by unanimity"

> [!question] Predict  
> A commentator says: "Hungary opposes it, so the trade regulation is dead." What would you check?

> [!check]- Answer & Why  
> **Refute:** Trade law generally passes by QMV, so one opponent cannot stop it.
>
> **Repair:** Ask which voting rule applies. If it is QMV, ask whether at least three other states will join Hungary and whether the yes side falls below a required bar.

#### Misconception 2: "EU law binds like any other treaty"

> [!question] Predict  
> A member passes a new national law that contradicts an EU regulation. What should a local judge do? Would an ordinary treaty give the same answer?

> [!check]- Answer & Why  
> **Refute:** The judge must apply the EU rule and set the national one aside. Under an ordinary treaty, the effect inside the country depends on its own constitution. In many countries a later national law can prevail in domestic courts, even though the state is then in breach internationally.
>
> **Repair:** EU membership adds primacy, a standing court that members cannot opt out of case by case, and possible financial penalties.

#### What enforcement really looks like

The CJEU ruled that Hungary had broken EU asylum law. When Hungary did not comply, the Court in June 2024 imposed a €200 million one-off penalty plus €1 million per day. By 2 February 2026 the total had reached about €799 million, of which over €726 million had been deducted from EU budget payments to Hungary. [europarl.europa.eu](https://redmapl3.europarl.europa.eu/RedmapFront/media/reds_iMaQp_Asw/E-10-2026-000574-ASW/E-10-2026-000574-ASW-FF_en.pdf)

This is unusually strong, but it is **not a sovereign enforcer**. The EU sent no police. It withheld money it would otherwise have paid. Collecting a fine also differs from getting the law changed, and the penalty grew precisely because compliance had not followed.

---

### Contrasting Cases

| Case | Could one member stop it? | If outvoted or objecting | Lesson |
| --- | --- | --- | --- |
| **Gas ban, 2026** | No (QMV) | Bound, but may sue | A security goal pursued through trade law escapes the veto. |
| **Sanctions and Ukraine loan, 2026** | Yes (a unanimous step) | Can hold the measure up | A veto can become bargaining leverage. |
| **Refugee relocation, 2015** | No (QMV) | Four states voted against and were still bound | Legal duty and actual compliance can separate. |
| **ASEAN decision (non-example)** | Yes (consensus) | No supranational court overrides national law | Members keep the final say. |

**The veto as leverage.** Hungary linked its veto to the restoration of oil flows. That resembles **compellence**: withhold something until the other side acts. Be careful about why it ended. The pipeline reopened, but Hungary's prime minister had also just lost an election. The timing alone does not show how much each mattered.

**Bound but not compliant.** The 2015 decision moved asylum seekers from Italy and Greece to other members. Slovakia and Hungary challenged it and lost in 2017. In 2020 the CJEU found that Poland, Hungary and Czechia had failed to carry out their obligations. By then the temporary scheme had expired. The ruling settled legal responsibility but could not deliver the relocations on time.

**ASEAN.** A single objection can stop a collective decision. ASEAN does allow some economic commitments to proceed without every member (the "ASEAN Minus X" formula), if members agree to use it. That lets others move ahead. It does not bind the member left out.

Neither body floats free of state power. In the EU, population counts in QMV, so large states weigh more, and every supranational power exists because states granted it.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, state the QMV test. Then explain why a state would accept a system in which it can lose.

> [!check]- Answer & Why  
> At least 15 of 27 states, representing at least 65% of the population, with at least four states needed to stop a measure on population grounds. States accept possible defeat because the same rule stops **others** from vetoing or ignoring commitments they rely on. Each gives up some control to gain predictability.

> [!question] 2. Discrimination  
> For each, say whether one objecting member can stop it:  
> (a) admitting a new EU member  
> (b) a single-market product safety law  
> (c) a new EU tax law  
> (d) an ASEAN joint statement on a sea dispute
>
> For (c), also say what happens after adoption.

> [!check]- Answer & Why  
> (a) **Yes**, unanimity.  
> (b) **No**, QMV.  
> (c) **Yes**, in general unanimity. Once adopted, it has primacy. The voting rule and the legal force are separate questions.  
> (d) **Yes**, consensus.

> [!question] 3. Novel transfer  
> After a cyberattack by a neighbouring state, the Commission and the foreign policy chief offer two responses. Member K opposes both.
>
> - **Measure 1:** asset freezes as foreign-policy sanctions.
> - **Measure 2:** a single-market ban on certain network equipment. 22 states vote yes, representing 62% of the population. Five, including K, vote no.
>
> What happens to each? What changes for Measure 1 if K abstains?

> [!check]- Answer & Why  
> **Measure 1 stops** because sanctions need unanimity. If K abstains and nobody votes against, it **can pass**.
>
> **Measure 2 fails.** It has enough states ($22 \ge 15$) but too little population ($62\% < 65\%$), and there are at least four opponents. K did not stop it alone. It was one part of a sufficient coalition.

> [!question] 4. Intelligence estimate  
> An analyst writes: "K has announced it will oppose the measure, so adoption is very unlikely." Name the linchpin assumption and the evidence you would seek first.

> [!check]- Answer & Why  
> The linchpin is that **the measure needs unanimity**. Check the legal basis in the proposal first. If it is QMV, K's opposition alone tells you little, and "very unlikely" is unsupported until you count likely coalitions. If it is unanimity, also test whether K will actually vote no or might abstain in return for a concession. This separates a public statement (possibly cheap talk) from the action that counts.

> [!question] 5. Spiral link  
> Compared with reciprocity, reputation costs and countermeasures, what does the EU add to secure compliance? What does it still lack?

> [!check]- Answer & Why  
> It adds **compulsory court jurisdiction through membership**, **primacy applied by national judges**, and **financial penalties that can be deducted from EU payments**. It still lacks an EU police or military power that can force a government to change its law. Compliance therefore still depends partly on national institutions and political choices.

---

### Retention Anchors

**Lean primitives**

- **Supranationalism:** states authorise common institutions to make law that binds them, in some areas over their objection.
- **QMV:** 15 of 27 states and 65% of population; four states minimum to stop on population grounds.
- **Primacy:** valid EU law beats conflicting national law.

**Causal edges**

- Legal subject → voting rule → whether one member can stop the measure.
- Adoption as EU legislation → primacy → national courts set conflicting rules aside.
- Continued breach → court case → possible fines → pressure, though compliance is not guaranteed.
- Unanimity → each member holds a veto → the veto can be traded for concessions.

**Refuted**

- ✗ "The EU decides everything by unanimity." Most legislation passes by QMV.
- ✗ "EU law is like any other treaty." It carries primacy and compulsory court oversight in most areas.
- ✗ "Supranational means sovereign enforcement." The EU has strong legal and financial tools, not a police force over its members.
