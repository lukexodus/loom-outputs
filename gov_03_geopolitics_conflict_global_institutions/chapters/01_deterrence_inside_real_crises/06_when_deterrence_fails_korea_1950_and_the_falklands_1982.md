## When Deterrence Fails: Korea 1950 and the Falklands 1982

### Advance Organizer

**Where you are:** Chapter 1, Unit 12 of 57. So far you have treated deterrence as changing an attacker's calculation so that waiting looks better than acting (ch01.it02). This unit asks what went wrong when the attacker acted anyway.

**What you bring:**

- **Observed, Inferred, or Assumed (ch00.it04):** separate what a record shows from what you reason from it and what you take for granted.
- **Credibility threshold (ch01.it03):** the lowest believed chance of resistance that keeps a challenger from acting.
- **Deterrence versus compellence (ch01.it05):** deterrence aims to stop an action not yet taken, while compellence aims to make someone do or undo something.

**The problem solved:** After a deterrent fails, people quickly offer a story. You will learn to hold several stories against the same **dossier** (a collected file of evidence) and say which evidence would tell them apart.

> [!question] Entry Prediction  
> In 1950 the United States was far stronger than North Korea. North Korea invaded South Korea anyway, and the United States fought to defend the South.
>
> Which would you bet on, and what record would prove you wrong?
>
> - **A.** The attackers were irrational.
> - **B.** The attackers expected the United States to stay out, or to arrive too late.
> - **C.** The attackers disliked the existing situation so much that they would have acted even expecting an American fight.

> [!check]- Answer & Why  
> **B has the strongest support**, although C explains part of why North Korea's leader wanted war. A is a weak first bet: an attack that ends badly can still have looked sensible beforehand, given what the attacker believed. To test A you need the attacker's beliefs and aims, not just the outcome. Keep your "prove me wrong" record in mind for the worked example.

### Concrete-to-Abstract Model

#### The grounded case

Korea was divided into two states, each wanting to rule the whole peninsula. North Korea's leader, Kim Il Sung, needed approval and supplies from the Soviet leader, Joseph Stalin.

| Date | Event |
| --- | --- |
| Mid-1949 | American combat troops leave South Korea; advisers remain |
| January 1950 | US Secretary of State Dean Acheson gives a speech on defence in Asia |
| April 1950 | Kim visits Moscow to plan the campaign with Stalin |
| 25 June 1950 | North Korea invades |
| Late June 1950 | The United States commits air, naval, and then ground forces |

#### The representation

Recall the challenger's comparison. Let $W$ be the payoff if it acts and is not resisted, $R$ the payoff if it is resisted, and $S$ the payoff from waiting with the **status quo** (things as they are). The credibility threshold is:

$$
p^* = \frac{W - S}{W - R}
$$

If the challenger's believed chance of resistance, $p$, is below $p^*$, acting beats waiting. A failure can therefore come from a low $p$, a high $p^*$, or both.

```mermaid
flowchart TD
    D["Defender's words and troop positions"] -->|"unclear commitment"| P["Challenger's estimate of resistance: p"]
    B["Challenger's beliefs about the defender"] -->|"misjudged resolve"| P
    S["Payoff from waiting: S"] -->|"unacceptable status quo"| T["Credibility threshold: p*"]
    W["Payoffs if unopposed or resisted: W and R"] --> T
    P --> C{"Is p below p*?"}
    T --> C
    C -->|"yes"| F["Act: deterrence fails"]
    C -->|"no"| H["Wait: deterrence holds"]
```

#### Three new ideas

| Concept | Plain meaning | Question to ask the dossier |
| --- | --- | --- |
| **Unclear commitment** | The defender's words or actions leave open whether it will fight for *this* place | What could the challenger actually see and hear from the defender? |
| **Misjudged resolve** | The challenger puts the defender's willingness to fight well below what it turns out to be | What did the challenger privately expect? |
| **Unacceptable status quo** | Waiting looks so bad that even a likely fight may be worth it | Would the challenger have acted while expecting resistance? |

These can occur together. An unclear commitment can *cause* misjudged resolve. A challenger can also misjudge a perfectly clear commitment, for example by believing the defender is too weak-willed to honor it.

**The invariant (what holds across cases):** diagnose a failure by finding which part of the challenger's comparison produced "act", using evidence about what the challenger believed at the time.

