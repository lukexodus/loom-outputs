## Whom Must a Leader Keep?

### Advance Organizer

You already have two ways to question a stubborn policy. This unit adds a third, which asks about the leader's own job.

| Question about a bad policy | Tool |
| --- | --- |
| Did officials simply not know? | Information test |
| Whose agreement is needed to change it? | Veto players |
| Whose backing does the leader need to **stay in office**? | This unit |

- **Counting Who You Need:** you counted how much support it takes to reach a decision threshold.
- **The Crop Board:** you tested whether ignorance could explain a policy by asking what officials had been told.
- **Spotting the Veto Players:** a veto player is someone whose agreement is required to move away from the status quo.

> [!question] Entry Prediction  
> General Ibarra (a fictional ruler) heads a military government in a country of 10 million people. There are no elections. A council of 15 senior commanders installed him, and it can replace him whenever 8 members back another officer.
>
> What is the smallest number of people whose support he must keep: **none**, **8**, **about 5 million**, or **all 10 million**? Commit to an answer and one reason.

> [!check]- Answer & Why  
> **8.** If at least 8 of the 15 commanders back him, the other side cannot collect 8 votes. "None" fails because the council can end his rule. The millions are affected by what he does, but under these rules they have no say in who holds the job.
>
> This is a simplified case. A real ruler also depends on the people who carry out orders and handle money.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: a rule that is visibly failing

Ibarra's government makes every food truck stop at army checkpoints. Trucks wait two days, vegetables rot, and market prices rise by 30%. Drivers and vendors send petitions. Ibarra has read a report that says all of this.

Six months later, the checkpoints are still there.

The Crop Board test weakens the ignorance story, because he has been told. A useful next question is: **who is in a position to end his job, and who is not?**

#### Representational: three groups, one inside another

| Group | In this case | Size | Can they end his rule under these rules? |
| --- | --- | --- | --- |
| Affected by the government | Whole population | 10,000,000 | No |
| Have a say in choosing the leader | Council | 15 | Yes, by collecting 8 votes |
| Support he must keep | Any majority of the council | 8 | Losing it ends his rule |

<!-- tapestry-visual:start id=ch06.it01.v1 -->
![A chair rests on eight pillars. Seven officers stand nearby inside a ring and a large crowd stands outside it. An inset shows the chair tipping when only seven pillars remain.](Attachments/ch06_it01_v1.webp)
*Eight hold the chair up. Seven more could become pillars. The crowd carries none of the weight in choosing the leader.*
<!-- tapestry-visual:end id=ch06.it01.v1 -->

**How the picture maps:** each pillar is a supporter the leader cannot do without at the current number. The ring holds everyone with a say. The crowd may suffer from the chair's decisions without holding it up.

**Where it breaks:** real pillars cannot swap places, but supporters can. If one of the seven other commanders switches to Ibarra's side, he can replace a lost supporter. The crowd is also not powerless in every way. The picture shows only who has a say in keeping the leader.

#### Abstract: the rule

- The **selectorate** is the set of people who have a say in choosing the leader.
- The **winning coalition** is the part of the selectorate whose support the leader must have to take and keep office.
- **Regime survival** means the arrangement for choosing and keeping leaders stays in place, even if the person at the top changes.

$$
\text{winning coalition} \subseteq \text{selectorate} \subseteq \text{population}
$$

The symbol $\subseteq$ means "sits inside, or is the same as."

To map any leader:

1. Name the office.
2. Find who has a say **in practice**, which may differ from the formal rule on paper.
3. Count how much of that group the leader must have.
4. Stress-test it: remove a person or bloc (members who act together). Can the leader still reach the number?

