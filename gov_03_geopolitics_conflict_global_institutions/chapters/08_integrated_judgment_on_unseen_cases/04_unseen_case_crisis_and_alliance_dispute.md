## Unseen Case: Crisis and Alliance Dispute

### Advance Organizer

**Goal.** Given a crisis you have never seen, in which allies disagree, you will:

1. Reach a judgment.
2. Test the historical comparison that people find tempting.
3. Defend your judgment against the best opposing case you can write.

**Refresher.** The Full Crisis Assessment chains your tools in order (evidence, hypotheses, deterrence, constraints, branches, estimate), so each judgment rests on visible earlier ones.

**Use this procedure when** a decision is pending, the evidence is incomplete, and someone says "this is just like…".

This unit adds two tools:

- **Analogy testing:** treating a historical comparison as a claim, and checking it feature by feature before borrowing its lesson.
- **Counter-estimate:** a second, complete estimate that you write yourself, arguing for a different judgment from the same evidence.

### The case

Three states form the **Northern Compact**: Arvia (small, on the front line), Belm (a trading economy) and Calder (the strongest member). Dorran is Arvia's large neighbor.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 190" width="100%" role="img" aria-label="Schematic of Arvia's coast, its 12 nautical mile territorial sea, its exclusive economic zone, and boardings at about 40 nautical miles">  
<title>Where the boardings happen (svg_diagram)</title>  
<rect x="0" y="0" width="640" height="190" fill="`#ffffff`" />  
<text x="320" y="24" font-size="16" text-anchor="middle" fill="`#111111`">Where the boardings happen (svg_diagram)</text>  
<rect x="10" y="40" width="80" height="100" fill="`#d9c9a3`" />  
<rect x="90" y="40" width="120" height="100" fill="`#9fc5e8`" />  
<rect x="210" y="40" width="420" height="100" fill="`#d6eaf8`" />  
<text x="50" y="94" font-size="14" text-anchor="middle" fill="`#111111`">Arvia</text>  
<text x="150" y="70" font-size="13" text-anchor="middle" fill="`#111111`">Territorial sea</text>  
<text x="150" y="128" font-size="13" text-anchor="middle" fill="`#111111`">0 to 12 nm</text>  
<text x="500" y="70" font-size="13" text-anchor="middle" fill="`#111111`">Exclusive economic zone</text>  
<text x="500" y="128" font-size="13" text-anchor="middle" fill="`#111111`">12 to 200 nm</text>  
<circle cx="300" cy="90" r="8" fill="`#b03a2e`" />  
<text x="316" y="95" font-size="13" fill="`#b03a2e`">Boardings, about 40 nm out</text>  
<text x="320" y="170" font-size="12" text-anchor="middle" fill="`#111111`">Not to scale. nm = nautical mile (1.852 km).</text>  
</svg>

| Item | Report | Quality |
| --- | --- | --- |
| E1 | In three weeks, Dorran's coast guard boarded 9 of 30 Arvia-bound merchant ships, releasing each within hours. | Confirmed |
| E2 | Dorran calls these "safety inspections in waters we have historically administered." | Official statement |
| E3 | Dorran's warships remain in port, six hours' sailing from Arvia's outer island. | Confirmed by imagery |
| E4 | One new Arvian source says Dorran will seize the outer island within a month. | Single source, reliability unknown |
| E5 | Three newspapers report the seizure plan. All trace back to E4. | Circular reporting |
| E6 | Dorran privately tells Belm it could pause boardings if Arvia accepts a joint port security commission. | One channel, words only |
| E7 | Belm buys 60% of a key industrial input from Dorran. Belm takes 4% of Dorran's exports. | Trade data |

**The split.** Arvia wants the mutual-defense clause invoked and Calder's navy escorting ships. Its foreign minister says, "This is Munich." Belm calls it a police matter, favors talks and opposes warships. Calder is undecided. The Compact decides by consensus. Its treaty allows consultation on any security threat, and after an armed attack each member takes the action it judges necessary.

> [!question] Entry Prediction  
> "Munich taught us that giving way invites more. So refuse all talks and send warships." Before reading on, name the weakest step in this argument.

