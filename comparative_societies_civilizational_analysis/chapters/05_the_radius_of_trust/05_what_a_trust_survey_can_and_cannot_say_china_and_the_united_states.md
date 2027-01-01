## What a Trust Survey Can and Cannot Say: China and the United States

### Advance Organizer

**Where you are:** Chapter 5, The Radius of Trust. With Norway and Brazil you separated trust in familiar people from trust in strangers. Now you test whether a survey number can tell them apart.

**Two refreshers:**

- A **rate per 100** puts groups of different sizes on the same scale, so a percentage from China can sit beside one from the United States.
- The **radius of trust** is how far trust reaches outward, from family toward complete strangers.

**The problem this solves:** you meet an unfamiliar country and read "68% say people can be trusted." Before using that number, you need to know what it measured.

> [!question] Entry Prediction  
> In a mid-2000s survey, about 51 of every 100 respondents in China and 40 of every 100 in the United States said most people can be trusted. In which country did trust reach further toward strangers?  
> **A.** China **B.** The United States **C.** These two numbers cannot settle it  
> Commit to an answer and one reason.

> [!check]- Answer & Why  
> **C.** The numbers show how many people said yes. They do not show whom those people had in mind. Further evidence from the same study points to a wider radius in the United States, but you cannot get that from 51 and 40 alone.

### Concrete-to-Abstract Model

#### Concrete: one question, two crowds

The World Values Survey, a large international questionnaire, asks roughly this:

> Generally speaking, would you say that most people can be trusted, or that you need to be very careful in dealing with people?

Imagine two invented respondents. Mei pictures relatives, neighbours and coworkers, then answers "can be trusted." Dan pictures someone he has never met at a bus station, and gives the same answer. The survey records two identical ticks.

<!-- tapestry-visual:start id=ch05.it05.v1 -->
![Two respondents tick the same survey box; one imagines family and neighbours, the other imagines strangers.](Attachments/ch05_it05_v1.webp)
*The same tick can stand for a small circle or a wide one.*
<!-- tapestry-visual:end id=ch05.it05.v1 -->

This is **who counts as "most people"**: the crowd a respondent silently pictures when answering.

**Question framing** is the second issue: the wording, answer choices and setting of a question shape the answer. Here there are only two choices. A person who trusts fairly readily but also likes to be careful must pick one. Asking "Would you lend a stranger your phone?" could produce a very different percentage from the same people.

#### Representational: what happens between a belief and a number

**Self-censorship** means hiding or softening your real view because saying it feels risky.

#### Abstract: the invariant

> **A trust percentage is a count of answers to a particular question, given in a particular setting. It becomes evidence about society only after you check the crowd, the pressure and the behaviour.**

### Worked → Faded Practice + Misconception Repair

#### Worked example: China and the United States

