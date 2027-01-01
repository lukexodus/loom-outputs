# Course Blueprint: Comparative Societies & Civilizational Analysis

- **Expertise Level:** `novice`
- **Learning Goal:** Given an unseen country's demographic profile, geography, and institutional history, diagnose its structural constraints, social-trust patterns, and state-society tensions cold without rote trivia.
- **Assumed Prerequisites:** reading everyday English, basic arithmetic, rearranging a single equation, everyday familiarity with family, school, work, money, and rules
- **Detected Pre-Training Gaps:** Telling apart state, government, nation, and society, Institutions as formal rules, informal norms, and their enforcement, Rates, GDP, and per-person figures, including what GDP per capita leaves out, Reading population pyramids, total fertility rate, and median age, Reading a physical map: relief, rivers, coasts, and climate zones, Reasoning from paired cases: mechanism, coincidence, and constraint versus destiny

## Learner Baseline

Target Expertise Level: novice
Do NOT Assume (teach from scratch if needed): Any domain's foundations or prerequisites — teach and reinforce fundamentals explicitly from first principles in every topic, Syntax-level code recall — require the learner to produce code in the course rather than supplying it for them, Manual derivation of formulas — derive every formula in-place instead of skipping to the result, Algebraic manipulation beyond rearranging a single equation, Calculus as an active tool (limits, derivatives, integrals), Probability and statistics formalism (distributions, estimators, hypothesis tests), Formal proof technique and abstraction hierarchies, Tutorial-style step-following that never requires unaided production

## Prerequisite Flow