> [!check]- Answer & Why  
> The weakest step is assuming that this case shares the features that made Munich turn out as it did. The minister has shown only a surface likeness: a strong state pressing a small one. Nothing yet shows that Dorran's aims are unlimited, that talking would surrender anything, or that warships are the only way to resist. A familiar story comes to mind easily, and that ease says nothing about how well it fits.

### Conceptual Why + Worked Example

**Why test an analogy?** A historical case is a bundle. Its outcome came from particular features acting together. When you borrow the lesson, you silently assume the new case has those features.

**Why write a counter-estimate?** Once you have drafted a judgment, new material tends to look like support for it (anchoring and confirmation bias). Building the opposite case forces you to find what your judgment really rests on.

```mermaid
flowchart TD
  A[1 Grade evidence and compare hypotheses] --> B[2 Find the deterrence thresholds]
  B --> C[3 Map the alliance split]
  C --> D[4 Check law, trade and institutions]
  D --> E[5 Test the analogy]
  E --> F[6 Draft branches and estimate]
  F --> G[7 Write the counter-estimate]
  G --> H{Where do they part?}
  H -->|Counter fails there| I[Keep judgment]
  H -->|Unresolved| J[Lower confidence and hedge]
  H -->|Counter is stronger| K[Change judgment]
```

#### Step 1: Compare hypotheses

- **H1:** Dorran wants control over Arvia's sea approaches without fighting (a limited aim).
- **H2:** The boardings prepare a seizure of the island (a larger aim).
- **H3:** These are ordinary inspections.

| Evidence | H1 | H2 | H3 |
| --- | --- | --- | --- |
| E1 boardings of Arvia-bound ships | Fits | Fits | Strains |
| E2 "historic administration" | Fits | Fits | Strains |
| E3 navy in port | Fits | Strains | Fits |
| E4/E5 seizure report (**one** source) | Neutral | Fits | Neutral |
| E6 offer to pause | Fits | Strains, unless a ruse | Strains |

**Why this step:** E1 and E2 are the most dramatic items, but they cannot separate H1 from H2. Analysis of Competing Hypotheses looks for *diagnostic* evidence, meaning evidence that fits one explanation better than another. H1 leads. H2 survives.

#### Step 2: Find the deterrence thresholds

Let $p$ be the probability Dorran assigns to allied resistance. Holding back is worth 0. A move is worth $+G$ if unopposed and $-L$ if resisted. The move and holding back are equal when

$$
(1-p)G - pL = 0 \quad\Rightarrow\quad p^* = \frac{G}{G+L}
$$

The payoff numbers below are **assumptions chosen for illustration**.

| Dorran's move | $G$ | $L$ | Threshold $p^*$ |
| --- | --- | --- | --- |
| Seize the island | 8 | 12 | $8/20 = 0.40$ |
| Keep boarding ships | 3 | 1 | $3/4 = 0.75$ |

**Why this step:** Dorran is deterred when its believed $p$ exceeds $p^*$. Boardings are cheap to abandon if challenged, so deterring them takes much more credibility than deterring seizure. That is why gray-zone action (pressure kept below open fighting) is hard to stop. A visible allied split lowers $p$ for both moves.

#### Step 3: Map the alliance split

Arvia fears **abandonment**: its allies will not show up. Belm fears **entrapment**: it will be dragged into a fight over another state's quarrel. This is the Alliance Dilemma, and a good response must answer both fears.

| Option | Deterrent effect | Alliance and escalation cost |
| --- | --- | --- |
| Invoke defense clause, send warships | Strong only if united | Belm blocks; navies raise the level of confrontation |
| Accept joint commission | Rewards boardings | Gives Dorran a say at Arvia's port |
| Consult; jointly restate defense of all Arvian territory; Arvian coast-guard escorts with Calder observers aboard | Raises $p$ for both moves | Belm can plausibly accept; some collision risk remains |

The third option is **deterrence by denial** (making the move hard to carry out) at the same coast-guard level as the challenge.

#### Step 4: Check law, trade and institutions

**Law.** Arvia's territorial sea is effectively its sovereign waters. In the wider exclusive economic zone it holds resource rights, while foreign ships keep freedom of navigation. Assume all parties have joined the UN law of the sea convention. Dorran then has no evident basis to board these ships.

