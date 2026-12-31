# Course Blueprint: Gov 02 - Philippine Statecraft & Political Economy

- **Expertise Level:** `novice`
- **Learning Goal:** Given an unseen Philippine policy bill, local-national fiscal dispute, regional development claim, or foreign-service dilemma, diagnose the constitutional, dynastic, regional, and economic constraints unaided.
- **Assumed Prerequisites:** Reading short English news items and plain-language legal excerpts, Basic arithmetic with whole numbers and decimals, Rearranging a single equation with one unknown
- **Detected Pre-Training Gaps:** Island groups and tiers of Philippine government, State, government, nation, and sovereignty, Ranking of legal rules and judicial review, Branches of government and which offices do what, Public money: taxes, borrowing, appropriations, transfers, and local revenue, Shares, percentages, ratios, and per-person measures, Output, economic sectors, national income, and remittances

## Learner Baseline

Target Expertise Level: novice
Do NOT Assume (teach from scratch if needed): Any domain's foundations or prerequisites — teach and reinforce fundamentals explicitly from first principles in every topic, Syntax-level code recall — require the learner to produce code in the course rather than supplying it for them, Manual derivation of formulas — derive every formula in-place instead of skipping to the result, Algebraic manipulation beyond rearranging a single equation, Calculus as an active tool (limits, derivatives, integrals), Probability and statistics formalism (distributions, estimators, hypothesis tests), Formal proof technique and abstraction hierarchies, Tutorial-style step-following that never requires unaided production
Domain [Political Science | novice]: known=none specified (Teach from first principles; assume no prior exposure in this domain.)

## Prerequisite Flow

