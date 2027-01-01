# Course Blueprint: Applied Ethics & Institutional Moral Reasoning

- **Expertise Level:** `novice`
- **Learning Goal:** Given an unseen technology, bioethics, governance, or business dilemma, diagnose the competing moral frameworks, hidden value trade-offs, and institutional-incentive tensions unaided.
- **Assumed Prerequisites:** reading comprehension of short narrative cases in plain English, basic arithmetic (addition, subtraction, multiplication, division), everyday experience of fairness, promises, and trust, everyday familiarity with schools, workplaces, and hospitals
- **Detected Pre-Training Gaps:** Separating factual claims from value claims, Argument structure (premises, conclusion, unstated premise), with no formal logic assumed, Mapping a case into decision-makers, options (including inaction), and affected parties, Chance as counts and expected totals, with no probability formalism assumed, Institutional vocabulary: role, rule, incentive, accountability

## Learner Baseline

Target Expertise Level: novice
Do NOT Assume (teach from scratch if needed): Any domain's foundations or prerequisites — teach and reinforce fundamentals explicitly from first principles in every topic, Syntax-level code recall — require the learner to produce code in the course rather than supplying it for them, Manual derivation of formulas — derive every formula in-place instead of skipping to the result, Algebraic manipulation beyond rearranging a single equation, Calculus as an active tool (limits, derivatives, integrals), Probability and statistics formalism (distributions, estimators, hypothesis tests), Formal proof technique and abstraction hierarchies, Tutorial-style step-following that never requires unaided production

## Prerequisite Flow