Unlawful does not automatically mean "armed attack," the trigger for self-defense. A tribunal might issue a binding ruling, but **no world police would enforce it**. China, for example, refused to take part in the 2016 South China Sea arbitration and rejects the award.

**Trade.** Interdependence does not guarantee restraint. E7 shows lopsided dependence: Belm needs Dorran far more than Dorran needs Belm. Here trade mainly restrains Belm.

**Institutions.** Assume a permanent member friendly to Dorran would veto any binding UN Security Council measure. Compare what different designs could offer a dispute like this:

| Design | How it decides or works | What it could offer | Limit set by members |
| --- | --- | --- | --- |
| NATO | Consensus; integrated command | Consultation; collective defense after armed attack | Each chooses its contribution |
| EU | Supranational law in some areas; qualified majority on trade | Trade response | Foreign-policy sanctions generally need unanimity |
| UN | Security Council; General Assembly | Binding Council measures, or Assembly recommendation | Permanent-member veto; recommendations do not bind |
| WTO | Panels on trade rules | Ruling on trade retaliation | No maritime mandate; appeals can stall |
| IMF | Quota-weighted voting | Loan with conditions if Arvia's economy suffers | Large shareholders dominate; no defense role |
| ASEAN | Consensus, non-interference | Dialogue forum and statement | No collective defense |
| APEC | Non-binding commitments | Side meetings between leaders | Economic agenda, peer pressure only |
| AU | Peace and Security Council | Mediation | Article 4(h) intervention covers war crimes, genocide and crimes against humanity, not boardings |

On the WTO, the EU noted in May 2026 that the dispute system had not been fully functional for over six years. Across the table, a body's reach depends on what its members delegated, vote for and supply. Even a strong EU court relies on members to carry out its rulings. [eeas.europa.eu](https://www.eeas.europa.eu/delegations/world-trade-organization-wto/eu-statements-made-regular-dispute-settlement-body-meeting-22-may-2026_en)

#### Step 5: Test the analogy

State it as a causal claim: *"At Munich in 1938, concession led to further aggression because of certain features. Those features are present here."* Then score the features.

| Load-bearing feature of Munich | Here? | Basis |
| --- | --- | --- |
| Challenger's aims went far beyond the stated demand (Germany took more Czech land in March 1939) | **Unknown** | H1 and H2 both live |
| Concession surrendered defensive positions | **Depends** | Talks alone, no; the commission, partly |
| The threatened state was shut out of the deal | **Risk of match** | E6 bypasses Arvia |
| The concession was practically irreversible | **Depends** | A time-limited deal would differ |
| The live choice appeared to be concession or war | **Differs** | Escorts and consultation exist |

A feature is **load-bearing** if changing it would change the lesson.

Now try a rival analogy. **July 1914** warns that firm allied backing and military momentum can widen a local quarrel. But the automatic mobilization plans of 1914 have no counterpart in this dossier.

**What survives:** do not bargain over Arvia's head, and do not give Dorran a lasting hold on its port (from 1938). Keep a crisis channel and control military momentum (from 1914). "All talks are appeasement" does not survive. Neither analogy supplies a probability.

#### Step 6: Draft branches and an estimate

| Branch | Signposts |
| --- | --- |
| Boardings persist without force | Same pattern; navy stays in port |
| Negotiated pause | Dorran accepts Arvia at the table; boardings slow |
| Seizure or armed clash | Troops and landing craft loading; leave cancelled; rising official grievance language |