```mermaid
flowchart TD
    ch00_it01["ch00.it01: Islands and Tiers: Where Government Happens"]
    ch00_it02["ch00.it02: State, Nation, and Sovereignty"]
    ch00_it01 --> ch00_it02
    ch00_it03["ch00.it03: Rules With Ranks"]
    ch00_it02 --> ch00_it03
    ch00_it04["ch00.it04: Offices: Who Does What"]
    ch00_it01 --> ch00_it04
    ch00_it03 --> ch00_it04
    ch00_it05["ch00.it05: Following Public Money"]
    ch00_it04 --> ch00_it05
    ch00_it06["ch00.it06: Shares, Ratios, and Per-Person Figures"]
    ch00_it07["ch00.it07: Output, Sectors, and Income"]
    ch00_it06 --> ch00_it07
    ch01_it01["ch01.it01: The Flooded Barangay: Why 'Corrupt Officials' Is Only a Start"]
    ch00_it04 --> ch01_it01
    ch00_it05 --> ch01_it01
    ch01_it02["ch01.it02: Who Decides, Who Pays, Who Can Check"]
    ch01_it01 --> ch01_it02
    ch01_it03["ch01.it03: Four Lenses: Constitutional, Dynastic, Regional, Economic"]
    ch01_it02 --> ch01_it03
    ch00_it07 --> ch01_it03
    ch01_it04["ch01.it04: First Unaided Diagnosis: A Fix That Only Swaps People"]
    ch01_it03 --> ch01_it04
    ch02_it01["ch02.it01: A Budget Case: The Power of the Purse Has Edges"]
    ch01_it02 --> ch02_it01
    ch00_it03 --> ch02_it01
    ch00_it05 --> ch02_it01
    ch02_it02["ch02.it02: Checks Between Branches"]
    ch02_it01 --> ch02_it02
    ch02_it03["ch02.it03: Mandates That Wait for a Law"]
    ch02_it02 --> ch02_it03
    ch02_it04["ch02.it04: Local Autonomy Is Not Sovereignty"]
    ch02_it02 --> ch02_it04
    ch00_it01 --> ch02_it04
    ch02_it05["ch02.it05: Constitutional Gates for Capital and Alliances"]
    ch02_it03 --> ch02_it05
    ch03_it01["ch03.it01: One Surname, Many Offices"]
    ch01_it02 --> ch03_it01
    ch00_it04 --> ch03_it01
    ch03_it02["ch03.it02: Term Limits and the Family Relay"]
    ch03_it01 --> ch03_it02
    ch03_it03["ch03.it03: Parties Without Glue"]
    ch03_it02 --> ch03_it03
    ch02_it02 --> ch03_it03
    ch03_it04["ch03.it04: Patronage and the Discretionary Peso"]
    ch03_it03 --> ch03_it04
    ch02_it01 --> ch03_it04
    ch03_it05["ch03.it05: Stress-Test an Anti-Dynasty Bill"]
    ch03_it04 --> ch03_it05
    ch02_it03 --> ch03_it05
    ch04_it01["ch04.it01: A Closed Rural Health Unit: What 1991 Moved Down"]
    ch02_it04 --> ch04_it01
    ch00_it05 --> ch04_it01
    ch04_it02["ch04.it02: From IRA to NTA: The Mandanas Shift"]
    ch04_it01 --> ch04_it02
    ch02_it02 --> ch04_it02
    ch00_it06 --> ch04_it02
    ch04_it03["ch04.it03: Slicing the Pool: Who Gets What"]
    ch04_it02 --> ch04_it03
    ch00_it06 --> ch04_it03
    ch04_it04["ch04.it04: Own-Source Revenue and Dependency"]
    ch04_it03 --> ch04_it04
    ch04_it05["ch04.it05: Why More Money Is Not Automatically Better Service"]
    ch04_it04 --> ch04_it05
    ch03_it04 --> ch04_it05
    ch04_it06["ch04.it06: Diagnose a National-Local Fiscal Dispute"]
    ch04_it05 --> ch04_it06
    ch02_it04 --> ch04_it06
    ch05_it01["ch05.it01: Manila Is Not the Country"]
    ch00_it07 --> ch05_it01
    ch01_it03 --> ch05_it01
    ch05_it02["ch05.it02: Language Maps and Government Maps"]
    ch05_it01 --> ch05_it02
    ch00_it02 --> ch05_it02
    ch05_it03["ch05.it03: Regional Economies I: Southern Tagalog, Cebu, Iloilo and Negros"]
    ch05_it02 --> ch05_it03
    ch05_it04["ch05.it04: Regional Economies II: Ilocos, Bicol, Lanao"]
    ch05_it03 --> ch05_it04
    ch05_it05["ch05.it05: Why Activity Clusters"]
    ch05_it04 --> ch05_it05
    ch05_it06["ch05.it06: Test a Regional Development Claim"]
    ch05_it05 --> ch05_it06
    ch03_it04 --> ch05_it06
    ch06_it01["ch06.it01: Why a Separate Arrangement?"]
    ch05_it02 --> ch06_it01
    ch00_it02 --> ch06_it01
    ch06_it02["ch06.it02: The Constitutional Door and the Organic Law"]
    ch06_it01 --> ch06_it02
    ch02_it03 --> ch06_it02
    ch02_it04 --> ch06_it02
    ch06_it03["ch06.it03: A Parliament Inside a Presidential Republic"]
    ch06_it02 --> ch06_it03
    ch03_it03 --> ch06_it03
    ch06_it04["ch06.it04: Money and Powers: Block Grant and Shared Taxes"]
    ch06_it02 --> ch06_it04
    ch04_it04 --> ch06_it04
    ch06_it05["ch06.it05: Clans, Transition, and Delivery"]
    ch06_it03 --> ch06_it05
    ch06_it04 --> ch06_it05
    ch03_it01 --> ch06_it05
    ch07_it01["ch07.it01: A Redistributed Farm That Stays Poor"]
    ch01_it03 --> ch07_it01
    ch00_it07 --> ch07_it01
    ch07_it02["ch07.it02: Who Shapes the Reform Rules"]
    ch07_it01 --> ch07_it02
    ch03_it01 --> ch07_it02
    ch02_it01 --> ch07_it02
    ch07_it03["ch07.it03: The Industrialization That Thinned Out"]
    ch07_it02 --> ch07_it03
    ch05_it05 --> ch07_it03
    ch00_it07 --> ch07_it03
    ch07_it04["ch07.it04: What a Factory Faces: Power, Ownership, and Policy Tools"]
    ch07_it03 --> ch07_it04
    ch02_it05 --> ch07_it04
    ch07_it05["ch07.it05: Diagnose an Agrarian or Industrial Bill"]
    ch07_it04 --> ch07_it05
    ch03_it05 --> ch07_it05
    ch07_it06["ch07.it06: Upper-Middle Income, Unevenly"]
    ch05_it06 --> ch07_it06
    ch07_it03 --> ch07_it06
    ch08_it01["ch08.it01: An Incident at a Shoal: Which Rights Apply?"]
    ch00_it02 --> ch08_it01
    ch02_it05 --> ch08_it01
    ch08_it02["ch08.it02: The 2016 Award: Winning Is Not Enforcing"]
    ch08_it01 --> ch08_it02
    ch02_it02 --> ch08_it02
    ch08_it03["ch08.it03: ASEAN and the Unfinished Code of Conduct"]
    ch08_it02 --> ch08_it03
    ch08_it04["ch08.it04: Balancing Ally, Trading Partner, and Autonomy"]
    ch08_it03 --> ch08_it04
    ch07_it03 --> ch08_it04
    ch08_it05["ch08.it05: Citizens Abroad and the Fuel Lifeline"]
    ch08_it04 --> ch08_it05
    ch07_it06 --> ch08_it05
    ch08_it06["ch08.it06: Write a Foreign-Service Options Memo"]
    ch08_it05 --> ch08_it06
    ch02_it05 --> ch08_it06
    ch08_it07["ch08.it07: Capstone: Four Unseen Cases, No Template"]
    ch08_it06 --> ch08_it07
    ch04_it06 --> ch08_it07
    ch05_it06 --> ch08_it07
    ch06_it05 --> ch08_it07
    ch07_it05 --> ch08_it07
```