```mermaid
flowchart TD
    ch00_it01["ch00.it01: What Is vs. What Ought to Be"]
    ch00_it02["ch00.it02: Rebuilding Arguments and Finding the Missing Premise"]
    ch00_it01 --> ch00_it02
    ch00_it03["ch00.it03: Mapping a Case: Who Decides, What Options, Who Is Affected"]
    ch00_it01 --> ch00_it03
    ch00_it04["ch00.it04: Counting Chances: From Frequencies to Expected Totals"]
    ch00_it05["ch00.it05: How Organizations Steer People"]
    ch00_it03 --> ch00_it05
    ch01_it01["ch01.it01: One Ventilator, Two Patients"]
    ch00_it03 --> ch01_it01
    ch00_it04 --> ch01_it01
    ch01_it02["ch01.it02: Same Facts, Different Verdicts"]
    ch00_it02 --> ch01_it02
    ch01_it01 --> ch01_it02
    ch01_it03["ch01.it03: Change One Detail"]
    ch01_it02 --> ch01_it03
    ch01_it04["ch01.it04: Stress-Testing Triage Rules"]
    ch00_it04 --> ch01_it04
    ch01_it03 --> ch01_it04
    ch01_it05["ch01.it05: Taking It Away vs. Never Giving It"]
    ch01_it04 --> ch01_it05
    ch02_it01["ch02.it01: Same Camera, Two Residents"]
    ch00_it03 --> ch02_it01
    ch01_it02 --> ch02_it01
    ch02_it02["ch02.it02: The Flagging System: Who Pays for Its Errors?"]
    ch00_it04 --> ch02_it02
    ch02_it01 --> ch02_it02
    ch02_it03["ch02.it03: The Dial Is a Moral Choice"]
    ch00_it01 --> ch02_it03
    ch01_it01 --> ch02_it03
    ch02_it02 --> ch02_it03
    ch02_it04["ch02.it04: Today's Safeguard, Tomorrow's Tool"]
    ch00_it05 --> ch02_it04
    ch02_it03 --> ch02_it04
    ch03_it01["ch03.it01: The Buried Test Result"]
    ch00_it05 --> ch03_it01
    ch01_it05 --> ch03_it01
    ch03_it02["ch03.it02: When the Rulebook Argues With Itself"]
    ch01_it04 --> ch03_it02
    ch03_it01 --> ch03_it02
    ch03_it03["ch03.it03: Raising the Alarm Responsibly"]
    ch00_it01 --> ch03_it03
    ch02_it02 --> ch03_it03
    ch03_it02 --> ch03_it03
    ch03_it04["ch03.it04: Why Decent Colleagues Stay Quiet"]
    ch00_it05 --> ch03_it04
    ch03_it01 --> ch03_it04
    ch04_it01["ch04.it01: A Warning That Must Outlast Our Language"]
    ch00_it03 --> ch04_it01
    ch02_it04 --> ch04_it01
    ch04_it02["ch04.it02: Discounting the Future, One Year at a Time"]
    ch02_it03 --> ch04_it02
    ch04_it01 --> ch04_it02
    ch04_it03["ch04.it03: Unlikely but Unrecoverable"]
    ch00_it04 --> ch04_it03
    ch02_it04 --> ch04_it03
    ch04_it01 --> ch04_it03
    ch04_it04["ch04.it04: Can You Wrong Someone Who Would Otherwise Never Exist?"]
    ch01_it03 --> ch04_it04
    ch01_it05 --> ch04_it04
    ch04_it01 --> ch04_it04
    ch05_it01["ch05.it01: Four Cases, a Few Families of Reasons"]
    ch01_it05 --> ch05_it01
    ch02_it04 --> ch05_it01
    ch03_it03 --> ch05_it01
    ch04_it03 --> ch05_it01
    ch05_it02["ch05.it02: Judging by Results"]
    ch00_it04 --> ch05_it02
    ch01_it04 --> ch05_it02
    ch04_it04 --> ch05_it02
    ch05_it01 --> ch05_it02
    ch05_it03["ch05.it03: Where Adding Up Goes Wrong"]
    ch01_it05 --> ch05_it03
    ch05_it02 --> ch05_it03
    ch05_it04["ch05.it04: Duties, Rights and Respect for Persons"]
    ch02_it01 --> ch05_it04
    ch05_it03 --> ch05_it04
    ch05_it05["ch05.it05: When Duties Collide"]
    ch03_it02 --> ch05_it05
    ch05_it04 --> ch05_it05
    ch06_it01["ch06.it01: What Would a Person of Good Character Do?"]
    ch03_it04 --> ch06_it01
    ch05_it05 --> ch06_it01
    ch06_it02["ch06.it02: Relationships, Dependency and Care"]
    ch02_it01 --> ch06_it02
    ch06_it01 --> ch06_it02
    ch06_it03["ch06.it03: Choosing Without Knowing Who You Will Be"]
    ch01_it04 --> ch06_it03
    ch04_it01 --> ch06_it03
    ch05_it04 --> ch06_it03
    ch06_it04["ch06.it04: Surfacing the Hidden Trade-off"]
    ch02_it03 --> ch06_it04
    ch04_it02 --> ch06_it04
    ch05_it02 --> ch06_it04
    ch06_it03 --> ch06_it04
    ch06_it05["ch06.it05: Judging When the Lenses Disagree"]
    ch01_it03 --> ch06_it05
    ch06_it02 --> ch06_it05
    ch06_it04 --> ch06_it05
    ch07_it01["ch07.it01: The Hospital That Hit Every Target"]
    ch00_it05 --> ch07_it01
    ch02_it03 --> ch07_it01
    ch07_it02["ch07.it02: Acting on Someone Else's Behalf"]
    ch07_it01 --> ch07_it02
    ch07_it03["ch07.it03: Races Nobody Wants"]
    ch04_it01 --> ch07_it03
    ch07_it01 --> ch07_it03
    ch07_it04["ch07.it04: Many Hands, No Villain"]
    ch03_it04 --> ch07_it04
    ch07_it02 --> ch07_it04
    ch07_it05["ch07.it05: Drift: How the Unacceptable Becomes Routine"]
    ch07_it04 --> ch07_it05
    ch07_it06["ch07.it06: Safeguards That Survive Incentives"]
    ch03_it03 --> ch07_it06
    ch07_it03 --> ch07_it06
    ch07_it05 --> ch07_it06
    ch08_it01["ch08.it01: Building Your Diagnostic Routine"]
    ch06_it05 --> ch08_it01
    ch07_it06 --> ch08_it01
    ch08_it02["ch08.it02: Cold Case: Technology"]
    ch08_it01 --> ch08_it02
    ch08_it03["ch08.it03: Cold Case: Bioethics"]
    ch08_it01 --> ch08_it03
    ch08_it04["ch08.it04: Cold Case: Governance"]
    ch08_it01 --> ch08_it04
    ch08_it05["ch08.it05: Cold Case: Business"]
    ch08_it01 --> ch08_it05
    ch08_it06["ch08.it06: Capstone: Diagnose, Defend and Audit Yourself"]
    ch08_it02 --> ch08_it06
    ch08_it03 --> ch08_it06
    ch08_it04 --> ch08_it06
    ch08_it05 --> ch08_it06
```