```mermaid
flowchart TD
    ch00_it01["ch00.it01: Four Things People Call 'Egypt': State, Government, Nation, Society"]
    ch00_it02["ch00.it02: Rules on Paper and Rules People Live By"]
    ch00_it01 --> ch00_it02
    ch00_it03["ch00.it03: Fair Comparisons: Totals, Rates, and Per-Person Figures"]
    ch00_it04["ch00.it04: Reading an Age Pyramid"]
    ch00_it03 --> ch00_it04
    ch00_it05["ch00.it05: Reading the Ground: Relief, Rivers, Coasts, Climate"]
    ch00_it06["ch00.it06: Reasoning from Pairs: Cause, Coincidence, Constraint"]
    ch00_it01 --> ch00_it06
    ch00_it03 --> ch00_it06
    ch01_it01["ch01.it01: River Ribbon vs. Island Chain: Egypt and Indonesia"]
    ch00_it01 --> ch01_it01
    ch00_it05 --> ch01_it01
    ch00_it06 --> ch01_it01
    ch01_it02["ch01.it02: Open Plain vs. Mountain Ring: Russia and Iran"]
    ch01_it01 --> ch01_it02
    ch01_it03["ch01.it03: Sea Lanes vs. Land Frontiers: Srivijaya and the Russian Empire"]
    ch01_it01 --> ch01_it03
    ch01_it02 --> ch01_it03
    ch01_it04["ch01.it04: Same Constraint, Chosen Responses: Indonesia and Brazil"]
    ch00_it06 --> ch01_it04
    ch01_it01 --> ch01_it04
    ch01_it03 --> ch01_it04
    ch02_it01["ch02.it01: Wide Base vs. Narrow Base: Nigeria and Germany"]
    ch00_it04 --> ch02_it01
    ch02_it02["ch02.it02: Who Carries Whom: China and India"]
    ch00_it03 --> ch02_it02
    ch02_it01 --> ch02_it02
    ch02_it03["ch02.it03: Two Muslim-Majority Societies, Two Birth Paths: Iran and Egypt"]
    ch00_it04 --> ch02_it03
    ch00_it06 --> ch02_it03
    ch02_it01 --> ch02_it03
    ch02_it04["ch02.it04: Moving to the City: China and Brazil"]
    ch00_it02 --> ch02_it04
    ch02_it01 --> ch02_it04
    ch03_it01["ch03.it01: Counting, Collecting, Delivering: China and Nigeria"]
    ch00_it01 --> ch03_it01
    ch00_it02 --> ch03_it01
    ch01_it01 --> ch03_it01
    ch03_it02["ch03.it02: Harvesting Fields vs. Tapping a Well: Germany and Russia"]
    ch00_it03 --> ch03_it02
    ch03_it01 --> ch03_it02
    ch03_it03["ch03.it03: Same Oil, Different States: Norway and Nigeria"]
    ch00_it06 --> ch03_it03
    ch03_it02 --> ch03_it03
    ch03_it04["ch03.it04: Two Oil States That Grew Apart: Indonesia and Nigeria"]
    ch03_it03 --> ch03_it04
    ch04_it01["ch04.it01: Old Choices That Keep Steering: China and Germany"]
    ch00_it02 --> ch04_it01
    ch01_it03 --> ch04_it01
    ch04_it02["ch04.it02: One Past, Many Uses: China and Iran"]
    ch00_it06 --> ch04_it02
    ch01_it03 --> ch04_it02
    ch04_it01 --> ch04_it02
    ch04_it03["ch04.it03: The Rulebook vs. How Things Get Done: Brazil and Norway"]
    ch00_it02 --> ch04_it03
    ch03_it02 --> ch04_it03
    ch04_it04["ch04.it04: Colonial Inheritances: India and Nigeria"]
    ch01_it03 --> ch04_it04
    ch04_it01 --> ch04_it04
    ch04_it05["ch04.it05: One Blueprint, Different Buildings: the United States, Brazil, and Nigeria"]
    ch04_it01 --> ch04_it05
    ch04_it03 --> ch04_it05
    ch04_it04 --> ch04_it05
    ch04_it06["ch04.it06: When a Graft Takes: Postwar Germany vs. 1990s Russia"]
    ch03_it01 --> ch04_it06
    ch04_it05 --> ch04_it06
    ch05_it01["ch05.it01: Stranger or Cousin? Norway and Brazil"]
    ch00_it02 --> ch05_it01
    ch00_it06 --> ch05_it01
    ch05_it02["ch05.it02: Neighborhood Work Days vs. Hometown Unions: Indonesia and Nigeria"]
    ch05_it01 --> ch05_it02
    ch05_it03["ch05.it03: Fair Referees and Long Memories: East and West Germany"]
    ch00_it06 --> ch05_it03
    ch04_it01 --> ch05_it03
    ch05_it01 --> ch05_it03
    ch05_it04["ch05.it04: Richer Is Not Closer: the United States and Norway"]
    ch00_it03 --> ch05_it04
    ch05_it01 --> ch05_it04
    ch05_it03 --> ch05_it04
    ch05_it05["ch05.it05: What a Trust Survey Can and Cannot Say: China and the United States"]
    ch00_it03 --> ch05_it05
    ch05_it01 --> ch05_it05
    ch06_it01["ch06.it01: Divisions That Stack vs. Divisions That Cross: Nigeria and India"]
    ch00_it01 --> ch06_it01
    ch05_it02 --> ch06_it01
    ch06_it02["ch06.it02: Switched On: When Identity Becomes Politics in India and Brazil"]
    ch06_it01 --> ch06_it02
    ch06_it03["ch06.it03: Sharing the State: India's Language States and Nigeria's Federal Character"]
    ch04_it05 --> ch06_it03
    ch06_it01 --> ch06_it03
    ch06_it02 --> ch06_it03
    ch06_it04["ch06.it04: Building a Shared 'We': Indonesia and Iran"]
    ch01_it02 --> ch06_it04
    ch01_it04 --> ch06_it04
    ch06_it01 --> ch06_it04
    ch07_it01["ch07.it01: Why Obey? Norway, China, and Iran"]
    ch00_it01 --> ch07_it01
    ch03_it01 --> ch07_it01
    ch07_it02["ch07.it02: Bread Bargains and Oil Bargains: Egypt and Russia"]
    ch03_it02 --> ch07_it02
    ch07_it01 --> ch07_it02
    ch07_it03["ch07.it03: Leave, Speak, or Stay: Egypt and Brazil"]
    ch07_it02 --> ch07_it03
    ch07_it04["ch07.it04: The Middle Layer: Brazil, China, and Iran"]
    ch05_it02 --> ch07_it04
    ch07_it03 --> ch07_it04
    ch07_it05["ch07.it05: Finding the Fault Line: A Cold Tension Read"]
    ch02_it02 --> ch07_it05
    ch06_it02 --> ch07_it05
    ch07_it01 --> ch07_it05
    ch07_it02 --> ch07_it05
    ch07_it03 --> ch07_it05
    ch07_it04 --> ch07_it05
    ch08_it01["ch08.it01: Rebuild the Diagnostic Sequence from Memory"]
    ch01_it04 --> ch08_it01
    ch02_it04 --> ch08_it01
    ch03_it04 --> ch08_it01
    ch04_it06 --> ch08_it01
    ch05_it05 --> ch08_it01
    ch06_it03 --> ch08_it01
    ch06_it04 --> ch08_it01
    ch07_it05 --> ch08_it01
    ch08_it02["ch08.it02: Same Youth Bulge, Different Buffers"]
    ch08_it01 --> ch08_it02
    ch08_it03["ch08.it03: Rival Stories and What Would Change Your Mind"]
    ch05_it04 --> ch08_it03
    ch08_it02 --> ch08_it03
    ch08_it04["ch08.it04: Cold Case: Diagnose an Anonymized Country"]
    ch08_it01 --> ch08_it04
    ch08_it02 --> ch08_it04
    ch08_it03 --> ch08_it04
```