## Chapter 0: Civic and Numeric Groundwork *(Pre-Training)*

Install the map, legal hierarchy, offices, public-money vocabulary, and arithmetic that every later diagnosis relies on.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch00.it01` | Islands and Tiers: Where Government Happens | `factual` | Island groups (Luzon, Visayas, Mindanao), Local government tiers (province, city, municipality, barangay), Administrative region versus elected government | - | Every administrative region has an elected regional government (only the Bangsamoro region does); Every city is supervised by the surrounding province (highly urbanized and independent component cities are not) | - |
| `ch00.it02` | State, Nation, and Sovereignty | `conceptual` | State (people, territory, government, sovereignty), Government versus state, Nation or ethnolinguistic community versus state | ch00.it01 | Opposing an administration is the same as opposing the Republic; One state implies one culture and one set of interests | - |
| `ch00.it03` | Rules With Ranks | `conceptual` | Constitution as supreme law, Republic Act (law passed by Congress), Executive order and local ordinance, Judicial review | ch00.it02 | A popular or well-meant law cannot be unconstitutional; An executive order can override a Republic Act | - |
| `ch00.it04` | Offices: Who Does What | `factual` | Executive, legislative, and judicial branches, Senate (elected nationwide) and House (district and party-list members), Local chief executive versus sanggunian (local council) | ch00.it01, ch00.it03 | Each senator represents a province or region; Mayors make local laws on their own | - |
| `ch00.it05` | Following Public Money | `conceptual` | Tax revenue versus borrowing, Appropriation (legal authority to spend), National transfer versus local own-source revenue | ch00.it04 | An appropriated peso is already spent or certain to be released; Most local governments run mainly on taxes they collect themselves | - |
| `ch00.it06` | Shares, Ratios, and Per-Person Figures | `procedural` | Percentage share (part ÷ whole × 100), Per-capita value (total ÷ population), Solving the share equation for the part | Basic arithmetic with whole numbers and decimals, Rearranging a single equation with one unknown | The place with the larger total is better off; If a share rose, the amount must have risen | - |
| `ch00.it07` | Output, Sectors, and Income | `conceptual` | Gross domestic and regional product (value produced in a place), Agriculture, industry, and services, Gross national income (income received by residents), Remittances | ch00.it06 | GDP per person is what a typical person earns; Money sent home by overseas workers counts as Philippine production | - |

## Chapter 1: Beyond Blame: Reading a Problem as a System

Start from a concrete public failure, test 'bad people' as an explanation, and assemble the four-lens diagnosis used throughout the course.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch01.it01` | The Flooded Barangay: Why 'Corrupt Officials' Is Only a Start | `mixed` | Individual-blame explanation, Structural explanation (rules, incentives, capacity), Replacement test (would an honest successor change the outcome?) | ch00.it04, ch00.it05 | National problems persist mainly because Filipinos or their leaders lack good values; A structural explanation excuses individual wrongdoing | `scene`: A flooded barangay street beside a half-built flood wall whose project board declares it complete; no real names, faces, or logos |
| `ch01.it02` | Who Decides, Who Pays, Who Can Check | `procedural` | Actor map (who holds which authority), Interest (what each actor gains or risks), Check or veto point | ch01.it01 | Whoever announces a project controls it from start to finish; Elections are the only check on officials | - |
| `ch01.it03` | Four Lenses: Constitutional, Dynastic, Regional, Economic | `conceptual` | Constitutional constraint (what law permits), Dynastic constraint (who controls offices), Regional constraint (which places and peoples differ), Economic constraint (what money and production allow) | ch01.it02, ch00.it07 | A good diagnosis finds the single real cause; If an action is legal, it is therefore feasible | - |
| `ch01.it04` | First Unaided Diagnosis: A Fix That Only Swaps People | `procedural` | Binding constraint (the one that stops the plan first), Disconfirming evidence (what would change the diagnosis) | ch01.it03 | Harsher penalties alone will fix a failure that the rules keep reproducing | - |