## Chapter 0: Thinking Tools From Zero *(Pre-Training)*

Build the five tools every later case depends on: separating 'is' from 'ought', rebuilding arguments, mapping situations, counting chances, and reading how organizations steer people.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch00.it01` | What Is vs. What Ought to Be | `conceptual` | factual claim, value claim, loaded word that bundles fact and value | reading comprehension of short narrative cases in plain English, everyday experience of fairness, promises, and trust | Value claims are only personal taste, so reasons cannot bear on them.; Words like 'safe' or 'efficient' simply report neutral facts. | - |
| `ch00.it02` | Rebuilding Arguments and Finding the Missing Premise | `procedural` | premise and conclusion, unstated premise, charitable reconstruction | ch00.it01 | Enough true facts will deliver a moral conclusion by themselves. | - |
| `ch00.it03` | Mapping a Case: Who Decides, What Options, Who Is Affected | `procedural` | decision-maker, option set, including doing nothing, stakeholder, including the absent and voiceless | ch00.it01, everyday familiarity with schools, workplaces, and hospitals | Doing nothing is not a choice and carries no responsibility.; Only the people named in the story have a stake. | - |
| `ch00.it04` | Counting Chances: From Frequencies to Expected Totals | `procedural` | chance as a count out of 100 or 1,000, expected total, worst-case outcome | basic arithmetic (addition, subtraction, multiplication, division) | The expected total is what will actually happen this time.; Only the most likely outcome matters. | - |
| `ch00.it05` | How Organizations Steer People | `conceptual` | role, rule, incentive, accountability | ch00.it03, everyday familiarity with schools, workplaces, and hospitals | Incentives mean money only.; An organization behaves just as its members' private intentions would suggest. | - |

## Chapter 1: The Last Ventilator: Disagreement That Facts Cannot End

A triage case shows that careful, fully informed people can still disagree, because each option sacrifices something that matters.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch01.it01` | One Ventilator, Two Patients | `mixed` | moral dilemma, value trade-off, moral remainder | ch00.it03, ch00.it04 | A skilled enough decision-maker can always find an option with no moral cost. | `scene`: A calm, non-graphic intensive-care bay with one free ventilator between two occupied beds, each with a chart showing age, survival odds and arrival time, and a clinician who must choose. |
| `ch01.it02` | Same Facts, Different Verdicts | `conceptual` | factual disagreement, value disagreement, stipulation test | ch00.it02, ch01.it01 | Ethical disagreements are merely factual errors: with the same information everyone would agree.; If facts cannot settle a dispute, every answer is as good as any other. | `comparison`: Two clinicians side by side holding identical patient sheets, each choosing a different patient, each with a one-line reason. |
| `ch01.it03` | Change One Detail | `procedural` | controlled case variation, morally relevant versus arbitrary feature, intuition as testable evidence | ch01.it02 | Every difference between two people is a legitimate reason to treat them differently.; A gut reaction is either the final answer or worthless. | - |
| `ch01.it04` | Stress-Testing Triage Rules | `mixed` | maximizing rule (most lives or life-years), priority to the worst off, equal chance (queue or lottery), counterexample | ch00.it04, ch01.it03 | Once a clear rule is written down, it resolves the value conflict and no judgment is needed.; Counting life-years is a purely medical measure with no value choice inside it. | - |
| `ch01.it05` | Taking It Away vs. Never Giving It | `conceptual` | doing versus allowing harm, a person's claim on a resource | ch01.it04 | We are responsible only for what we actively do, never for what we let happen. | - |