How can researchers find the pictured crowd without reading minds? Delhey, Newton and Welzel also asked about specific groups: family, neighbors and people known personally, then people met for the first time and people of other religions and nationalities. [econstor](https://www.econstor.eu/bitstream/10419/343672/1/Full-text-article-Delhey-et-al-How-General-Is.pdf)

The logic: if a country's "yes, most people" answers move closely with trust in outsiders, then outsiders are probably part of the pictured crowd. They turned this into a radius score from 0 to 1, where higher means wider.

|  | China | United States |
| --- | --- | --- |
| Said "most people can be trusted" | 0.51 | 0.40 |
| Radius score | 0.364 | 0.682 |

These are the study's published values, as reproduced in a later comment on it. [monash](https://www.monash.edu/__data/assets/pdf_file/0006/925719/how_general_is_trust_in_most_people_-_comment.pdf)

**Step 1: Read the raw level.** China is 11 percentage points higher.  
*Why:* this is what was directly answered, so record it before adjusting anything.

**Step 2: Check the crowd.** The US radius score is much larger.  
*Why:* the two percentages are partly answers about different sets of people.

**Step 3: Combine level and radius**, as the authors did, by multiplying.

$$
\text{China: } 0.51 \times 0.364 \approx 0.19 \qquad \text{US: } 0.40 \times 0.682 \approx 0.27
$$

*Why:* a high level counts for less when it mostly concerns a narrow circle. The order of the two countries reverses. The results are index scores, so do **not** read 0.19 as "19% of Chinese people trust strangers."

**Step 4: Ask how shaky the adjustment is.**  
*Why:* the radius is itself an estimate. The authors warned that missing answers probably make the radius look too wide in places such as China. A different statistical method produced a noticeably different country ranking. [econstor](https://www.econstor.eu/bitstream/10419/343672/1/Full-text-article-Delhey-et-al-How-General-Is.pdf)[monash](https://www.monash.edu/__data/assets/pdf_file/0006/925719/how_general_is_trust_in_most_people_-_comment.pdf)

**Step 5: State a bounded conclusion.** "In the mid-2000s, China reported more trust in 'most people', but that phrase appears to have reached less far toward outsiders than in the United States."

#### Faded practice: Indonesia and West Germany

The same study gives these values (West Germany is listed separately from East Germany): [monash](https://www.monash.edu/__data/assets/pdf_file/0006/925719/how_general_is_trust_in_most_people_-_comment.pdf)

|  | Indonesia | West Germany |
| --- | --- | --- |
| Level | 0.42 | 0.42 |
| Radius score | 0.495 | 0.658 |

> [!question] Your turn  
> Step 1 is done for you: the raw levels are identical. Complete steps 2, 3 and 5. What can you now say that the raw percentages hid?

> [!check]- Answer & Why  
> **Step 2:** West Germany has the wider radius score.  
> **Step 3:** Indonesia is $0.42 \times 0.495 \approx 0.21$; West Germany is $0.42 \times 0.658 \approx 0.28$.  
> **Step 5:** Equal shares said yes, but the West German answers appear to have included outsiders more.  
> *Why:* the raw percentage measures how many agreed. The radius asks what they agreed about. This does not show that Indonesians are uncooperative: strong trust inside familiar networks can support a great deal of collective action.

#### Misconception 1: "A higher score always means trust reaches further"

You have already seen China's level exceed the US level with a narrower radius. Now bring back Brazil. Its level was 0.09 and its radius score 0.511, so its radius was estimated as wider than China's even though far fewer people said yes. **Level and reach are two separate measurements.** [monash](https://www.monash.edu/__data/assets/pdf_file/0006/925719/how_general_is_trust_in_most_people_-_comment.pdf)

#### Could respondents answer freely?

One tool for checking is a **list experiment**. Respondents are split randomly into two groups and report only *how many* statements they agree with, never which ones.

| Group | List shown | Average count (invented numbers) |
| --- | --- | --- |
| 1 | Three ordinary statements | 1.60 |
| 2 | The same three plus one sensitive statement | 2.25 |

The random split makes the groups comparable, so the gap comes from the added statement: $2.25 - 1.60 = 0.65$, or about 65% agreement. No individual has to reveal an answer.

In China, one study by Carter, Carter and Schick found support for Xi Jinping of about 95% when asked directly, but 65–70% with a list experiment. An earlier online study by Robinson and Tannenberg estimated overstatement of 24.5 to 26.5 points on four measures of support for the political system, using a sample that leaned young, affluent, educated and urban. Some other methods find no such gap, or a much smaller one. [What We Know About Public Opinion in China, and Why It Matters for Policymakers +2](https://www.prcleader.org/post/what-we-know-about-public-opinion-in-china-and-why-it-matters-for-policymakers)

These experiments concern **support for rulers**, not trust between ordinary people. You cannot subtract 25 points from China's 51% trust figure.

#### Misconception 2: "A possibly biased number tells us nothing"

Bias has a target, a likely direction and a size that can sometimes be tested.

- **Target:** a question about national leaders is riskier than one about "most people." **[Inference]** The trust question is probably less exposed, though that does not make it bias-free.
- **Direction:** if fear pushes only toward praise, a direct approval figure is better read as an upper estimate than as an exact value.
- **What survives:** level, pattern across groups and change over time can still be informative if you check whether the pressure stayed similar.

The United States is not exempt from shaded answers. **[Inference]** A respondent anywhere may answer in the way that sounds decent.

#### What would corroborate it?

Look for behaviour that fits the claimed radius: lending to non-relatives, hiring outside one's personal network, or paying a stranger before receiving goods. Laws and courts can also make strangers safe to deal with, so such behaviour does not prove trust by itself.

The behaviour you count matters too. In "lost wallet" studies, researchers hand in a wallet with the owner's contact details and watch what happens. A replication in China found that only 27.4% of recipients emailed the owner, while 77.8% of wallets were successfully recovered. Emailing and safekeeping give different pictures. Both concern honesty toward a stranger, which is related to trust but is not the same thing. [researchgate](https://www.researchgate.net/publication/372248660_Unraveling_controversies_over_civic_honesty_measurement_An_extended_field_replication_in_China)

#### Three shortcuts to reject

| Shortcut | Why it fails |
| --- | --- |
| "Richer per person means more trusting." | Brazil had a higher income per person than China in the mid-2000s, yet a far lower reported level. |
| "Culture fixes trust forever." | Research on China reports that the radius has widened over time. |
| "A question or institution means the same wherever you put it." | The same trust question can call up different crowds. Courts or rules copied from elsewhere likewise depend on supporting conditions and local adaptation. [tandfonline](https://www.tandfonline.com/doi/full/10.1080/21620555.2024.2430265?scroll=top&needAccess=true) |

### Closing Check (Production & Transfer)

> [!question] Explain the cause  
> Why can Country X report more trust than Country Y and still have a narrower radius? Explain the chain from question to percentage.

> [!check]- Answer & Why  
> The question says "most people" without saying who. Respondents fill in the crowd themselves. If many in X picture familiar people, X can record many yes answers while offering little trust to outsiders. Y may record fewer yes answers that apply to a wider crowd. The percentage counts answers and leaves reach unmeasured.

> [!question] Diagnose an unseen country  
> **Country Q** (invented) has a median age of 19, valleys separated by mountains, and a past of colonial indirect rule through local chiefs. In a government survey, taken at home with a local official present, 72% say most people can be trusted. Its radius score is 0.35. Traders ask buyers from other valleys for full cash in advance, and most loans are between relatives.  
> Give your diagnosis: what the 72% may mean, what it cannot show, and what you would check next.

> [!check]- Answer & Why  
> **Crowd:** the low radius score suggests "most people" is mostly a familiar circle. The product, $0.72 \times 0.35 \approx 0.25$, is a rough index, not a share of people.  
> **Pressure:** an official in the room could encourage agreeable answers. The size and even the direction of this effect need testing, for example with private interviews given to a randomly chosen group.  
> **Behaviour:** cash in advance and kin lending fit a narrow radius. They could also reflect weak contract enforcement or poor access to banks.  
> **Context:** mountains raise the cost of reaching other valleys, and indirect rule may have strengthened local ties. These are causal possibilities to investigate, not destiny. A young median age alone tells you little about trust.  
> **Check next:** separate trust items for neighbours and strangers, results over several years, and whether trade across valleys changes when roads or enforcement improve.  
> **Bounded conclusion:** Q may have substantial local trust. The evidence does not show that 72% would trust a stranger.

### Retention Anchors

**Core primitives**

- **Question framing:** wording, choices and setting shape answers.
- **Who counts as "most people":** the silently pictured crowd.
- **Self-censorship:** a safer answer replaces the honest one.

**Causal edges**

- Narrow pictured crowd → a high percentage can overstate reach toward strangers.
- Perceived risk → direct answers move toward what feels safe.
- Random split in a list experiment → the gap between averages estimates agreement with the sensitive item.

**Boundary conditions**

- Radius scores are estimates that depend on method and missing answers.
- Evidence of self-censorship on political support does not measure the bias in trust between people.
- These figures describe the mid-2000s. A later survey wave still put China's raw level at 64%, but that number alone says nothing new about radius. [kcl](https://www.kcl.ac.uk/news/uk-public-among-most-trusting-in-world-study-finds)
- Behaviour can reflect enforcement or access as well as trust.

**Four questions to carry into any new country:** What was asked? Who was pictured? Could people answer freely? What do they do?