## Chapter 2: The 1987 Constitutional Skeleton

Learn who can act, who can stop whom, and which limits ordinary politics cannot remove, starting from live disputes.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch02.it01` | A Budget Case: The Power of the Purse Has Edges | `mixed` | Congressional power of the purse, Bar on raising the President's recommended appropriations (Art. VI, Sec. 25(1)), Presidential item veto | ch01.it02, ch00.it03, ch00.it05 | Because Congress passes the budget, it may add any amount it likes; Unprogrammed appropriations are unconstitutional by nature | - |
| `ch02.it02` | Checks Between Branches | `conceptual` | Veto and two-thirds override, Oversight and impeachment, Judicial review for grave abuse of discretion | ch02.it01 | Separation of powers means branches never constrain each other; The Supreme Court can write the law that Congress failed to pass | - |
| `ch02.it03` | Mandates That Wait for a Law | `conceptual` | Self-executing versus non-self-executing provisions, Enabling law, Legislative inaction as a constraint | ch02.it02 | The constitutional word 'prohibit' disqualifies candidates immediately; The 2026 ruling itself banned political dynasties | - |
| `ch02.it04` | Local Autonomy Is Not Sovereignty | `conceptual` | Unitary state, Local autonomy (Art. X), General supervision versus control | ch02.it02, ch00.it01 | The President may overrule any local decision he dislikes; Shifting to federalism would by itself even out development | `metaphor_illustration`: A referee who stops rule-breaking but never calls plays, set beside a coach who directs every move |
| `ch02.it05` | Constitutional Gates for Capital and Alliances | `mixed` | Nationality limits on land and certain enterprises (Art. XII), Two-thirds Senate concurrence in treaties, Rules on foreign troops and bases (Art. XVIII, Sec. 25) | ch02.it03 | Every agreement with a foreign government needs Senate concurrence; Every foreign-investment restriction is written in the Constitution | - |

## Chapter 3: Dynasties, Parties, and Patronage

See how family control, weak parties, and discretionary money shape which policies pass and which get carried out.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch03.it01` | One Surname, Many Offices | `mixed` | Political dynasty (relatives holding or rotating offices), Simultaneous ('fat') versus successive ('thin') dynasty, Degrees of blood and marriage relationship (consanguinity and affinity) | ch01.it02, ch00.it04 | A dynasty exists only when a relative inherits the same seat; Because voters chose them, family control cannot limit competition | - |
| `ch03.it02` | Term Limits and the Family Relay | `conceptual` | Term limits (three consecutive terms for representatives and local officials), Substitution by kin to keep control, Incumbency advantage | ch03.it01 | Term limits guarantee real turnover of power | `metaphor_illustration`: A relay team of relatives who swap lanes each lap while the baton never leaves the family |
| `ch03.it03` | Parties Without Glue | `conceptual` | Program-based versus personality-based parties, Party switching toward the sitting President, Party-list system and its capture | ch03.it02, ch02.it02 | A party label reliably tells you a candidate's program; Party switching is only a matter of individual character | - |
| `ch03.it04` | Patronage and the Discretionary Peso | `conceptual` | Patronage exchange (aid for loyalty), Discretionary funds and budget insertions, Voter choice under economic insecurity | ch03.it03, ch02.it01 | Voters who accept political aid are simply ignorant or morally weak; Striking down one pork fund ended discretionary spending | - |
| `ch03.it05` | Stress-Test an Anti-Dynasty Bill | `procedural` | Design levers (degree, simultaneity, succession, territorial scope), Adaptation simulation (how a family would rearrange candidacies), Lawmakers' stake in the rule they write | ch03.it04, ch02.it03 | Any law titled 'anti-dynasty' substantially reduces dynastic control; Only Congress can ever enact a national law | - |