## Chapter 2: The Watching City: AI and Surveillance Trade-offs

Surveillance cases expose value choices buried in technical systems: whose errors count, who is watched, and what the system can later become.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch02.it01` | Same Camera, Two Residents | `conceptual` | privacy as appropriate information flow, autonomy, meaningful consent, chilling effect | ch00.it03, ch01.it02 | If you have nothing to hide, surveillance costs you nothing.; Walking into a public street or clicking 'agree' settles consent. | `comparison`: One street camera seen from two lives: a shopkeeper locking up at night who feels protected, and a resident who changes route to avoid being recorded entering a clinic. |
| `ch02.it02` | The Flagging System: Who Pays for Its Errors? | `procedural` | false alarm, missed case, base rate, error burden | ch00.it04, ch02.it01 | A '99% accurate' system is right 99% of the time when it flags someone.; Applying one rule to everyone guarantees equal burdens. | - |
| `ch02.it03` | The Dial Is a Moral Choice | `conceptual` | decision threshold, proxy measure, default setting | ch00.it01, ch01.it01, ch02.it02 | A threshold has one technically correct setting that engineers can find without value judgments. | - |
| `ch02.it04` | Today's Safeguard, Tomorrow's Tool | `conceptual` | function creep, reversibility, power asymmetry | ch00.it05, ch02.it03 | A system launched with good intentions will only ever serve those intentions.; A written usage rule is enough to prevent misuse. | - |

## Chapter 3: Loyalty or Voice: The Whistleblowing Dilemma

A hidden safety risk sets loyalty, honesty and harm prevention against one another, and shows that no rulebook does the choosing.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch03.it01` | The Buried Test Result | `mixed` | role obligation, loyalty to people versus loyalty to purpose, complicity | ch00.it05, ch01.it05 | Loyalty always means shielding your team from outsiders.; If you did not cause a problem, staying silent carries no responsibility. | `scene`: An engineer alone after hours holding a failed test report, a team photo on the desk, and finished products being loaded for shipment beyond the window. |
| `ch03.it02` | When the Rulebook Argues With Itself | `conceptual` | rule conflict, rule gap, legal versus ethical | ch01.it04, ch03.it01 | Rules alone resolve value conflicts if the rulebook is thorough enough.; If something is permitted, no ethical question remains. | - |
| `ch03.it03` | Raising the Alarm Responsibly | `procedural` | threshold of evidence, escalation ladder, proportionality | ch00.it01, ch02.it02, ch03.it02 | The only choices are total silence or going public.; Sincere conviction is enough to justify a public accusation. | - |
| `ch03.it04` | Why Decent Colleagues Stay Quiet | `conceptual` | retaliation risk, diffusion of responsibility, motivated reasoning | ch00.it05, ch03.it01 | People stay silent mainly because they are bad or indifferent.; If many people know about a problem, someone is sure to report it. | - |

## Chapter 4: Risks We Hand Down: Intergenerational Dilemmas

