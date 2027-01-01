## Leave, Speak, or Stay: Egypt and Brazil

### Advance Organizer

This chapter has asked why people accept being ruled (**legitimacy**) and what rulers and ruled expect from each other (the **social bargain**). In the last unit, Egypt and Russia showed governments supplying cheap bread or energy-funded benefits and expecting political quiet in return.

**The problem now:** when people think their side of a bargain has been broken, what do they actually do? This unit gives you a way to predict it.

Four terms you will need:

- A **grievance** is a complaint about something people feel is unfair or harmful.
- A **channel** is a path for getting that complaint to someone who can act on it.
- A **budget assembly** is a public meeting where residents help decide how part of a city's money is spent.
- **Remittances** are money that people working abroad send home.

> [!question] Entry Prediction  
> Two governments let an everyday price rise.
>
> - **Brazil, June 2013:** the São Paulo bus and metro fare goes from 3.00 to 3.20 reais.
> - **Egypt, June 2024:** a loaf of government-subsidized bread (the government pays most of its cost) goes from 5 to 20 piasters. There are 100 piasters in an Egyptian pound.
>
> Work out each percentage increase. Then predict which rise was followed by huge street protests, and write down why.

> [!check]- Answer & Why  
> Brazil: $0.20 / 3.00 \approx 6.7\%$. Egypt: $(20-5)/5 = 300\%$.
>
> **Brazil** had the huge protests. They became the biggest in the country in more than two decades. In Egypt, a report later that month found no protests or demonstrations.  
> [mg](https://mg.co.za/?p=96958)[middleeastmonitor](https://www.middleeastmonitor.com/?p=737992)  
> If you predicted "the bigger price shock brings the bigger protest," you used a natural rule that fails here. The size of a crowd does not measure the size of a grievance. The two cases also differ in many ways, so they are not a controlled experiment. They tell us what still needs explaining.

---

### Intuition to Formalism

#### Concrete: a school goes downhill

Your child's school has become noticeably worse. Families tend to respond in one of these ways:

1. Move the child to another school.
2. Stay, and complain to the principal, sign a petition (a written request with many signatures), or vote for new board members.
3. Stay because they are attached to the school and expect it to recover.

The economist Albert Hirschman gave these ideas names in 1970, and applied them to businesses, organizations, and states.

| Concept | Plain meaning | At the school | In a country |
| --- | --- | --- | --- |
| **Exit** | Leave the thing that disappoints you | Switch schools | Emigrate, move cities, stop using a public service |
| **Voice** | Try to change it by speaking up | Petition, parents' meeting | Petition, ballot, budget assembly, strike, protest |
| **Loyalty** | Attachment that makes leaving feel costly | "This is *our* school" | Ties to family, land, faith, nation |

**Loyalty is not the same as silence.** A loyal parent may be the loudest complainer. A silent parent may not be loyal at all, only afraid, or sure that nothing will change. "Keeping quiet" is something you observe. Loyalty is one possible reason for it.

#### Representational: compare three options

```mermaid
flowchart TD
    G["Group has a grievance"] --> V["Voice: chance of success × gain − cost"]
    G --> E["Exit: gain elsewhere − cost of leaving − loyalty"]
    G --> Q["Keep quiet: baseline of 0"]
    C["Channels and repression"] --> V
    O["Outside options and distance"] --> E
    L["Attachment"] --> E
    V --> D{"Which is largest?"}
    E --> D
    Q --> D
    E -. "able complainers leave" .-> V
```

We can write this as a small **teaching model**. It is a simplification for this course, not Hirschman's own equation. Real people do not score their lives this neatly, but the model forces you to say *what changed*.

$$
\text{Voice} = p \times B - C_v \qquad \text{Exit} = G - C_e - L \qquad \text{Quiet} = 0
$$

| Symbol | Meaning |
| --- | --- |
| $p$ | Chance that speaking up works (from 0 to 1) |
| $B$ | How much the group gains if the problem is fixed |
| $C_v$ | Cost of speaking: time, money, risk of losing a job or being arrested |
| $G$ | How much better life would be elsewhere |
| $C_e$ | Cost of leaving: fare, visa, new language, lost home |
| $L$ | Loyalty: the extra pain of leaving something you are attached to |

"Quiet = 0" means that nothing changes and nothing extra is paid. It does **not** mean the person is satisfied.

#### Worked example: a neighborhood with failing water supply

All numbers are invented points, used only to compare options.

**Step 1. Start.** Fixing the water is worth $B=100$. A petition has $p=0.4$ and $C_v=10$. Moving away gives $G=60$, costs $C_e=50$, and $L=20$.

- Voice: $0.4 \times 100 - 10 = 30$
- Exit: $60 - 50 - 20 = -10$
- **Result: voice.** The channel is cheap and fairly likely to work, while leaving costs more than it returns.

**Step 2. Change one thing: complainers start getting arrested.** Now $C_v=60$.

- Voice: $40 - 60 = -20$
- Exit: still $-10$
- **Result: quiet.** The water is just as bad and $B$ is still 100. Only the price of speaking changed.

**Step 3. Change one more thing: a nearby country offers work visas.** Now $G=90$ and $C_e=30$.

- Voice: $-20$
- Exit: $90 - 30 - 20 = 40$
- **Result: exit.** An outside option opened, even though nothing at home got worse.

**A useful shortcut.** Voice beats quiet when $pB - C_v > 0$. Rearranged:

$$
p > \frac{C_v}{B}
$$

With $C_v=10$, a petition needs better than a 10% chance to be worth it. With $C_v=60$, it needs better than 60%.

> [!question] Your turn (partly worked)  
> Keep the work visas ($G=90$, $C_e=30$, $L=20$). The city now opens a budget assembly, so speaking is safe and cheap: $p=0.5$, $B=100$, $C_v=5$.
>
> 1. Exit is already known: $40$. Calculate voice and choose.
> 2. Later, the city stops carrying out what the assembly decides, and $p$ falls to $0.1$. Choose again.
> 3. How large must $p$ be for voice to beat exit here?

> [!check]- Answer & Why
>
> 1. Voice $= 0.5 \times 100 - 5 = 45$, which beats 40: **voice**. A working channel keeps people who would otherwise have left.
> 2. Voice $= 0.1 \times 100 - 5 = 5$, so **exit** wins. The meetings still exist, but attending them now changes little. A channel is more than the existence of a room to talk in.
> 3. $100p - 5 > 40$, so $p > 0.45$. When a good exit exists, voice must beat *that option*, not merely beat zero.

#### Abstract: the rule to carry

> **A discontented group tends to take the option with the best expected result after costs. The grievance sets what is at stake. Costs, channels, outside options, and attachment shape which response appears.**

To use this on an unfamiliar country, turn its profile into changes in the terms:

| What you find | What it likely moves |
| --- | --- |
| Many young adults with few dependents | $C_e$ down for that group |
| Richer neighbor, shared language, open border | $G$ up, $C_e$ down |
| Large country with several job centers | Moving *within* the country becomes a real exit |
| People concentrated in big cities | Gathering gets easier, so $C_v$ can fall and $p$ can rise |
| History of arresting protesters | $C_v$ up |
| Elections or courts that have changed decisions before | $p$ up |
| Family land, strong local ties | $L$ and $C_e$ up |

These are tendencies to check, not laws. A youth bulge, for example, does not by itself produce migration or protest.

---

### First-Principles Mechanism & Misconceptions

#### Why crowds can appear suddenly

Voice often has a **collective action** problem. Each protester pays a personal cost, while everyone shares the gain, including those who stayed home.

Numbers change the calculation. One person in a square is easy to arrest. A hundred thousand are much harder to arrest, and harder to ignore. So $C_v$ and $p$ depend partly on **how many others show up**.

If people hide their anger (**self-censorship**), nobody knows how many would join. A group can stay quiet for years, then move quickly once people see that others share the complaint.

#### How exit and voice affect each other

- **Exit can weaken voice.** If families with time, money, and connections move to private schools, fewer strong complainers remain in the public ones.
- **Exit and loyalty can coexist.** Members of Nigerian hometown unions have left home but remain attached, and can send money and press for local improvements from a distance.
- **Rules can raise the price of exit.** In China, household registration ties access to many services to your registered place. Moving for work is possible, but settling fully costs more.
- **Exit needs resources.** The poorest may have the strongest complaint and the least ability to leave.

**Where the model stops.** Anger, duty, or identity can move people to act against poor odds. You can count these inside $B$ or $C_v$, but do not invent values after the fact to force the model to fit. Also split "the people" into groups, because a student and a landowner face different costs.

#### Misconception 1: "No protest means no grievance"

> [!question] Predict  
> A commentator says: "Bread quadrupled and Egyptians stayed home, so they cannot mind very much." What is wrong with this reasoning?

> [!check]- Answer & Why  
> **Refute:** Quiet tells you that speaking or leaving did not look worthwhile enough, or was not possible. It does not tell you why.
>
> In Egypt, $C_v$ is high. A 2013 protest law gives security forces wide power to ban protests and use force. After protests in September 2019, nearly 2,000 people were arrested within about a week. The same report that found no bread demonstrations in 2024 also described pent-up anger expressed in private.  
> [Egypt: Statements on COP27 Imply Restricting Activism +2](https://www.hrw.org/news/2022/07/13/egypt-statements-cop27-imply-restricting-activism)  
> **Repair:** Treat quiet as ambiguous. It can mean acceptance, loyal patience, fear, or a sense that nothing will work. Look for evidence that separates these: private complaints, migration, work outside official rules, and what happens to people who speak. Quiet does not prove hidden anger either.
>
> [Inference] Repression is a strong part of the explanation here, but not provably the only one. Bread also remained heavily subsidized after the rise.

#### Misconception 2: "A protest wave means the state is about to collapse"

> [!question] Predict  
> Hundreds of thousands of Brazilians march in June 2013. Do you expect the state to fall? What would you need to know?

> [!check]- Answer & Why  
> **Refute:** It did not fall. São Paulo, Rio, and other cities cancelled the fare increases on 19 June. The protests had already widened to other complaints, but the constitutional system held, and President Dilma Rousseff won re-election in 2014.  
> [domains.swarthmore.edu](https://nvdatabase.domains.swarthmore.edu/node/4759)  
> Some writers connect 2013 to the later turmoil that ended in her impeachment in 2016 (removal by the legislature through a legal process). How strong that link is remains debatable. Even so, a president was removed while the state continued.  
> [americasquarterly](https://americasquarterly.org/webexclusive/revisiting-brazils-2013-protests-what-did-they-really-mean/)  
> **Repair:** Protest is voice, a message with pressure behind it. What happens next depends on further facts. Can the government give way? Do the police and army still obey? Do powerful groups stay together? Keep **government** (who is in charge now) separate from **state** (the lasting machinery of rule). In Egypt in 2011, President Mubarak fell after the army stopped backing him, but the state carried on.

#### Three related traps

| Trap | Why it fails |
| --- | --- |
| "Copy a good institution and voice will follow." | A channel needs support. Porto Alegre's budget assemblies inspired versions in more than 2,700 governments, yet the city itself suspended the process in 2017. Even a homegrown channel can weaken, and a transplanted one has its own supporting conditions to meet. |
| "Egyptians are just quiet people." | In 1977, bread subsidy cuts set off protests that forced the government to reverse them. Same country, same food, different response. Culture is not a fixed script. |
| "Income per person tells you whether society will stay calm." | An average income does not tell you how costly speech is, who can leave, or how people are tied to one another. [Porto Alegre: Participatory Budgeting and the Challenge of Sustaining Transformative Change +2](https://www.wri.org/node/63551) |

---

### Contrasting Cases

#### Brazil and Egypt side by side

|  | Brazil | Egypt |
| --- | --- | --- |
| **Everyday voice channels** | Competitive elections, compulsory voting for most adults, protest, some local assemblies | Elections with very limited competition, complaint systems for individual service problems, tightly restricted protest |
| **Cost of street voice** | Real (police have used force), but mass protest is possible | High, with serious risk of arrest |
| **Exit inside the country** | Large country with many cities; private schools and health plans for those who can pay | Moving to Cairo or other cities; private services for those who can pay |
| **Exit abroad** | Significant | A very established route, especially to the Gulf |

On exit abroad, Brazil's foreign ministry figures put almost 5.3 million Brazilians outside the country in 2025. Egypt has no official count of its workers abroad; estimates exceed 10 million, mostly in Gulf countries. Very roughly, that is 2 or 3 per 100 Brazilians and around 8 per 100 Egyptians. The counts are built differently, so do not read the gap precisely. [italianismo](https://italianismo.com.br/en/brasileiros-no-exterior-batem-recorde-veja-os-10-paises-onde-mais-vivem/)[thestar](https://www.thestar.com.my/news/world/2026/08/21/egyptian-expat-remittances-hit-record-473-bln-usd-in-fy-2025-2026)

Egyptians abroad sent home a record $47.3 billion in the year to June 2026. Do **not** read the recent jump as a matching jump in people leaving. It followed a 2024 currency change that ended the unofficial market for foreign money, so more transfers now pass through official banks, where they are counted. [thestar](https://www.thestar.com.my/news/world/2026/08/21/egyptian-expat-remittances-hit-record-473-bln-usd-in-fy-2025-2026)

[Inference] Migration and remittances may ease pressure for voice at home, because some discontented workers leave and their families gain extra income. This is a plausible mechanism, not a measured fact about any one price rise.

#### Same outward behavior, different category

> [!question] Example or non-example?
>
> 1. A contented engineer moves to another city for a promotion. Is this **exit** in our sense?
> 2. A shopkeeper says nothing about a new fee because the last complainer was jailed. Is this **loyalty**?
> 3. A nurse turns down a better job abroad and joins a campaign to fix her hospital. Which concepts appear?

> [!check]- Answer & Why
>
> 1. **Not an exit response.** She moved, but not to escape something that disappointed her. Migration figures mix many motives.
> 2. **No.** This is quiet produced by a high $C_v$. Loyalty would be attachment that makes him *want* to stay with the thing.
> 3. **Loyalty and voice.** Attachment lowers the appeal of exit and, with a usable channel, she speaks up.

---

### Exit Check

Answer from memory before opening each explanation.

> [!question] 1. Explain the mechanism  
> How can a group have a very serious grievance and still take no visible action?

> [!check]- Answer & Why  
> Voice can cost more than its expected gain ($p \times B < C_v$), and exit can be unattractive or impossible. A large $B$ is not enough if $p$ is tiny or $C_v$ is very high. Action depends on the available options, not on anger alone.

> [!question] 2. Discriminate  
> Label each response: (a) residents sign a petition; (b) a family leaves a public clinic for a private one because of poor care; (c) a farmer stays through bad years because his parents are buried on the land, and says he expects things to improve; (d) workers privately curse a policy but do nothing in public.

> [!check]- Answer & Why  
> (a) **Voice:** an attempt to change the thing. (b) **Exit:** leaving a service counts, even without leaving the country. (c) **Loyalty:** attachment and hope keep him there. (d) **Quiet**, with an unhappy group. It is not enough to call it loyalty; find out whether fear, futility, or attachment is at work.

> [!question] 3. Transfer to an unseen country  
> "Tarsia" (invented) has a median age of 21. Much of its population lives around the capital. A richer neighbor shares its language and has an open border. The ruling party always wins elections, and protesters have been arrested. Older farmers inland own family land. The government announces a fuel price rise.
>
> Predict the likely first response of (a) young urban graduates and (b) older farmers. What could change your prediction? Would a large protest mean collapse?

> [!check]- Answer & Why  
> (a) **Exit is likely for many graduates.** Youth, shared language, and an open border lower $C_e$ and raise $G$. Arrests raise $C_v$, and predictable elections give a low $p$.
>
> (b) **Quiet is likely for many farmers.** Land and local ties raise $L$ and $C_e$, while speaking remains risky. Quiet would not show that fuel costs are unimportant to them.
>
> **What could change it:** a closed border would remove the main exit. A very large crowd in the capital could lower each person's risk and raise $p$. A fuel rise that threatens farmers' livelihoods would raise $B$.
>
> **Collapse:** protest size alone cannot tell you. Check whether the government concedes, whether security forces obey, and whether powerful groups remain united.

> [!question] 4. Spiral link  
> A man moves from a Nigerian town to Lagos for work. He keeps paying his hometown union and, through it, asks officials back home to repair a road. In Indonesia, a resident attends a neighborhood work day and raises a drainage complaint there. What is each doing?

> [!check]- Answer & Why  
> The Nigerian man combines **partial exit** (he left the town to earn elsewhere, though not necessarily out of discontent), **loyalty** (continuing attachment), and **voice** (the road request). If he moved only for opportunity, the move is not an exit response in the strict sense.
>
> The Indonesian resident is using **voice** in a familiar, low-cost setting, and attendance may also express local loyalty. Both show that organizing ties can lower the cost of speaking. Neither guarantees that officials will act.

---

### Retention Anchors

**Primitives**

- **Exit:** leave what disappoints you.
- **Voice:** speak up to change it.
- **Loyalty:** attachment that makes leaving costly. It is not a synonym for silence.

**Causal edges**

- Higher cost of speaking → voice less likely.
- Greater chance of success → voice more likely.
- Better, cheaper outside options → exit more likely.
- Stronger attachment → exit less likely; a usable channel can then turn this into voice.
- Able complainers leave → voice left behind may weaken.
- Others visibly join → individual protest may become safer and more effective.

**Refuted shortcuts**

- No protest ≠ no grievance.
- Big protest ≠ collapsing state.
- A copied institution ≠ a working channel.
- Today's behavior ≠ permanent culture.

**Field question:** *For this group, what would it cost to speak, what are the chances it works, and where else could they go?*