## Chapter 4: Follow the Peso: Decentralization and the NTA

Trace devolution and the allotment formula to see why national and local governments clash, and why more money does not guarantee better services.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch04.it01` | A Closed Rural Health Unit: What 1991 Moved Down | `mixed` | Devolution under the 1991 Local Government Code, Devolved services (health, agriculture, social welfare), Expenditure assignment (which level must deliver) | ch02.it04, ch00.it05 | Every health-service failure is the Department of Health's fault; Devolution moved each service completely to local governments | - |
| `ch04.it02` | From IRA to NTA: The Mandanas Shift | `mixed` | National Tax Allotment (formerly Internal Revenue Allotment), Mandanas-Garcia ruling (share of all national taxes, applied from 2022), Computation base from the third preceding year | ch04.it01, ch02.it02, ch00.it06 | The Mandanas ruling raised the local share above 40%; This year's allotment is computed from this year's collections | - |
| `ch04.it03` | Slicing the Pool: Who Gets What | `procedural` | Split across levels (provinces 23%, cities 23%, municipalities 34%, barangays 20%), Formula within provinces, cities, and municipalities (population 50%, land area 25%, equal share 25%), City conversion and its effect on other shares | ch04.it02, ch00.it06 | The allotment is divided case by case according to political favor; Equal totals mean equal resources per resident | - |
| `ch04.it04` | Own-Source Revenue and Dependency | `procedural` | Local taxing powers (real property and business taxes), Dependency ratio (NTA ÷ total local income), Fiscal autonomy versus transfer dependence | ch04.it03 | All local governments depend on the allotment to a similar degree; A bigger allotment automatically means more fiscal autonomy | - |
| `ch04.it05` | Why More Money Is Not Automatically Better Service | `conceptual` | Administrative capacity, Local spending priorities and political payoffs, Blurred accountability when two levels deliver | ch04.it04, ch03.it04 | Decentralization automatically improves governance because officials are closer to the people; Poor local results prove services must be recentralized | `comparison`: Two municipal health units with similar funding per resident: one staffed and stocked, one shuttered and bare; no real places or faces |
| `ch04.it06` | Diagnose a National-Local Fiscal Dispute | `procedural` | Automatic release of the local share (Art. X, Sec. 6), Unfunded or disputed mandate, Resolution venues (budget bargaining, legislation, courts) | ch04.it05, ch02.it04 | Winning in court always restores past amounts (the Mandanas ruling applied only going forward); Every fiscal dispute is settled by the Supreme Court | - |

## Chapter 5: Many Philippines: Region, Language, and Economy

Replace Manila-as-the-nation with distinct language communities and regional economies, and test development claims place by place.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch05.it01` | Manila Is Not the Country | `mixed` | Metropolitan concentration (primacy), Regional product per person, National average versus regional spread | ch00.it07, ch01.it03 | What is true of Metro Manila is true of the Philippines; A rising national average means every region is rising | - |
| `ch05.it02` | Language Maps and Government Maps | `conceptual` | Ethnolinguistic communities (Tagalog, Cebuano, Hiligaynon, Ilocano, Bikolano, Maranao, and others), Administrative region boundary, Boundary mismatch (Negros Island Region joins Hiligaynon- and Cebuano-speaking areas) | ch05.it01, ch00.it02 | Each region has one language and one political interest; Tagalog is every Filipino's first language | `concept_diagram`: Language areas and administrative regions as two translucent layers over one verified base map, with mismatches such as Negros highlighted |
| `ch05.it03` | Regional Economies I: Southern Tagalog, Cebu, Iloilo and Negros | `mixed` | CALABARZON export-manufacturing corridor, Cebu as a second hub (trade, services, tourism, exports), Iloilo and Negros economy (sugar, rice, services) | ch05.it02 | Regional income gaps mainly reflect cultural traits such as thrift or diligence; Cebuano speakers live mainly on Cebu island (the language is also widespread elsewhere, including Mindanao) | - |
| `ch05.it04` | Regional Economies II: Ilocos, Bicol, Lanao | `mixed` | Ilocos (farming, tobacco excise shares, long-distance migration), Bicol (typhoon exposure and farm livelihoods), Lanao (Maranao trade networks and Marawi recovery after 2017) | ch05.it03 | Poorer regions are poor mainly because their people work less; Recovery is finished once the fighting or the storm ends | - |
| `ch05.it05` | Why Activity Clusters | `conceptual` | Agglomeration (firms and workers locate near each other), Inter-island connectivity cost, Migration as a household strategy | ch05.it04 | Declaring an economic zone is enough to create jobs there; Moving to Manila shows people do not value their home province | `annotated_object`: A cutaway of one crate's trip from farm to market across two islands, annotated with each handling, waiting, and fuel cost |
| `ch05.it06` | Test a Regional Development Claim | `procedural` | Claim breakdown (who, where, measured how), Level versus growth rate, Distribution of gains within a region | ch05.it05, ch03.it04 | Fast growth means a region is already well off; A new expressway or mall proves broad development | - |