Long-lived risks force choices that bind people who cannot consent, vote or object, often under odds nobody knows.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch04.it01` | A Warning That Must Outlast Our Language | `conceptual` | future stakeholder, benefits now, risks later, representing those who cannot speak | ch00.it03, ch02.it04 | People who do not yet exist have nothing at stake in today's decisions. | `annotated_object`: A cross-section of a deep waste repository with a weathered surface marker, rock layers and sealed canisters, annotated with who benefits now and who might dig there millennia later. |
| `ch04.it02` | Discounting the Future, One Year at a Time | `procedural` | discount rate, present value, pure time preference | basic arithmetic (addition, subtraction, multiplication, division), ch02.it03, ch04.it01 | The discount rate is a neutral financial fact.; Discounting future money and discounting future lives are obviously the same thing. | - |
| `ch04.it03` | Unlikely but Unrecoverable | `conceptual` | rare catastrophic risk, deep uncertainty (odds unknown), precautionary reasoning | ch00.it04, ch02.it04, ch04.it01 | No proof of harm means it is safe to proceed.; Holding back is automatically the risk-free option. | - |
| `ch04.it04` | Can You Wrong Someone Who Would Otherwise Never Exist? | `conceptual` | non-identity problem, harm as being made worse off, impersonal value | ch01.it03, ch01.it05, ch04.it01 | A reckless long-range policy obviously makes the particular people later born under it worse off. | - |

## Chapter 5: Naming the Traditions I: Results and Duties

The reasons you already produced cluster into families, and the first two named traditions judge by what happens and by what may not be done to anyone.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch05.it01` | Four Cases, a Few Families of Reasons | `procedural` | family of reasons, moral framework, blind spot of a framework | ch01.it05, ch02.it04, ch03.it03, ch04.it03 | Each person or case belongs to exactly one framework.; Ethical reasoning means picking a favorite theory first and applying it mechanically. | `concept_diagram`: A map on which short reasons from the four cases settle into neighboring, partly overlapping regions: results, duties and claims, character and care, and fair terms. |
| `ch05.it02` | Judging by Results | `conceptual` | consequentialism, utilitarianism, act versus rule forms | ch00.it04, ch01.it04, ch04.it04, ch05.it01 | Utilitarianism means whatever pleases the majority or saves the most money. | - |
| `ch05.it03` | Where Adding Up Goes Wrong | `conceptual` | sacrifice objection, separateness of persons, demandingness | ch01.it05, ch05.it02 | One shocking counterexample refutes a framework outright. | - |
| `ch05.it04` | Duties, Rights and Respect for Persons | `conceptual` | deontology, right as a constraint, never merely as a means, universalizability | ch02.it01, ch05.it03 | Duty-based ethics means obeying whatever rules an authority issues.; Treating no one merely as a means rules out ever benefiting from another person's work. | `comparison`: Side-by-side schematic, injury-free trolley layouts: a lever that diverts the trolley toward one person, and a footbridge from which one person's body would be used to stop it. |
| `ch05.it05` | When Duties Collide | `mixed` | prima facie duty, threshold at which a constraint yields | ch03.it02, ch05.it04 | A genuine duty or right can never be outweighed.; Adding more rules removes the need to weigh them. | - |

## Chapter 6: Naming the Traditions II: Character, Care and Fair Terms

