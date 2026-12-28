## Traps Between Levels of Government

### Advance Organizer

**Where you are:** Chapter 2, *Deadlock: Who Can Say No?* So far the people able to say no have mostly been treated as players inside one government. Here they are **whole governments**.

**Two refreshers:**

- *One Decision, Many Hands:* a policy result comes from separate choices by many actors, each with their own incentives and constraints.
- *Why Some Systems Freeze:* more veto players, standing farther apart, make the status quo harder to move.

**The problem this unit solves:** a national government and state governments must decide a program together. Where will it stall, and who will blame whom?

**Words for the German case:**

- **Federal government:** Germany's national government.
- **Länder** (singular *Land*): the 16 states, which have the main responsibility for schools.
- **Bundestag:** the nationally elected chamber of parliament.
- **Bundesrat:** the national chamber where the *state governments* cast votes.

> [!question] Entry Prediction  
> A national government offers €5 billion for digital equipment in schools. The states run the schools, and they want the money. Does it arrive (a) within months, because everyone wants it, or (b) only after years? Write down your choice, the reason, and who you think will be blamed for any delay.

> [!check]- Answer & Why  
> **(b).** About two and a half years passed between announcement and signed agreement. Wanting the *money* is different from wanting the *terms attached to it*. Each government compares the whole package with having no deal. Both levels then had a ready explanation for the delay: the other one.

---

### Concrete-to-Abstract Model

#### The case: money for school technology

This program was called the **DigitalPakt Schule** (Digital Pact for Schools).