## Chapter 6: Bangsamoro: Autonomy as Peace Design

Diagnose asymmetric autonomy by linking history, constitutional basis, fiscal design, clan politics, and the first elected Bangsamoro Parliament.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch06.it01` | Why a Separate Arrangement? | `mixed` | Bangsamoro identity spanning several peoples, Armed conflict and peace talks (with the MNLF and MILF), Non-Moro Indigenous and settler communities inside the area | ch05.it02, ch00.it02 | Bangsamoro is a single ethnic group with one language; The conflict reduces to religion alone | - |
| `ch06.it02` | The Constitutional Door and the Organic Law | `conceptual` | Autonomous region authorized by Art. X, Organic law ratified by plebiscite (Bangsamoro Organic Law, RA 11054), Asymmetric autonomy | ch06.it01, ch02.it03, ch02.it04 | Autonomy is the same as independence or a federal system; Every province joins once the proposed region as a whole votes yes | `concept_diagram`: The Republic containing the Bangsamoro region with its provinces, cities, and Special Geographic Area, and Sulu shown outside the regional boundary |
| `ch06.it03` | A Parliament Inside a Presidential Republic | `conceptual` | Chief Minister chosen by Parliament, Party, district, and sectoral seats, Coalition building without a single-party majority | ch06.it02, ch03.it03 | Voters elect the Chief Minister directly; The party with the most votes automatically forms the government | - |
| `ch06.it04` | Money and Powers: Block Grant and Shared Taxes | `mixed` | Automatically appropriated block grant, Regional share of national taxes collected in the region, Reserved, concurrent, and exclusive powers | ch06.it02, ch04.it04 | Congress can skip the block grant in any year it chooses; Autonomy gives the region its own defense and foreign policy | - |
| `ch06.it05` | Clans, Transition, and Delivery | `conceptual` | Clan politics and rido (clan feud), Shift from appointed transition authority to elected government, Peace dividend versus elite capture | ch06.it03, ch06.it04, ch03.it01 | A new autonomous parliament automatically ends patronage; Clan politics is peculiar to Moro culture | - |

## Chapter 7: Land, Factories, and Remittances

Follow agrarian reform and industrial policy to see how power, law, and market position shape which jobs the economy creates.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch07.it01` | A Redistributed Farm That Stays Poor | `mixed` | Agrarian reform as land redistribution (CARP, 1988), Complements (irrigation, credit, roads, technical help), Fragmentation and informal re-concentration (pawned or leased land) | ch01.it03, ch00.it07 | Land reform succeeds once titles are handed out; Low farm output shows that farmers manage land badly | `comparison`: The same small rice plot twice: one with irrigation, farm road, and storage; one rain-fed and cut off, with its harvest going to a lender |
| `ch07.it02` | Who Shapes the Reform Rules | `conceptual` | Elite influence on lawmaking and implementation, Loopholes and delay (the stock distribution option at Hacienda Luisita), Debt relief under the 2023 New Agrarian Emancipation Act | ch07.it01, ch03.it01, ch02.it01 | Once a reform law passes, implementation follows; Condoning amortization debt by itself raises farm productivity | - |
| `ch07.it03` | The Industrialization That Thinned Out | `conceptual` | Protection of home industry versus export-oriented liberalization, Early shrinking of manufacturing (premature deindustrialization), Growth led by services and remittances | ch07.it02, ch05.it05, ch00.it07 | Economic growth automatically brings factory jobs; Booming call centers and remittances mean the industry problem is solved | `metaphor_illustration`: A ladder from farm work to high-productivity work with a narrow, cracked factory rung, so many climbers crowd onto service rungs |
| `ch07.it04` | What a Factory Faces: Power, Ownership, and Policy Tools | `conceptual` | Input costs (electricity and logistics), Foreign-ownership rules for investors, Industrial policy tools (incentives, zones, procurement, skills) | ch07.it03, ch02.it05 | Tax holidays alone attract lasting industry; Any protection for local producers counts as sound industrial policy | - |
| `ch07.it05` | Diagnose an Agrarian or Industrial Bill | `procedural` | Winner-loser map (consumers, producers, regions), Support with performance conditions and an end date, Capture and implementation risk | ch07.it04, ch03.it05 | A bill's stated goal predicts its effect; Cheaper imported rice for buyers costs no one | - |
| `ch07.it06` | Upper-Middle Income, Unevenly | `procedural` | Income classification by national income per person, Remittances inside national income, Average versus typical (middle) household | ch05.it06, ch07.it03 | Upper-middle-income status means the typical family is middle class; The classification shows every region reached that level | - |