Three further lenses, followed by disciplined methods for reaching a defensible judgment when lenses disagree.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch06.it01` | What Would a Person of Good Character Do? | `conceptual` | virtue ethics, practical wisdom, virtue as a mean between vices | ch03.it04, ch05.it05 | Virtue just means meaning well or being nice.; With no formula, virtue ethics gives no guidance. | - |
| `ch06.it02` | Relationships, Dependency and Care | `conceptual` | care ethics, dependency and vulnerability, partiality, paternalism | ch02.it01, ch06.it01 | Favoring those close to you is always a bias to eliminate.; Care ethics applies only to family and private life. | - |
| `ch06.it03` | Choosing Without Knowing Who You Will Be | `conceptual` | contractualism, veil of ignorance, reasonable rejection, procedural fairness | ch01.it04, ch04.it01, ch05.it04 | Fair agreement is whatever a majority would vote for.; Behind the veil, people bargain for their own actual interests. | `metaphor_illustration`: A chooser behind a frosted curtain writing rules for a hospital ward and a watched street, unable to see which of the positions on the other side will be theirs. |
| `ch06.it04` | Surfacing the Hidden Trade-off | `procedural` | incommensurable values, framing effect, unmeasured cost | ch02.it03, ch04.it02, ch05.it02, ch06.it03 | What cannot be measured does not count.; Converting every value into one number removes the disagreement. | - |
| `ch06.it05` | Judging When the Lenses Disagree | `procedural` | crux (the exact point of divergence), reflective equilibrium, moral uncertainty | ch01.it03, ch06.it02, ch06.it04 | If frameworks disagree, reasoning has failed and any choice will do.; The method is to apply every framework and take a majority vote. | - |

## Chapter 7: Institutions: Systemic Harm Without Villains

Targets, delegation, competition, divided labor and slow drift can produce serious harm through sincere people, so good intentions are no safeguard.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch07.it01` | The Hospital That Hit Every Target | `conceptual` | misaligned incentive, Goodhart's law, metric gaming | ch00.it05, ch02.it03 | Good intentions insulate an institution from systemic harm.; Only dishonest people game a measure. | `comparison`: Left: a performance dashboard with every waiting-time target green. Right: the same hospital's entrance, with patients held in ambulances so the admission clock has not started. |
| `ch07.it02` | Acting on Someone Else's Behalf | `conceptual` | principal–agent problem, information asymmetry, conflict of interest | ch07.it01 | A conflict of interest exists only once someone acts corruptly.; Disclosing a conflict removes its influence. | - |
| `ch07.it03` | Races Nobody Wants | `conceptual` | externality, collective action problem, race to the bottom | ch04.it01, ch07.it01 | If each organization behaves reasonably, the combined result will be reasonable.; A well-meaning organization can always hold its standards at no competitive cost. | - |
| `ch07.it04` | Many Hands, No Villain | `conceptual` | problem of many hands, structural harm, forward-looking responsibility | ch03.it04, ch07.it02 | Every serious harm has a villain.; If nobody is to blame, nobody is responsible for fixing it. | - |
| `ch07.it05` | Drift: How the Unacceptable Becomes Routine | `conceptual` | normalization of deviance, ethical fading, groupthink | ch07.it04 | Insiders at a failing institution always know they are choosing to do wrong.; A long record without disaster shows a practice is safe. | - |
| `ch07.it06` | Safeguards That Survive Incentives | `procedural` | independent check, contestability, protected dissent channel, safeguard cost | ch03.it03, ch07.it03, ch07.it05 | A values statement or ethics code fixes the underlying problem.; Creating an oversight committee guarantees oversight. | - |

## Chapter 8: Unaided Diagnosis of Unseen Dilemmas

Assemble a self-run diagnostic routine and use it cold on unfamiliar technology, bioethics, governance and business cases.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch08.it01` | Building Your Diagnostic Routine | `procedural` | diagnostic routine, conditional verdict (what would change my mind) | ch06.it05, ch07.it06 | A checklist completed in order guarantees a sound judgment. | - |
| `ch08.it02` | Cold Case: Technology | `mixed` | manipulation versus persuasion, engagement optimization | ch08.it01 | Continued voluntary use proves that a design respects its users. | - |
| `ch08.it03` | Cold Case: Bioethics | `mixed` | exploitation, undue inducement | ch08.it01 | Consent automatically settles whether an arrangement is fair. | - |
| `ch08.it04` | Cold Case: Governance | `mixed` | political legitimacy, emergency exception | ch08.it01 | Showing that a policy works settles whether it may be imposed. | - |
| `ch08.it05` | Cold Case: Business | `mixed` | duties to owners versus other stakeholders, replaceability argument | ch08.it01 | 'Someone else would do it anyway' automatically removes one's own responsibility. | - |
| `ch08.it06` | Capstone: Diagnose, Defend and Audit Yourself | `procedural` | deep structure versus surface features, disanalogy, favored-lens bias | ch08.it02, ch08.it03, ch08.it04, ch08.it05 | A case involving unfamiliar technology needs an entirely new ethics.; A confident one-lens answer shows better reasoning than a qualified one. | `scene`: An unlabeled warehouse floor as a fresh case: workers wearing rate trackers, a manager watching a ranked leaderboard, a delivery countdown overhead, and a worker skipping a safety step. |