## Chapter 0: Toolkit: Words, Numbers, Maps, and Fair Comparison *(Pre-Training)*

Learn the few terms, measures, map features, and reasoning moves that every later diagnosis depends on.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch00.it01` | Four Things People Call 'Egypt': State, Government, Nation, Society | `conceptual` | State, Government, Nation, Society | everyday familiarity with family, school, work, money, and rules | The state and the government are the same thing; Every country is one nation with one culture | - |
| `ch00.it02` | Rules on Paper and Rules People Live By | `conceptual` | Institution, Formal rule, Informal norm, Enforcement | ch00.it01 | An institution is a building or an organization; Only written laws shape what people do | - |
| `ch00.it03` | Fair Comparisons: Totals, Rates, and Per-Person Figures | `procedural` | Rate per 100 or 1,000, GDP, Per-capita figure | basic arithmetic, rearranging a single equation | A bigger national total means people are individually richer; GDP per capita shows what a typical person earns and how well people get along | - |
| `ch00.it04` | Reading an Age Pyramid | `mixed` | Population pyramid, Total fertility rate, Median age | ch00.it03 | Total fertility rate and birth rate are the same measure; A wide base means a country is overcrowded | - |
| `ch00.it05` | Reading the Ground: Relief, Rivers, Coasts, Climate | `mixed` | Relief, Navigable river, Usable coastline, Climate zone | reading everyday English | Every river works as a highway; Any long coastline means easy trade | - |
| `ch00.it06` | Reasoning from Pairs: Cause, Coincidence, Constraint | `procedural` | Paired comparison, Causal mechanism, Constraint versus destiny | ch00.it01, ch00.it03 | Two things that show up together must be cause and effect; If a factor matters at all, it fixes the outcome | - |

## Chapter 1: The Price of Distance: Geography as Constraint

Terrain and water set how costly it is to reach, tax, and unite people, loading the dice without deciding the roll.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch01.it01` | River Ribbon vs. Island Chain: Egypt and Indonesia | `conceptual` | Population concentration, Cost of reach, Legibility | ch00.it01, ch00.it05, ch00.it06 | Land area alone decides how hard a country is to govern; Fertile river land guarantees a strong and cohesive state | `comparison`: Side by side: settlement squeezed into one green river ribbon through desert versus settlement scattered over many islands, with an official's travel routes traced through each |
| `ch01.it02` | Open Plain vs. Mountain Ring: Russia and Iran | `conceptual` | Exposure, Refuge terrain, Center–periphery gap | ch01.it01 | Mountains only protect and never complicate rule at home; Periphery just means far away rather than weakly connected | - |
| `ch01.it03` | Sea Lanes vs. Land Frontiers: Srivijaya and the Russian Empire | `conceptual` | Empire, Maritime empire, Continental empire | ch01.it01, ch01.it02 | An empire is just a very large country; Sea powers are naturally open and free while land powers are naturally despotic | `comparison`: A maritime empire as port beads strung along sea lanes beside a continental empire as one unbroken, spreading land mass that encloses different peoples |
| `ch01.it04` | Same Constraint, Chosen Responses: Indonesia and Brazil | `mixed` | Geographic determinism, Cost-lowering response | ch00.it06, ch01.it01, ch01.it03 | Geography decides a country's fate; Once roads and a common language exist, geography stops mattering | - |