These ideas come from selectorate theory, developed by Bruce Bueno de Mesquita, Alastair Smith, Randolph Siverson, and James Morrow. [Wikipedia](https://www.wikipedia.org/wiki/Selectorate)

### First-Principles Mechanism & Misconceptions

#### Why no leader can act alone

A leader cannot personally guard every building, collect every tax, or run every checkpoint. Leaders are principals who rely on long delegation chains of agents. A leader also holds the office only while enough of the right people accept that leader in it.

The way leaders are chosen determines **which** people those are. That is why you map the selection arrangement before judging the leader's strength.

#### Worked example: an elected prime minister

A fictional parliament has 101 lawmakers. The prime minister keeps her job while at least 51 back her. Her Party A has 47 seats, Party B has 8 and always votes together, and the opposition has 46.

```mermaid
flowchart TD
    V["Voters"] -->|elect| A["Party A: 47 seats"]
    V -->|elect| B["Party B: 8 seats"]
    V -->|elect| C["Opposition: 46 seats"]
    A -->|backs| PM["Prime minister needs 51"]
    B -->|backs| PM
    C -.->|does not back| PM
```

| Step | Result | Why this step matters |
| --- | --- | --- |
| 1. Office | Prime minister | Different offices have different choosers. |
| 2. Who has a say | 101 lawmakers, who were chosen by voters | Between elections, lawmakers decide whether she stays. |
| 3. Number needed | 51 | Her own 47 are not enough. |
| 4a. Remove Party B | $47 < 51$: she falls | B is essential while the opposition stays opposed. |
| 4b. Lose 3 from Party A | $44 + 8 = 52$: she stays | No single A lawmaker is essential here. |
| 4c. Lose 5 from Party A | $42 + 8 = 50$: she falls | The required number matters even when individuals are replaceable. |

Theory accounts often treat voters as the selectorate in elected systems. For diagnosis, state which stage you are mapping: voters at election time, or lawmakers between elections.

#### Faded example: your turn

> [!question] Finish steps 3 and 4  
> A fictional queen keeps her throne only while a majority of a 9-member council backs her. **Step 1:** the office is the throne. **Step 2:** the 9 members have the say.
>
> Her backers are 4 relatives and 3 governors who act together. The other 2 members oppose her.
>
> **Step 3:** How many backers does she need? **Step 4:** What happens if the governors leave? What if 2 relatives leave instead?

> [!check]- Answer & Why  
> **Step 3:** She needs 5 of 9.
>
> **Step 4:** Without the governors she has 4, so she falls unless she wins over one of the other 2. Without 2 relatives she has $2 + 3 = 5$, so she survives.
>
> The governors are essential **under the present alignment**. If an opponent became willing to support her, she would have a substitute. Being essential depends on who else could fill the gap.

#### Misconception 1: "Dictators rule alone"

> [!question] Predict  
> A leader faces no competitive national election and commands a vast security system. Can colleagues remove him?

> [!check]- Answer & Why  
> **Refute:** Yes, they can. In October 1964, Soviet leader Nikita Khrushchev was removed by his colleagues in the Communist Party's top bodies.
>
> **Repair:** No competitive election does not mean no one to keep. It means you must look elsewhere for the choosers, such as party officials, commanders, or a ruling family. The group may be small, but it is not empty.

#### Misconception 2: "In a democracy the winning coalition is every citizen"

> [!question] Predict  
> A country has 5 districts with 100 voters each. Each district elects one lawmaker from two candidates, and everyone votes. Lawmakers choose the prime minister by majority. What is the fewest votes that can put one side in charge?

> [!check]- Answer & Why  
> **Refute:** A side needs 3 of 5 districts, with 51 votes in each: $3 \times 51 = 153$ of 500, or 30.6%.
>
> **Repair:** Every citizen may be **governed**, many may have a **say**, and a smaller number can be **enough**. With many large, equal districts under these rules, the minimum approaches one quarter (half the voters in half the districts).

A real case points the same way. In the 1992 Philippine presidential election, Fidel Ramos won a seven-candidate race with 23.58% of the vote. Winning required finishing first, not winning over every citizen or even half of the voters. [globalsecurity](https://www.globalsecurity.org/military/world/philippines/ramos.htm)

The winning coalition is about **how much support is required**. It is not a fixed list of fans, and a leader may have more supporters than required.

#### Limits of the model

Selectorate theory is a simplification, and its evidence is debated. Political scientists Kevin Clarke and Randall Stone argued that the results do not support the model's expectations once a key measure is handled differently in the statistics. Use the two groups as a mapping tool. The map alone does not prove why a leader made a choice. [sas.rochester.edu](https://www.sas.rochester.edu/psc/stone/articles/LOPS3.pdf)

### Contrasting Cases

#### A leader falls, but the arrangement survives

In November 1990, British Prime Minister Margaret Thatcher faced a challenge decided by her own party's lawmakers. She led Michael Heseltine 204 to 152 but was four votes short of the margin needed to win outright. She was persuaded to withdraw from the second round and resigned. John Major then became party leader and prime minister. [On this day: The resignation of Margaret Thatcher +2](https://www.cityam.com/on-this-day-the-resignation-of-margaret-thatcher/)

The national voters did not remove her at that moment. The people who mattered were inside her party. The leader changed, while the party stayed in government and parliament continued as before.

#### Side by side

| Case | Who had or has a say at this stage | What was needed | What it shows |
| --- | --- | --- | --- |
| Ibarra (fictional) | 15 commanders | 8 backers | A small winning coalition is still a coalition. |
| Thatcher, 1990 | Conservative lawmakers | A majority plus a required margin | More than half can fall short when the threshold is higher. |
| Ramos, 1992 | Voters | More votes than any rival | The required group can be far below all citizens. |
| **Non-example:** a court that can block a law but has no say in who leads | Not a chooser in this respect | No backing needed to keep office | A veto player need not be in the winning coalition. |

The key contrast: **veto players** matter for changing a policy, while the **winning coalition** matters for keeping the leader. One actor can be both, so check each role separately.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain why a military ruler still needs other people. Define the selectorate and the winning coalition.

> [!check]- Answer & Why  
> The ruler depends on others to carry out orders and to accept and protect the ruler's hold on office. The selectorate has a say in choosing the leader. The winning coalition is the part whose support is required. Keeping the two separate matters because having a say does not make someone indispensable.

> [!question] 2. Discrimination  
> A cooperative's 11-member board chooses its chair, who needs 6 backers. All 600 farmer members must follow the chair's rules but have no say in practice, although the written bylaws say they elect the chair. A government inspector must approve any change to storage rules.
>
> Identify the selectorate, the winning coalition's size, and the role of the inspector. If the board replaces the chair and keeps the same way of choosing, what survived?

> [!check]- Answer & Why  
> The selectorate in practice is the 11 board members, and the winning coalition has 6. The bylaws state a formal rule that practice does not follow. The inspector is a veto player on storage rules but, on these facts, not part of the winning coalition. The **regime**, meaning the arrangement for choosing and keeping the chair, survived even though the chair did not.

> [!question] 3. Novel transfer: coalition breakdown  
> A prime minister needs 76 of 150 lawmakers. Her backing comes from Party A (60), Party B (20), and Party C (12). Each party votes together, and all others oppose her. Which single party's exit would end her majority? What would change if some opponents became willing to back her?

> [!check]- Answer & Why  
> Losing A leaves 32, and losing B leaves 72, so either exit ends her majority. Losing C leaves 80, so she survives. A and B are essential under the present alignment. C supports her but is not needed while A and B remain. New willing backers could replace a departing party, which is why you must check substitutes as well as current seats.

> [!question] 4. Spiral link  
> A governor is chosen and can be replaced by a 21-member assembly, with a simple majority needed to keep office. He keeps a failing program after receiving a clear study of its failure. What do the information test and the coalition map tell you? What can you not yet conclude?

> [!check]- Answer & Why  
> The study weakens a pure ignorance explanation, assuming he received and understood it. He needs 11 backers out of 21. You cannot yet conclude that he keeps the program to hold their support. You would need evidence about where those members stand and whether ending the program would change their backing. Rival explanations, such as a veto player or a delivery constraint, also need checking.

### Retention Anchors

**Primitives**

- **Selectorate:** who has a say in choosing the leader.
- **Winning coalition:** whose support, in what number, is required.
- **Regime survival:** the arrangement lasts, whether or not the leader does.

**Causal edges**

- Selection arrangement → who has a say → how much support is required.
- Required support lost, with no substitute → the leader's hold on office fails.
- Substitutes available → an individual supporter becomes less essential.

**Refuted misconceptions**

- "Dictators rule alone." They depend on other people, even when that group is small.
- "A democratic winning coalition is everyone." The governed, the choosers, and the required supporters are different groups.

**One question to carry forward:** *Who has a say, and whom can this leader not afford to lose?*