#### The separating rule

For each piece of evidence, ask: **"Would I expect this if explanation X were true? Would I expect it just as much if Y were true?"** Evidence expected equally under both cannot separate them. This is the same logic as updating on a warning sign.

### Worked → Faded Practice + Misconception Repair

#### Worked example: why did deterrence fail in Korea?

**Step 1. Build the dossier and label it.** *Why:* a later reader can then see where fact stops and reasoning starts.

| Item | Evidence | Label |
| --- | --- | --- |
| K1 | American troops left in summer 1949 [americanradioworks.publicradio.org](https://americanradioworks.publicradio.org/features/korea/c3.html) | Observed |
| K2 | Acheson's description of the US defensive perimeter in Asia did not include South Korea [cfr](https://www.cfr.org/blog/did-dean-acheson-unintentionally-encourage-start-korean-war) | Observed |
| K3 | Kim was pressing Stalin and China's leader Mao to support a southern invasion in 1949 [wilsoncenter](https://www.wilsoncenter.org/blog-post/china-north-korea-and-origins-korean-war) | Observed |
| K4 | In April 1950 Stalin indicated to Kim that the United States was unlikely to intervene [wilsoncenter](https://www.wilsoncenter.org/node/15227) | Observed (that he said it) |
| K5 | One historian, James Matray, found no mention of Acheson's speech in Soviet documents [utimes.pitt.edu](https://www.utimes.pitt.edu/archives/?p=3016) | Observed (his finding) |
| K6 | The speech caused the invasion | **Assumed** until tested |

**Step 2. Write what each explanation predicts before scoring.** *Why:* otherwise any fact can be made to "fit" afterward.

- **Unclear commitment:** American words and troop positions were open to a "we will not fight" reading, and the attackers used them.
- **Misjudged resolve:** the attackers privately expected no effective American response.
- **Unacceptable status quo:** the attackers would have gone ahead even expecting that response.

**Step 3. Score the evidence.**

| Item | Unclear commitment | Misjudged resolve | Unacceptable status quo |
| --- | --- | --- | --- |
| K1 troops leave | For | For | Neither |
| K2 speech | For | Neither, by itself | Neither |
| K3 Kim presses in 1949 | Neither | Neither | For |
| K4 Stalin's expectation | Neither, by itself | **Strongly for** | Against, for Stalin |
| K5 speech not mentioned | Against *the speech* as the cause | Neither | Neither |

*Why K2 and K4 differ:* K2 shows what the defender said. K4 shows what the challenger's side expected. A public speech alone cannot tell you what anyone concluded from it.

**Step 4. Judge each actor separately.** *Why:* two leaders can make different calculations.

- **Kim:** the divided peninsula was a status quo he badly wanted to change. That explains his *wish* to attack.
- **Stalin:** his approval was needed, and an expectation of American restraint helps explain why it came. A grievance already present in 1949 cannot alone explain a change in 1950.
- **Judgment:** misjudged resolve has strong support. Unclear commitment is a plausible contributor. That the *speech itself* tipped the decision is unproven. **[Inference]** The troop withdrawal and the wider American posture probably mattered more than any one sentence.

Stalin also gave other reasons why the situation had changed, including the Communist victory in China and the Soviet atomic bomb, so American statements were not the only input to $p$.

**Step 5. State what would change the judgment.** At least one historian argues that Stalin approved the attack because he wanted the United States drawn into a limited war in Asia. To separate that from misjudged resolve, look for private records from *before* June 1950. If they show Stalin expecting American entry and welcoming it, misjudged resolve fails for him. If they show planning built around a quick victory before Americans could arrive, it gains support. One scholar of the Soviet archives, Kathryn Weathersby, describes the logic that a war over within a week might leave the Americans unable to get there in time. [wilsoncenter](https://www.wilsoncenter.org/node/15227)[americanradioworks.publicradio.org](https://americanradioworks.publicradio.org/features/korea/c3.html)

#### Faded example: the Falklands, 1982

Argentina claimed these British-run islands, which it calls the Malvinas. In 1982 it was ruled by a **junta** (a governing committee of military officers) facing economic trouble and public protest.

| Item | Evidence |
| --- | --- |
| F1 | The junta resolved that the islands would be recovered by one means or another before January 1983, the 150th anniversary of British rule [perlego](https://www.perlego.com/it/book/2445059/argentine-fight-for-the-falklands-pdf) |
| F2 | Britain had announced it would withdraw HMS *Endurance*, its patrol ship in the area, though the ship was in fact still on station at the invasion [archive.margaretthatcher.org](https://archive.margaretthatcher.org/doc03/830120%202%20%282-11-9-30%20A%20Part%204%20f39%29.pdf) |
| F3 | The islands' **garrison** (troops posted to hold a place) was 68 marines, plus eleven naval survey staff and some local volunteers [Wikipedia](https://www.wikipedia.org/wiki/Falkland_war) |
| F4 | Argentina's original plan was a quick occupation, then withdrawal leaving only a small garrison, on the assumption Britain would not respond militarily [warhistoryonline](https://www.warhistoryonline.com/instant-articles/argentinian-side-falklands.html) |
| F5 | Argentina invaded on 2 April; Britain sent a naval force and retook the islands by 14 June |

> [!question] Your turn
>
> 1. Which single item best separates **misjudged resolve** from **unacceptable status quo**, and why?
> 2. What role do F2 and F3 play?
> 3. Name one further record that would change your judgment.

> [!check]- Answer & Why  
> **1. F4.** A plan to bring most troops home makes sense if no fight is expected. A leader expecting a British assault would more likely plan to reinforce and dig in. F1 explains pressure and timing, but a deadline alone does not show the junta would have accepted a war to meet it.
>
> **2.** F2 and F3 point to **unclear commitment**: Britain's claim was stated, but its small forces and planned cut could suggest it would not fight for the islands. **[Inference]** This probably fed the junta's low $p$. F2 and F3 do not by themselves show what the junta concluded.
>
> **3.** A pre-invasion record showing that junta leaders expected a British task force and chose to invade anyway. That would shift weight from misjudged resolve to unacceptable status quo.
>
> **Judgment:** misjudged resolve is central, unclear commitment plausibly contributed to it, and domestic pressure and the deadline explain why the junta wanted action soon.
>
> **A separate intelligence question:** should Britain have seen it coming? The official Franks review (1983) concluded that the invasion could not have been foreseen, citing how late the junta decided. Critics disputed the review. "Why did deterrence fail?" and "Could the defender have had warning?" need different evidence. [api.parliament.uk](https://api.parliament.uk/historic-hansard/lords/1983/jan/18/the-franks-report)

#### Misconception repair

**Misconception 1: "A failed deterrent shows the attacker was irrational."**

Use made-up payoffs: $W = 10$, $R = -20$, and a believed chance of resistance $p = 0.5$. The expected value of acting is:

$$
0.5(-20) + 0.5(10) = -5
$$

| Payoff from waiting | Credibility threshold | Choice at $p = 0.5$ |
| --- | --- | --- |
| $S = 0$ | $10/30 \approx 0.33$ | Wait, because $0 > -5$ |
| $S = -12$ | $22/30 \approx 0.73$ | Act, because $-5 > -12$ |

The same challenger, with the same estimate, chooses differently because waiting got worse. A challenger can also respond sensibly to a **mistaken** estimate. Irrationality is a further claim that needs its own evidence.

**Misconception 2: "Military superiority guarantees deterrence."**

Superiority describes capability. The challenger also asks whether that capability will be used, over this place, in time. The United States in 1950 and Britain in 1982 were stronger than their attackers, and both were attacked. Strength far from the scene may allow punishment or retaking later while offering little **denial** (the ability to stop the attack from succeeding).

#### What international law and the UN could do

The UN Charter already banned this kind of attack, but no higher enforcer stood ready to make states obey (**anarchy**).

- **Korea:** the Security Council backed a US-led military response. It could do so partly because the Soviet Union was boycotting meetings and so was not there to **veto** (block a resolution with its single "no"). The troops came from member states.
- **Falklands:** Resolution 502 demanded Argentine withdrawal. The demand did not remove the troops; British military action did.

Law and institutions can shape who supports whom and what counts as justified. What they could *do* here depended on the choices and power of member states.

### Exit Check (Production & Transfer)

> [!question] A new crisis (invented)  
> Marra holds a river island that Vesk claims. Marra's army is five times Vesk's. Marra's defence minister recently promised to "protect the mainland" and did not mention the island. Marra then withdrew its patrol boat.
>
> Vesk's government expects to be overthrown within months if nothing changes. Its payoffs are $W = 8$, $R = -10$, $S = -12$. A captured pre-attack order, issued by Vesk's leader, says Marra "will certainly fight for it" and tells troops to fortify the island and stock 90 days of supplies. Vesk attacks.
>
> 1. Explain causally why this attack need not be irrational, despite Marra's larger army.
> 2. Which explanation does the dossier favor, and which does it weaken?
> 3. Would a clearer statement about the island have stopped Vesk? What would have to change?
> 4. Name evidence that would overturn your diagnosis.

> [!check]- Answer & Why  
> **1.** Waiting ($-12$) is worse for Vesk than fighting and being resisted ($-10$). So acting beats waiting even if resistance is certain. Marra's larger army can make resistance costly, but not costly enough here to make Vesk prefer waiting.
>
> **2.** It favors **unacceptable status quo**. The order expects a fight, which weakens **misjudged resolve**. The minister's statement was unclear, but Vesk did not rely on that unclearness, so **unclear commitment** is a poor account of *this* decision.
>
> **3.** No, not under these payoffs:
>
> $$
> p^* = \frac{8 - (-12)}{8 - (-10)} = \frac{20}{18} \approx 1.11
> $$
>
> A probability cannot exceed $1$, so no amount of believability is enough. Deterrence needs resistance to be worse than waiting ($R$ below $-12$), or waiting to become more bearable ($S$ above $-10$, at which point certain resistance would deter).
>
> **4.** Examples: proof that the order was forged, or records showing leaders privately expected no fight and wrote the order only as a worst-case staff plan. An order to bring most troops home within 48 hours would also point back toward misjudged resolve.

### Retention Anchors

**Core primitives**

- **Unclear commitment:** the defender leaves open whether it will fight for this thing.
- **Misjudged resolve:** the challenger underrates the defender's willingness to fight.
- **Unacceptable status quo:** waiting is bad enough to make a risky act attractive.

**Causal edges**

- Unclear commitment → can lower $p$ → acting looks safer.
- Worse status quo → lower $S$ → higher $p^*$ → deterrence gets harder.
- Greater strength → deters only as far as it changes what the challenger expects and values.

**Diagnosis routine**

1. Label the evidence: observed, inferred, assumed.
2. Write what each rival explanation predicts.
3. Find evidence expected under one and not another.
4. Judge each decision-maker separately.
5. State what would change your mind.

**Boundary conditions**

- Explanations can combine; do not force a single winner.
- If $S < R$, making resistance more believable cannot deter.
- What a defender said does not show what a challenger heard or believed.
- The payoffs here are teaching numbers, not measurements of historical leaders.

**Sources:**

- [Wilson Center: Did Stalin Lure the United States into the Korean War?](https://www.wilsoncenter.org/node/15227)
- [Wilson Center: China, North Korea, and the Origins of the Korean War](https://www.wilsoncenter.org/blog-post/china-north-korea-and-origins-korean-war)
- [CFR: Did Dean Acheson Unintentionally Encourage the Start of the Korean War?](https://www.cfr.org/blog/did-dean-acheson-unintentionally-encourage-start-korean-war)
- [University Times, Pittsburgh: Matray's research on the Acheson speech](https://www.utimes.pitt.edu/archives/?p=3016)
- [American RadioWorks: Weathersby interview](https://americanradioworks.publicradio.org/features/korea/c3.html)
- [The Year of the Malvinas (Freedman and Gamba-Stonehouse chapter)](https://www.perlego.com/it/book/2445059/argentine-fight-for-the-falklands-pdf)
- [Margaret Thatcher Foundation: Commons statement on the Franks Report](https://archive.margaretthatcher.org/doc03/830120%202%20%282-11-9-30%20A%20Part%204%20f39%29.pdf)
- [Hansard, 18 January 1983: The Franks Report](https://api.parliament.uk/historic-hansard/lords/1983/jan/18/the-franks-report)
- [War History Online: The Argentinian side of the Falklands War](https://www.warhistoryonline.com/instant-articles/argentinian-side-falklands.html)
- [Wikipedia: Falklands War](https://www.wikipedia.org/wiki/Falkland_war)