## Chapter 2: Young, Old, and Moving: Demographic Pressure

Age structure and migration press on states on a fairly predictable schedule, while the norms behind births can shift within a generation.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch02.it01` | Wide Base vs. Narrow Base: Nigeria and Germany | `conceptual` | Cohort aging forward, Youth bulge, Population aging | ch00.it04 | A young population is automatically an asset, or automatically a source of unrest; A drop in births shrinks the workforce right away | - |
| `ch02.it02` | Who Carries Whom: China and India | `mixed` | Dependency ratio, Demographic dividend | ch00.it03, ch02.it01 | The dividend arrives automatically once fertility falls; Only the elderly count as dependents | `comparison`: Two family tables with the same two earners, one crowded with young children and the other with frail grandparents, showing the load on each earner before any ratio is written |
| `ch02.it03` | Two Muslim-Majority Societies, Two Birth Paths: Iran and Egypt | `conceptual` | Demographic transition, Replacement fertility, Norm change | ch00.it04, ch00.it06, ch02.it01 | Religion or culture fixes birth rates for good; Fertility falls smoothly and never stalls or rebounds | - |
| `ch02.it04` | Moving to the City: China and Brazil | `conceptual` | Urbanization, Internal migration, Access rule | ch00.it02, ch02.it01 | City life automatically turns newcomers into trusting citizens; Informal neighborhoods have no rules | - |

## Chapter 3: Reach and Revenue: What a State Can Do and Who Pays

A state's practical reach and its source of money shape whether rulers must bargain with society or can bypass it.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch03.it01` | Counting, Collecting, Delivering: China and Nigeria | `conceptual` | State capacity, Tax capacity, Delivery capacity, Coercive capacity | ch00.it01, ch00.it02, ch01.it01 | A harsh, heavily policed state is a high-capacity state; State capacity is the same thing as being democratic or authoritarian | - |
| `ch03.it02` | Harvesting Fields vs. Tapping a Well: Germany and Russia | `conceptual` | Tax bargain, Resource rent, Patronage | ch00.it03, ch03.it01 | Oil money automatically makes a state strong and its people content; Light taxation carries no political trade-off | `metaphor_illustration`: One ruler who eats only if many farmers hand over part of each harvest, and so must sit and talk with them, beside another who draws from a single guarded well and passes out buckets |
| `ch03.it03` | Same Oil, Different States: Norway and Nigeria | `conceptual` | Resource curse, Prior institutional strength, Sovereign wealth fund | ch00.it06, ch03.it02 | Resource-rich countries are doomed to corruption; Copying Norway's savings fund is enough to get Norway's results | - |
| `ch03.it04` | Two Oil States That Grew Apart: Indonesia and Nigeria | `conceptual` | Elite bargain, Reinvestment versus capture | ch03.it03 | Only Nordic-style democracies ever put resource money to productive use; A government is either wholly clean or wholly predatory | - |

## Chapter 4: Inherited Grooves: History, Civilization, and Borrowed Rules