1. **October 2016.** The federal education minister announced that Berlin was ready to invest billions in digital school infrastructure. [bpb](https://www.bpb.de/shop/zeitschriften/apuz/293122/digitalpakt-schule/?p=all)
2. **The obstacle.** The federal government's route for paying was to change Article 104c of the constitution. Such a change needs two-thirds support in the Bundesrat as well as in the Bundestag.
3. **The added terms.** The Länder would pay only ten percent of this pact, but half of the cost of later federally funded programs. Berlin also sought reporting duties and access to files in certain cases. [t-online](https://www.t-online.de/digital/id_84944762/streit-um-digitalpakt-laender-stoppen-grundgesetzaenderung-zu-bundeshilfen-fuer-schulen.html)[tagesspiegel](https://www.tagesspiegel.de/politik/digitalpakt-ist-auf-dem-weg-5004619.html)
4. **December 2018.** The Bundesrat voted unanimously to send the bill to the mediation committee, a joint body of both chambers that drafts compromises. Objections crossed party lines. [forschung-und-lehre](https://www.forschung-und-lehre.de/politik/laender-rufen-vermittlungs-ausschuss-an-digitalpakt-gestoppt-1312)
5. **February 2019.** In the compromise talks, the fixed 50 percent state share was dropped. [echo24](https://www.echo24.de/welt/bundestag-billigt-grundgesetzaenderung-zum-digitalpakt-schule-zr-10867574.html)
6. **March to May 2019.** The Bundesrat approved the change unanimously, and the pact was agreed in May 2019. [volksstimme](https://www.volksstimme.de/deutschland-und-welt/politik/digitalpakt-besiegelt-laptops-und-schul-wlan-konnen-kommen-962450)[dserver.bundestag.de](https://dserver.bundestag.de/btd/19/220/1922033.pdf)

The fight was largely about **who would control and pay for future decisions**, more than about whether schools needed equipment.

#### Was anyone simply uninformed?

Apply the information test. Both levels knew about the program and said they wanted it. Telling them again that schools needed equipment would not have removed the dispute. An **ignorance explanation** is weak here. An **incentive explanation** fits better: the states were protecting their budgets and their authority.

#### The same case on a line

These positions are **illustrative numbers**, not measurements. On this line, 0 means the states decide alone and 10 means the national government decides.

**Figure: The states' acceptance range (svg_diagram)**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 170" role="img" aria-label="Line from 0 to 10. Status quo at 2, states' ideal at 4, compromise at 5, first bill at 7, nation's ideal at 8. States accept points strictly between 2 and 6." style="max-width:100%;height:auto">  
 <rect x="152" y="75" width="224" height="30" fill="currentColor" opacity="0.15" />  
 <line x1="40" y1="90" x2="600" y2="90" stroke="currentColor" stroke-width="2" />  
 <g fill="currentColor" font-family="sans-serif" font-size="13" text-anchor="middle">  
 <text x="264" y="25">States accept: between 2 and 6</text>  
 <circle cx="152" cy="90" r="6" /><text x="152" y="125">Status quo: 2</text>  
 <circle cx="264" cy="90" r="6" /><text x="264" y="125">States' ideal: 4</text>  
 <circle cx="320" cy="90" r="6" /><text x="320" y="60">Compromise: 5</text>  
 <circle cx="432" cy="90" r="6" /><text x="432" y="60">First bill: 7</text>  
 <circle cx="488" cy="90" r="6" /><text x="488" y="125">Nation's ideal: 8</text>  
 <text x="80" y="160">0: states decide</text>  
 <text x="560" y="160">10: nation decides</text>  
 </g>  
</svg>

- **First bill (7):** it is 3 steps from the states' ideal, while the status quo is only 2 steps away. The states say **no**.
- **Compromise (5):** it is 1 step from their ideal. The states say **yes**.
- The national government also prefers 5 to the status quo, so 5 lies in the **win set** (the options every veto player prefers to no deal).

#### The structure underneath

```mermaid
flowchart TD
    A["National government proposes a program plus terms"] --> B{"Do enough state governments prefer it to no deal?"}
    B -->|Yes| C["Joint decision passes"]
    B -->|No| D["Stall: old arrangement stays"]
    D --> E["National level: the states blocked it"]
    D --> F["State level: the terms were unacceptable"]
    E --> G["Voters struggle to tell who is responsible"]
    F --> G
    D -->|Renegotiate terms| A
```

#### Three new ideas

**1. Intergovernmental veto:** one level of government, or enough of its units, can stop what another level wants because its agreement is required. It is an institutional veto with a special feature: the veto player is a government with its own voters and budget.

**2. Joint-decision trap** (a term associated with the political scientist Fritz Scharpf): levels of government get stuck with a poor arrangement when three things combine.

- They must decide **jointly**.
- Agreement needs a **very high threshold**, at or near everyone.
- **No agreement** leaves the old arrangement in place.

It is a *trap* because changing the joint-decision rule itself usually needs the same hard agreement. The DigitalPakt eventually escaped its stall. A full trap is more stubborn: the same blockage keeps returning and the arrangement behind it stays put.

**3. Blame shifting:** when responsibility is shared, each side attributes the failure to the other. The **survival question** explains why: officials who need voters' support gain by placing the fault elsewhere. It need not involve lying, since each side can point to something the other really did.

In December 2018, the federal education minister said responsibility now rested with the state premiers. The premier of Baden-Württemberg, a state leader, insisted the delay was not due to any supposed incapacity of the states. [news4teachers](https://www.news4teachers.de/?p=74825)[tagesspiegel](https://www.tagesspiegel.de/politik/machtkampf-von-bund-und-landern-um-das-grundgesetz-4016398.html)

#### Compare: the government shutdown

|  | Government shutdown | Stalled joint program |
| --- | --- | --- |
| Who can say no? | Players within one level | Governments at different levels |
| Default outcome | Funding lapses | Old arrangement usually continues |
| Pressure to settle | Often visible and quick | Often slower and quieter |
| Blame | Sides accuse each other | Levels accuse each other |

---

### Worked → Faded Practice + Misconception Repair

#### A four-step forecast

1. **Threshold:** how many votes are needed?
2. **Positions:** which states prefer the package to no deal?
3. **Stall point:** which *specific term* makes the others prefer no deal?
4. **Blame:** what will each level say the other did?

In the Bundesrat there are 69 votes, and each Land casts its votes as one block. An ordinary law that needs state consent requires 35 yes votes. A constitutional change requires 46. An abstention therefore works like a no. State coalition governments that disagree internally commonly abstain.

#### Worked example (invented program)

The national government proposes free school lunches. It will pay 60% and the states 40%. The law needs state consent.

| Group of states | Votes | Position |
| --- | --- | --- |
| Led by parties allied with the national government | 28 | Yes |
| Short of money | 25 | No |
| Divided coalitions | 16 | Abstain |

- **Step 1, threshold:** 35 votes. *Why first?* "Most states like the idea" means nothing until you know the bar.
- **Step 2, positions:** only 28 yes, so the law is 7 votes short. *Why?* Abstentions add nothing to the yes total.
- **Step 3, stall point:** the 40% state share. *Why?* The poorer states may like lunches but prefer no program to that bill. If the national government pays 90% and they switch, the total is 28 + 25 = **53**, which passes.
- **Step 4, blame:** the national level says "the states are keeping lunches from children." The states say "Berlin announced a benefit and sent us the bill." *Why?* Each names the part of the stall that the other controls.

#### Faded example (invented program)

> [!question] You finish steps 2 to 4  
> A national flood-warning program requires a constitutional change (**46** votes). The bill also lets national inspectors direct state disaster offices. Forty votes support it, 20 oppose it because of the inspectors, and 9 abstain.
>
> Does it pass? Which term is the stall point? What will each level say?

> [!check]- Answer & Why  
> **Step 2:** 40 is below 46, so it stalls, 6 votes short, even though a majority of all 69 votes support it. The higher threshold decides.
>
> **Step 3:** the inspector clause. Removing or narrowing it is the obvious repair. If the 20 opposing votes then switch, support reaches 60. More money alone may not help, because their objection is about control.
>
> **Step 4:** the national level is likely to say the states are blocking public safety. The states are likely to say the national government used flood warnings to take over their offices. The shared goal lets each side claim the other is obstructing it.

#### Misconception repair

**"A national government can always order lower levels to comply."**  
Not where those levels hold their own legal authority. In the 2018 Bundesrat debate, one speaker stressed that the Länder are not subordinate agencies of the federal government. A company head office can often instruct a branch and replace its manager. Berlin cannot dismiss a state premier, who answers to a state parliament elected by that state's voters. [bayern](https://www.bayern.de/wp-content//uploads/2018/12/181214_bundesrat_redemprsoeder.pdf)

Reading the constitution is also only the start. It tells you who holds which authority, but the outcome also depends on money, votes and bargaining. Here the national government used an offer of funds to seek a larger role in a state field, and the states used their votes to limit that role.

**"Sharing responsibility speeds up solutions."**  
Sharing can pool money and local knowledge, and a proposal that everyone prefers to no deal may pass quickly. But each required approval adds a place where the program can stop. Shared responsibility can also blur blame, which may weaken the pressure on any one government to give way.

#### A boundary: one state's no versus everyone's stall

In the United States, the 2010 health law sought to widen Medicaid, a health insurance program run by states with national funding. In 2012 the Supreme Court's ruling made that expansion effectively optional for states. KFF, a health policy research group, reports that 10 states have not adopted it. [Wikipedia](https://www.wikipedia.org/wiki/Medicaid_gap)[kff](https://www.kff.org/health-reform/slide/current-status-of-the-medicaid-expansion-decision/)

Here a state's refusal mainly stops the expansion **inside that state**, while others go ahead. That differs from a joint decision, where enough refusals stop it **for everyone**.

---

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> All 16 Länder wanted school technology funding. Why did that not produce a quick agreement? Use *status quo* and *intergovernmental veto*.

> [!check]- Answer & Why  
> The states judged the **whole package**, including the constitutional change and its terms for later programs, against the status quo. They preferred no deal to the first version. Because the change required their agreement in the Bundesrat, they held an **intergovernmental veto**. Agreement became possible when the terms moved far enough for them to prefer the deal.
>
> If your answer was "they disagreed about whether schools needed technology," you located the conflict in the goal. It lay mainly in money and control.

> [!question] 2. Apply it to a new case  
> A country has 9 provinces. A national rule raising teacher qualifications needs **6** provincial yes votes. The national government offers no money. Three provinces already meet the standard and support it. Five would face high costs and oppose it. One has a divided government and abstains.
>
> (a) Where does it stall? (b) Predict the blame on each side. (c) Propose one change that could pass it. (d) What would differ if each province could adopt the rule on its own?

> [!check]- Answer & Why  
> **(a)** It has 3 yes votes and needs 6. The stall point is the **unfunded cost** to five provinces.
>
> **(b)** The national government is likely to say the provinces are blocking better teaching. The provinces are likely to say it demands standards without paying for them.
>
> **(c)** National funding for the extra cost. If all five switch, there are 8 yes votes. Three switching would be enough to reach 6. A longer phase-in could also help if it lowers costs enough.
>
> **(d)** The three supporting provinces could adopt it, and the others could stay as they are. You would get uneven adoption instead of a nationwide stall.

---

### Retention Anchors

**Core ideas**

- **Intergovernmental veto:** another level's required agreement lets it stop a decision.
- **Joint-decision trap:** joint decision, high threshold and a surviving old arrangement keep a poor policy stuck.
- **Blame shifting:** shared responsibility lets each level point at the other.

**Causal chain**

Required joint agreement → a term leaves enough states preferring no deal → stall → each level blames the other → responsibility becomes harder to judge

**Boundary conditions**

- Joint decision does **not** guarantee deadlock. A package in the win set can pass.
- A single state's refusal is **not** a nationwide veto if others can proceed alone or the threshold is still met.
- Shared goals do **not** mean shared acceptance of the terms.
- A delay is **not** automatically a full trap. Look for a recurring blockage and a joint rule that is itself hard to change.

**One question to carry forward:** *Who must agree, and which term makes "no deal" look better to them?*