The likelihood words follow the US intelligence standard: unlikely means 20 to 45%, likely 55 to 80%, and very likely 80 to 95%. Likelihood (how probable the event is) stays in a separate sentence from confidence (how solid the basis is). [irp.fas.org](https://irp.fas.org/dni/icd/icd-203.pdf)

> **Draft estimate.** It is unlikely that Dorran will use armed force against Arvian territory in the next 60 days, assuming all three members restate their commitment. Confidence in this judgment is moderate. It is very likely that Dorran will attempt more boardings in the next two weeks.

**Off-ramp.** Boardings end. Arvia, sitting at the table itself, publishes cargo declarations checked by an agreed third party. No Dorran officers enter its port. The deal expires in six months unless renewed, changes no one's legal claims, and sets up a coast-guard hotline. Dorran can say its safety concern was met, which saves face.

#### Step 7: Write the counter-estimate

Use the same evidence, invent nothing, and argue to win.

> **Counter-estimate.** It is likely that Dorran will move against the island within 60 days. The boardings probe allied resolve, and the split suggests resistance is doubtful. Ships in port mean little when the island is six hours away. An offer made only to Belm is designed to widen the split.

**Find the crux**, the point where the two estimates part. Here it is how much E3 counts against H2. The draft leaned on the quiet navy, but a six-hour sail makes that weak reassurance. This is a fair hit.

The counter-estimate also has a weakness. Its only direct evidence of a seizure plan is one unproven source, repeated three times. A split shows Dorran an *opportunity*, not an *intention*.

**Defended judgment.** Keep "unlikely," but lower confidence to **low**. Seek reporting on loading, fuel and leave. Put a small, publicly announced Calder liaison team on the island as a modest tripwire, subject to Calder's consent and Arvia's invitation. Pair it with the joint statement, the escorts and the off-ramp.

**Why this step:** the counter-estimate changed something real. If it had changed nothing, you should check whether you wrote a weak opponent.

### Faded Example

Varn has moved three brigades to a mountain pass on the border of Lio. Lio asks its allies, Tey and Soren, for an air-defense battalion. It would take 10 days to arrive, be publicly announced and be unable to strike deep into Varn. Varn has no ally pledged to fight beside it. The Varn hotline has gone unanswered for four days. Soren refuses: "This is July 1914. Any military move starts a chain reaction."

Already done for you: **H1** is that Varn is using the troops to extract concessions. **H2** is that Varn is preparing an attack. The troop movement alone does not separate them.

> [!question] Faded Step 1: Threshold  
> If Varn gains 5 from an unopposed attack and loses 15 from an opposed one, what is $p^*$?

> [!check]- Answer & Why  
> $p^* = 5/(5+15) = 0.25$. Varn is deterred if it believes resistance is more than 25% likely. Losses from a failed attack are large compared with the gain, so a modest but credible signal may be enough, if Varn's payoffs really look like this.

> [!question] Faded Step 2: Test the analogy  
> Score each 1914 feature as match, differ or unknown: (a) war plans turned mobilization into almost immediate attack; (b) interlocking commitments on both sides; (c) poor communication under time pressure; (d) leaders believed striking first paid.

> [!check]- Answer & Why  
> (a) The allied battalion **differs**, since it is defensive and limited; Varn's own plans are **unknown**. (b) **Differs**: Varn has no pledged partner. (c) **Partial match**: the hotline is silent and there is a 10-day window. (d) **Unknown**: mountain terrain may favor defense, but what matters is Varn's belief. The analogy supports restoring communication. It does not support the claim that any military move causes war.

> [!question] Faded Step 3: Counter-estimate and crux  
> Your draft says an attack is unlikely if the battalion is sent. Write the strongest opposing case in two sentences, then name the crux and one thing to watch.

> [!check]- Answer & Why  
> **Counter:** Varn will probably attack *before* day 10, because the announced arrival closes its window. The silent hotline fits a government that has stopped bargaining. **Crux:** whether Varn believes delay will cost it a decisive advantage. **Watch:** assault preparations such as forward ammunition, field hospitals and breaching equipment. **Hedge:** reach Varn through a third party, state the battalion's limits, and shorten the arrival time if possible. A defensive deployment can still create a dangerous window.

### Boundary Conditions & Failure Modes

| Failure | What goes wrong | Repair |
| --- | --- | --- |
| Features chosen after the verdict | The test merely confirms your preference | List features before scoring |
| Counting matches | Five surface matches outweigh one decisive difference | Ask which differences change the lesson |
| Mostly "unknown" scores | The analogy is carrying guesses | Treat it as a source of questions only |
| Weak counter-estimate | Your draft wins by default | Write what a capable opponent would sign |
| Invented counter-facts | You are testing a different case | Change interpretations, keep the evidence |
| "Both are plausible" | The decision maker gets no judgment | Give a likelihood, confidence and crux |
| Very short deadline | No time for every step | Test the two biggest features and write the shortest serious counter-case |
| Possible deception | Both estimates may rest on staged evidence | Flag what Dorran could cheaply fake |

The thresholds also depend on guessed payoffs and on a leader who weighs gains against losses roughly as modeled. Change the numbers and see whether your advice survives. For example, raising the island gain from 8 to 12 moves $p^*$ from 0.40 to 0.50.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted Problem  
> Sarn is building a runway on a disputed reef, 80 nm from Sarn and 150 nm from Tamsin. Under natural conditions the reef is underwater at high tide. Construction is half done. Tamsin's ally Oren wants a naval quarantine (stopping ships that carry building material): "It worked in Cuba in 1962." Its other ally, Ruel, refuses. Sarn has not used force. Assume Sarn gains 6 if it finishes unopposed and loses 4 if opposed. Relative naval strength near the reef is not reported.
>
> Give the threshold, an analogy test with at least three features, an estimate, and a counter-estimate with its crux.

> [!check]- Answer & Why  
> **Threshold:** $p^* = 6/10 = 0.60$. Sarn continues unless it thinks resistance is more likely than 60%.
>
> **Analogy:** (1) Cuba's quarantine aimed to stop deliveries before a capability was fully ready: *partial match*. (2) The US had strong local naval advantage: *unknown*. (3) The site was near the US and far from the USSR: *differs*, since this reef is nearer Sarn. (4) The settlement included a public non-invasion pledge and a private assurance to remove US missiles from Turkey: the slogan "quarantine worked" leaves out the concessions. The analogy does not justify expecting Sarn to back down.
>
> **Constraints:** Building does not turn a submerged-at-high-tide feature into an island with its own territorial sea. That weakens Sarn's legal entitlement but not its physical control. Forcibly stopping ships without self-defense or Council authorization would be legally very hard to justify. Ruel's refusal lowers $p$.
>
> **Sample estimate:** It is very likely that Sarn will continue construction over the next three months. Confidence is moderate. Seek a united statement, legal action, monitoring and a negotiated limit on military equipment.
>
> **Counter-estimate:** A pause is likely, because even limited allied interception would push Sarn's belief in resistance above 0.60 and it will not risk a clash for a half-built runway. **Crux:** can Oren sustain interception without Ruel, and does Sarn believe it? With local strength unreported, this is a collection gap. The main judgment stands only as long as united, sustained resistance remains doubtful.

> [!question] Transfer: A Novel Case  
> Hesk, which refines 80% of the world's supply of a certain mineral, cuts off Ilya, a member of a trade bloc. Ilya has 90 days of stock. A new refinery takes three years. Export licenses require buyers to name the final user. Another member says, "This is the 1973 oil embargo. Embargoes leak, so just wait." Test the analogy, write an estimate and its counter-estimate, and say what you would do.

> [!check]- Answer & Why  
> **Analogy:** In 1973 targeted states could still get some oil because it was traded globally and could be rerouted. Here supply is concentrated (*differs*), end users are tracked (*differs*, if enforced), and third-party resale may happen (*unknown*). The source case also brought a severe price shock, so even there "just wait" was not painless.
>
> **Estimate:** It is likely that Ilya will face a serious shortage within six months. Confidence is low, because resale and substitutes are unmeasured.
>
> **Counter-estimate:** A serious shortage is unlikely, because licenses are hard to police, middlemen will reroute supply, and Hesk loses sales the longer it holds out. **Crux:** how much resold material can reach Ilya before day 90.
>
> **Action:** Do not wait. Measure resale volumes, pool bloc stocks, seek other refiners and offer Hesk a face-saving license channel. A WTO case may stall or meet a national-security defense, so it will not refill the stockpile. Trade ties have become leverage here, not protection.

### Retention Anchors

**Decision triggers**

- "This is another Munich (or 1914, or Cuba)" → list load-bearing features, then score match, differ or unknown.
- Your draft feels obvious → write the counter-estimate.
- Allies disagree → ask who fears abandonment, who fears entrapment, and what each will actually supply.

**Invariants**

- An analogy suggests questions; this case's evidence answers them.
- The counter-estimate uses the same facts.
- Likelihood and confidence are separate judgments.
- Threshold results are only as good as the assumed payoffs.

**Error traps**

- The most familiar analogy does **not** settle the new case.
- A binding ruling does **not** enforce itself.
- Trade ties do **not** by themselves prevent war.
- An institution does **not** supply power its members withhold.