Earlier choices leave habits, networks, and stories behind, so a borrowed rulebook behaves according to what it lands on.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch04.it01` | Old Choices That Keep Steering: China and Germany | `conceptual` | Path dependence, Critical juncture, Self-reinforcement | ch00.it02, ch01.it03 | History locks a country into one course forever; Today's institutions exist because they are the best available design | - |
| `ch04.it02` | One Past, Many Uses: China and Iran | `conceptual` | Civilizational repertoire, Selective revival | ch00.it06, ch01.it03, ch04.it01 | A civilization is one unified, unchanging mindset; A tradition's political effects can be read straight off its classic texts | - |
| `ch04.it03` | The Rulebook vs. How Things Get Done: Brazil and Norway | `conceptual` | Patron–client network, Informal substitution, Formal–informal fit | ch00.it02, ch03.it02 | Informal networks are pure corruption and serve no real need; Once a law passes, behavior follows | - |
| `ch04.it04` | Colonial Inheritances: India and Nigeria | `conceptual` | Colonial rule, Extractive versus inclusive institutions, Indirect rule | ch01.it03, ch04.it01 | Colonial rule left every colony the same institutions; Colonial history alone explains a country today | - |
| `ch04.it05` | One Blueprint, Different Buildings: the United States, Brazil, and Nigeria | `conceptual` | Presidentialism, Federalism, Institutional transplant | ch04.it01, ch04.it03, ch04.it04 | Copying a constitution copies how it behaves; Borrowed rules are foreign bodies that local culture always rejects | `metaphor_illustration`: The same fruit cutting on its home tree and grafted onto two different rootstocks, thriving on the first and growing crooked or needing binding on the others, with a gardener tending the joins |
| `ch04.it06` | When a Graft Takes: Postwar Germany vs. 1990s Russia | `conceptual` | Supporting conditions, Local adaptation | ch03.it01, ch04.it05 | Transplants fail mainly because a national culture is incompatible with them; A well-designed reform succeeds anywhere if leaders are committed | - |

## Chapter 5: The Radius of Trust

How far people trust strangers and institutions grows out of networks, fairness, and lived experience, not income alone.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch05.it01` | Stranger or Cousin? Norway and Brazil | `conceptual` | Particularized trust, Generalized trust, Radius of trust | ch00.it02, ch00.it06 | Low-trust societies are unfriendly places where nobody cooperates; Trust is a fixed national personality trait | `concept_diagram`: Two sets of rings running from family to strangers: in one, figures keep lending and helping out to the outer ring; in the other, help stops sharply near the center |
| `ch05.it02` | Neighborhood Work Days vs. Hometown Unions: Indonesia and Nigeria | `conceptual` | Bonding ties, Bridging ties, Collective action | ch05.it01 | Bonding ties are bad and bridging ties are good; More group membership always means a more united country | - |
| `ch05.it03` | Fair Referees and Long Memories: East and West Germany | `conceptual` | Institutional trust, Experienced fairness, Norm persistence | ch00.it06, ch04.it01, ch05.it01 | Today's East–West gaps show an ancient, unchanging cultural divide; Trust recovers as soon as institutions are reformed | - |
| `ch05.it04` | Richer Is Not Closer: the United States and Norway | `conceptual` | Social cohesion, Economic inequality, Hidden third factor | ch00.it03, ch05.it01, ch05.it03 | GDP per capita explains social cohesion; Raising incomes by itself repairs distrust | - |
| `ch05.it05` | What a Trust Survey Can and Cannot Say: China and the United States | `mixed` | Question framing, Who counts as 'most people', Self-censorship | ch00.it03, ch05.it01 | A higher score always means trust reaches further; A possibly biased number tells us nothing | - |

## Chapter 6: Stacked and Crossed: Identity and Belonging