## Chapter 8: Statecraft Abroad: Sea, ASEAN, and Balance

Diagnose dilemmas where law, alliance, trade, regional consensus, and citizens abroad pull in different directions, then integrate all four lenses unaided.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch08.it01` | An Incident at a Shoal: Which Rights Apply? | `mixed` | Territorial sea (12 nautical miles, sovereignty), Exclusive economic zone (up to 200 nautical miles, resource rights), West Philippine Sea | ch00.it02, ch02.it05 | The exclusive economic zone is sovereign territory just like land; 'West Philippine Sea' means Manila claims the whole South China Sea | `annotated_object`: A stylized cross-section from shoreline outward showing baseline, territorial sea, exclusive economic zone, seabed, and a reef exposed only at low tide |
| `ch08.it02` | The 2016 Award: Winning Is Not Enforcing | `conceptual` | Arbitration under the law of the sea, Rejection of China's nine-dash-line historic-rights claim, Binding versus enforceable | ch08.it01, ch02.it02 | The award decided who owns the islands and rocks; A binding ruling enforces itself | - |
| `ch08.it03` | ASEAN and the Unfinished Code of Conduct | `conceptual` | ASEAN consensus and non-interference, Diverging member interests toward China, Code of Conduct negotiation | ch08.it02 | The ASEAN chair can impose an agreement on members; ASEAN is a military alliance that will defend a member | - |
| `ch08.it04` | Balancing Ally, Trading Partner, and Autonomy | `conceptual` | Treaty alliance and access arrangements (Mutual Defense Treaty, EDCA), Economic exposure to a rival claimant, Balancing, hedging, and accommodation | ch08.it03, ch07.it03 | Foreign policy is just the personality of the sitting President; Closer security ties with one power require ending trade with the other | - |
| `ch08.it05` | Citizens Abroad and the Fuel Lifeline | `mixed` | Duty to assist overseas nationals, Dependence on imported fuel, Crisis options (public stance, quiet diplomacy, repatriation) | ch08.it04, ch07.it06 | Foreign policy is only about defense and territory; The loudest public stance best protects citizens abroad | - |
| `ch08.it06` | Write a Foreign-Service Options Memo | `procedural` | Legal red lines versus negotiable choices, Knock-on effects for domestic, regional, and great-power audiences, Reversal trigger (when to change course) | ch08.it05, ch02.it05 | One option can fully satisfy security, trade, and public opinion; Diplomacy requires avoiding any stated legal position | - |
| `ch08.it07` | Capstone: Four Unseen Cases, No Template | `procedural` | Unprompted selection of the lenses that bind, Interaction between constraints | ch08.it06, ch04.it06, ch05.it06, ch06.it05, ch07.it05 | Every case weighs the four lenses equally; A confident recommendation needs no stated uncertainty | - |