Diversity turns into structural tension mainly when divisions pile onto one another, get politically activated, and meet institutions that handle them badly.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch06.it01` | Divisions That Stack vs. Divisions That Cross: Nigeria and India | `conceptual` | Social cleavage, Reinforcing cleavages, Cross-cutting cleavages | ch00.it01, ch05.it02 | More diversity must mean more conflict; Each group is a single bloc with one interest | `comparison`: The same crowd sorted twice: clothing color, badge, and neighborhood lining up into two camps, then crisscrossing so that people divided by one trait share another |
| `ch06.it02` | Switched On: When Identity Becomes Politics in India and Brazil | `conceptual` | Identity salience, Political mobilization, Identity entrepreneur | ch06.it01 | Ancient hatreds explain identity conflict; Identity categories and their political weight never change | - |
| `ch06.it03` | Sharing the State: India's Language States and Nigeria's Federal Character | `conceptual` | Internal boundary design, Power-sharing, Representation quota | ch04.it05, ch06.it01, ch06.it02 | Federalism always prevents conflict; Giving groups territory or quotas always splits a country | - |
| `ch06.it04` | Building a Shared 'We': Indonesia and Iran | `conceptual` | Nation-building, National identity anchor | ch01.it02, ch01.it04, ch06.it01 | A shared national identity requires erasing local ones; National identity is simply inherited, not built | - |

## Chapter 7: The Bargain: Legitimacy, Control, and Voice

Rule rests on a mix of accepted right, delivered benefits, and force, and strain appears where that mix no longer matches what society expects.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch07.it01` | Why Obey? Norway, China, and Iran | `conceptual` | Legitimacy, Procedural legitimacy, Performance legitimacy, Belief-based legitimacy | ch00.it01, ch03.it01 | Only elected governments can be legitimate in their citizens' eyes; A government that stays in power must be widely accepted | `metaphor_illustration`: Three stools each carrying a seated ruler and resting unequally on legs for fair procedure, delivered results, and shared belief, showing which stool tips when a given leg cracks |
| `ch07.it02` | Bread Bargains and Oil Bargains: Egypt and Russia | `conceptual` | Social bargain, Co-optation, Repression | ch03.it02, ch07.it01 | Quiet streets mean a society is content; Force alone explains why governments survive | - |
| `ch07.it03` | Leave, Speak, or Stay: Egypt and Brazil | `conceptual` | Exit, Voice, Loyalty | ch07.it02 | No protest means no grievance; A protest wave means the state is about to collapse | - |
| `ch07.it04` | The Middle Layer: Brazil, China, and Iran | `conceptual` | Civil society, Intermediary organization, Autonomy from the state | ch05.it02, ch07.it03 | Authoritarian states have no organized society; All civic groups push toward democracy and tolerance | - |
| `ch07.it05` | Finding the Fault Line: A Cold Tension Read | `procedural` | Grievance–channel mismatch, Early warning sign | ch02.it02, ch06.it02, ch07.it01, ch07.it02, ch07.it03, ch07.it04 | Tension always ends in revolution or collapse; One dramatic event explains a long-building strain | - |

## Chapter 8: Cold Diagnosis: Reading a Country You Never Studied

Combine every lens into a ranked, mechanism-based, testable diagnosis of an unfamiliar country, with honest uncertainty.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch08.it01` | Rebuild the Diagnostic Sequence from Memory | `procedural` | Setting–machinery–relationships sequence, Binding constraint | ch01.it04, ch02.it04, ch03.it04, ch04.it06, ch05.it05, ch06.it03, ch06.it04, ch07.it05 | A good diagnosis mentions every factor; The sequence is a checklist that produces the answer mechanically | - |
| `ch08.it02` | Same Youth Bulge, Different Buffers | `conceptual` | Compounding pressures, Buffer | ch08.it01 | Each factor adds its own separate dose of risk; The most visible pressure is the most important one | - |
| `ch08.it03` | Rival Stories and What Would Change Your Mind | `procedural` | Rival explanation, Disconfirming evidence, Confidence level | ch05.it04, ch08.it02 | Finding facts that fit a story proves it; Admitting uncertainty makes a diagnosis useless | - |
| `ch08.it04` | Cold Case: Diagnose an Anonymized Country | `procedural` | Decisive missing fact, Transplant stress test | ch08.it01, ch08.it02, ch08.it03 | A diagnosis requires knowing the country's name and trivia; A reform that worked elsewhere should work here | `annotated_object`: A fictional country's physical map with a crowded river valley, a highland borderland, offshore islands, a swelling port city, an inland oil field, and shaded language regions, used as the unlabeled case file |
