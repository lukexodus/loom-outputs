# Course Blueprint: Biblical Homiletics & Apologetics

- **Expertise Level:** `novice`
- **Learning Goal:** Construct an expository, text-driven sermon or teaching outline faithful to a passage's structure, and defend core Christian truth claims against philosophical, historical, and ethical objections with clarity and intellectual honesty — unaided.
- **Assumed Prerequisites:** Adult-level reading and writing in English, Access to a Bible in two English translations (print or free online)
- **Detected Pre-Training Gaps:** Finding passages and comparing translations, The Bible's storyline and how the two Testaments relate, Literary genre, Hermeneutics: authorial intent, context, and observe–interpret–apply, Doctrine of God and of Scripture, Christ, salvation, and theological triage, Sentence grammar: clauses, main verbs, and connector words, Hierarchical outlining, Argument structure: premises, conclusions, validity, and soundness, Common reasoning errors, Historical reasoning and degrees of confidence

## Learner Baseline

Target Expertise Level: novice
Do NOT Assume (teach from scratch if needed): Any domain's foundations or prerequisites — teach and reinforce fundamentals explicitly from first principles in every topic, Syntax-level code recall — require the learner to produce code in the course rather than supplying it for them, Manual derivation of formulas — derive every formula in-place instead of skipping to the result, Algebraic manipulation beyond rearranging a single equation, Calculus as an active tool (limits, derivatives, integrals), Probability and statistics formalism (distributions, estimators, hypothesis tests), Formal proof technique and abstraction hierarchies, Tutorial-style step-following that never requires unaided production

## Prerequisite Flow

```mermaid
flowchart TD
    ch00_it01["ch00.it01: Finding Your Way: Testaments, References, and Translations"]
    ch00_it02["ch00.it02: One Story: Creation, Fall, Redemption, New Creation"]
    ch00_it01 --> ch00_it02
    ch00_it03["ch00.it03: Genre: Why a Psalm Is Not Read Like a Letter"]
    ch00_it01 --> ch00_it03
    ch00_it04["ch00.it04: Meaning in Context: Observe, Interpret, Apply"]
    ch00_it02 --> ch00_it04
    ch00_it03 --> ch00_it04
    ch00_it05["ch00.it05: Who God Is and How God Speaks"]
    ch00_it02 --> ch00_it05
    ch00_it06["ch00.it06: Christ, Grace, and Theological Triage"]
    ch00_it04 --> ch00_it06
    ch00_it05 --> ch00_it06
    ch00_it07["ch00.it07: Sentences Have Skeletons: Clauses and Connectors"]
    ch00_it08["ch00.it08: Ranking Ideas: How an Outline Works"]
    ch00_it07 --> ch00_it08
    ch00_it09["ch00.it09: Anatomy of an Argument"]
    ch00_it07 --> ch00_it09
    ch00_it10["ch00.it10: Reasoning Traps"]
    ch00_it09 --> ch00_it10
    ch00_it11["ch00.it11: How Historians Weigh the Past"]
    ch00_it09 --> ch00_it11
    ch01_it01["ch01.it01: Two Outlines of One Passage: Text-Driven or Imposed?"]
    ch00_it04 --> ch01_it01
    ch00_it05 --> ch01_it01
    ch00_it08 --> ch01_it01
    ch01_it02["ch01.it02: Where the Passage Begins and Ends"]
    ch00_it07 --> ch01_it02
    ch01_it01 --> ch01_it02
    ch01_it03["ch01.it03: A Reason for the Hope: What Apologetics Can and Cannot Do"]
    ch01_it02 --> ch01_it03
    ch00_it06 --> ch01_it03
    ch00_it09 --> ch01_it03
    ch01_it04["ch01.it04: Diagnosing the Objection"]
    ch01_it03 --> ch01_it04
    ch00_it11 --> ch01_it04
    ch01_it05["ch01.it05: Steel-Manning: State It So the Objector Agrees"]
    ch01_it04 --> ch01_it05
    ch00_it09 --> ch01_it05
    ch00_it10 --> ch01_it05
    ch01_it06["ch01.it06: Calibrated Answers: Defense, Case, and 'I Don't Know Yet'"]
    ch01_it05 --> ch01_it06
    ch00_it11 --> ch01_it06
    ch02_it01["ch02.it01: Find the Load-Bearing Statement"]
    ch00_it07 --> ch02_it01
    ch00_it08 --> ch02_it01
    ch01_it02 --> ch02_it01
    ch02_it02["ch02.it02: Hinge Words: For, Therefore, So That, But"]
    ch02_it01 --> ch02_it02
    ch02_it03["ch02.it03: The Big Idea: Subject Plus Complement"]
    ch02_it02 --> ch02_it03
    ch01_it01 --> ch02_it03
    ch02_it04["ch02.it04: From Flow Diagram to Exegetical Outline"]
    ch02_it03 --> ch02_it04
    ch00_it08 --> ch02_it04
    ch02_it05["ch02.it05: 'Science Explains It Now': Layers of Explanation"]
    ch01_it05 --> ch02_it05
    ch00_it10 --> ch02_it05
    ch02_it06["ch02.it06: The Cosmological Argument and Its Critics"]
    ch02_it05 --> ch02_it06
    ch01_it06 --> ch02_it06
    ch00_it09 --> ch02_it06
    ch02_it07["ch02.it07: The Moral Argument and the Euthyphro Dilemma"]
    ch02_it06 --> ch02_it07
    ch00_it05 --> ch02_it07
    ch00_it10 --> ch02_it07
    ch03_it01["ch03.it01: Plot: Setting, Tension, Turn, Resolution"]
    ch00_it03 --> ch03_it01
    ch01_it02 --> ch03_it01
    ch03_it02["ch03.it02: What the Narrator Wants You to See"]
    ch03_it01 --> ch03_it02
    ch02_it03 --> ch03_it02
    ch00_it02 --> ch03_it02
    ch03_it03["ch03.it03: The Bridge: From Then to Now"]
    ch03_it02 --> ch03_it03
    ch02_it03 --> ch03_it03
    ch00_it04 --> ch03_it03
    ch03_it04["ch03.it04: 'The Text Has Been Changed': Copies and Variants"]
    ch00_it11 --> ch03_it04
    ch01_it05 --> ch03_it04
    ch01_it06 --> ch03_it04
    ch03_it05["ch03.it05: 'Constantine Chose the Books': Recognizing the Canon"]
    ch03_it04 --> ch03_it05
    ch03_it06["ch03.it06: 'Legends Written Too Late': Dates, Genre, and Witnesses"]
    ch03_it05 --> ch03_it06
    ch00_it11 --> ch03_it06
    ch03_it07["ch03.it07: 'The Gospels Contradict Each Other'"]
    ch03_it06 --> ch03_it07
    ch00_it09 --> ch03_it07
    ch04_it01["ch04.it01: Roads to Christ Without Shortcuts"]
    ch00_it02 --> ch04_it01
    ch03_it03 --> ch04_it01
    ch04_it02["ch04.it02: Grace Before Duty: Application That Grows from the Text"]
    ch04_it01 --> ch04_it02
    ch02_it02 --> ch04_it02
    ch00_it06 --> ch04_it02
    ch04_it03["ch04.it03: Building the Sermon Outline"]
    ch04_it02 --> ch04_it03
    ch02_it04 --> ch04_it03
    ch03_it03 --> ch04_it03
    ch04_it04["ch04.it04: 'Dead People Don't Rise': Miracles and Prior Assumptions"]
    ch01_it05 --> ch04_it04
    ch02_it05 --> ch04_it04
    ch02_it06 --> ch04_it04
    ch04_it05["ch04.it05: The Data: What Is Widely Granted and What Is Disputed"]
    ch04_it04 --> ch04_it05
    ch03_it06 --> ch04_it05
    ch04_it06["ch04.it06: Weighing Rival Explanations"]
    ch04_it05 --> ch04_it06
    ch00_it09 --> ch04_it06
    ch01_it06 --> ch04_it06
    ch05_it01["ch05.it01: Parallel Lines and Stanzas"]
    ch00_it03 --> ch05_it01
    ch02_it04 --> ch05_it01
    ch05_it02["ch05.it02: Image, Mood, and Movement"]
    ch05_it01 --> ch05_it02
    ch04_it03 --> ch05_it02
    ch05_it03["ch05.it03: Illustrations That Serve the Text"]
    ch05_it02 --> ch05_it03
    ch04_it03 --> ch05_it03
    ch05_it04["ch05.it04: The Logical Problem of Evil"]
    ch00_it05 --> ch05_it04
    ch00_it09 --> ch05_it04
    ch01_it05 --> ch05_it04
    ch02_it07 --> ch05_it04
    ch05_it05["ch05.it05: The Evidential Problem: Suffering That Seems Pointless"]
    ch05_it04 --> ch05_it05
    ch00_it11 --> ch05_it05
    ch05_it06["ch05.it06: 'Why Doesn't God Show Himself?'"]
    ch05_it05 --> ch05_it06
    ch01_it04 --> ch05_it06
    ch05_it07["ch05.it07: When the Question Is a Wound"]
    ch05_it06 --> ch05_it07
    ch05_it02 --> ch05_it07
    ch06_it01["ch06.it01: Reading Hard Old Testament Texts in Their Place"]
    ch00_it02 --> ch06_it01
    ch03_it02 --> ch06_it01
    ch04_it01 --> ch06_it01
    ch06_it02["ch06.it02: 'God Commanded Genocide': The Conquest Texts"]
    ch06_it01 --> ch06_it02
    ch01_it05 --> ch06_it02
    ch02_it07 --> ch06_it02
    ch06_it03["ch06.it03: 'The Bible Endorses Slavery'"]
    ch06_it01 --> ch06_it03
    ch00_it11 --> ch06_it03
    ch06_it04["ch06.it04: Judgment and Hell"]
    ch00_it05 --> ch06_it04
    ch00_it06 --> ch06_it04
    ch01_it05 --> ch06_it04
    ch02_it07 --> ch06_it04
    ch06_it05["ch06.it05: 'All Paths Lead to God': The Exclusivity of Christ"]
    ch06_it04 --> ch06_it05
    ch02_it02 --> ch06_it05
    ch00_it10 --> ch06_it05
    ch06_it06["ch06.it06: 'The Church Has Done Terrible Harm'"]
    ch01_it05 --> ch06_it06
    ch00_it10 --> ch06_it06
    ch00_it11 --> ch06_it06
    ch06_it07["ch06.it07: The Teaching Outline: Leading a Room Through a Hard Text"]
    ch06_it02 --> ch06_it07
    ch06_it03 --> ch06_it07
    ch04_it03 --> ch06_it07
    ch07_it01["ch07.it01: Openings and Endings"]
    ch04_it03 --> ch07_it01
    ch05_it03 --> ch07_it01
    ch07_it02["ch07.it02: Apologetics Inside the Sermon"]
    ch07_it01 --> ch07_it02
    ch01_it06 --> ch07_it02
    ch06_it05 --> ch07_it02
    ch07_it03["ch07.it03: The Self-Audit: Fidelity and Honesty"]
    ch07_it02 --> ch07_it03
    ch02_it04 --> ch07_it03
    ch07_it04["ch07.it04: The Cumulative Case"]
    ch02_it06 --> ch07_it04
    ch02_it07 --> ch07_it04
    ch04_it06 --> ch07_it04
    ch05_it05 --> ch07_it04
    ch07_it05["ch07.it05: The Open Floor: Answering Unseen Objections"]
    ch07_it04 --> ch07_it05
    ch01_it05 --> ch07_it05
    ch01_it06 --> ch07_it05
    ch06_it06 --> ch07_it05
    ch07_it06["ch07.it06: Capstone: Unseen Passage, Unseen Challenge"]
    ch07_it03 --> ch07_it06
    ch07_it05 --> ch07_it06
    ch06_it07 --> ch07_it06
    ch05_it02 --> ch07_it06
    ch03_it03 --> ch07_it06
```

## Chapter 0: Pre-Training: Tools for Reading, Believing, and Reasoning *(Pre-Training)*

Before preaching or defending anything, learn to find a text, read it in context, state what Christians claim, and test a line of reasoning.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch00.it01` | Finding Your Way: Testaments, References, and Translations | `factual` | Two Testaments as a library of books, Book–chapter–verse reference, Word-for-word vs. thought-for-thought translation | - | Chapter and verse numbers were written by the biblical authors.; The most word-for-word translation is always the most accurate. | - |
| `ch00.it02` | One Story: Creation, Fall, Redemption, New Creation | `conceptual` | Four-movement storyline, Covenant, Promise and fulfillment | ch00.it01 | The Old Testament is about law and an angry God, while the New Testament is about grace and a loving one. | - |
| `ch00.it03` | Genre: Why a Psalm Is Not Read Like a Letter | `conceptual` | Genre as a reading expectation, Narrative, Letter, Poetry | ch00.it01 | Taking the Bible seriously means reading every sentence in the same literal way. | - |
| `ch00.it04` | Meaning in Context: Observe, Interpret, Apply | `procedural` | Authorial intent, Literary and historical context, Observe–interpret–apply sequence | ch00.it02, ch00.it03 | A verse means whatever it means to me.; Application can come before interpretation. | - |
| `ch00.it05` | Who God Is and How God Speaks | `conceptual` | God's attributes (all-powerful, all-knowing, perfectly good), Trinity, Revelation and the authority of Scripture | ch00.it02 | The Trinity means three gods, or one person wearing three masks.; All-powerful means able to make a contradiction true. | - |
| `ch00.it06` | Christ, Grace, and Theological Triage | `mixed` | Incarnation, Atonement and resurrection, Salvation by grace through faith, Theological triage | ch00.it04, ch00.it05 | Defending Christianity means defending every position my own church holds. | - |
| `ch00.it07` | Sentences Have Skeletons: Clauses and Connectors | `procedural` | Subject and main verb, Independent vs. dependent clause, Connector words | - | Whatever comes first in a sentence is its main point.; The longest clause is the most important one. | - |
| `ch00.it08` | Ranking Ideas: How an Outline Works | `procedural` | Main idea, Supporting points, Subordination by indentation | ch00.it07 | An outline is just a list of topics in the order they appear. | - |
| `ch00.it09` | Anatomy of an Argument | `conceptual` | Premise, Conclusion, Validity, Soundness | ch00.it07 | A valid argument must have a true conclusion.; Defeating an argument proves its conclusion false. | - |
| `ch00.it10` | Reasoning Traps | `mixed` | Straw man, Genetic fallacy, Circular reasoning, False dilemma | ch00.it09 | When offered two options, one of them has to be right. | - |
| `ch00.it11` | How Historians Weigh the Past | `conceptual` | Source proximity, Independent attestation, Bias and motive, Degrees of confidence | ch00.it09 | Nothing counts as known unless it is proven with mathematical certainty.; A biased source is a worthless source. | - |

## Chapter 1: The Charter: Listening to the Text and to the Question

Starting from 1 Peter 3:13–17, both crafts begin with disciplined listening, first to the passage's shape and then to the objector's actual question.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch01.it01` | Two Outlines of One Passage: Text-Driven or Imposed? | `conceptual` | Expository preaching, Text-driven vs. imposed outline, Fidelity to substance, structure, and spirit | ch00.it04, ch00.it05, ch00.it08 | Quoting many verses makes a sermon biblical.; Expository preaching is a running commentary that needs no unifying idea. | `comparison`: One length of tent canvas pitched twice: over the passage's own poles, so its rises follow the text's movements, and over a borrowed ready-made frame that leaves parts sagging and parts cut off. |
| `ch01.it02` | Where the Passage Begins and Ends | `procedural` | Preaching unit, Boundary signals | ch00.it07, ch01.it01 | Section headings in my Bible are part of the biblical text.; A single memorable verse is a complete unit of thought. | - |
| `ch01.it03` | A Reason for the Hope: What Apologetics Can and Cannot Do | `conceptual` | Apologetics as reasoned defense, Manner as part of the task, Limits of argument | ch01.it02, ch00.it06, ch00.it09 | 1 Peter 3:15 is a free-standing call to debate, unrelated to suffering and fear.; The goal is to win the argument. | - |
| `ch01.it04` | Diagnosing the Objection | `mixed` | Philosophical, historical, and ethical objections, The question behind the question, Evidence matched to question type | ch01.it03, ch00.it11 | Every objection is a cover for avoiding God.; One strong argument answers every kind of doubt. | `metaphor_illustration`: An iceberg with the spoken objection above the waterline and, beneath it, several possible concerns (grief, a church injury, a real intellectual puzzle) that only a question can reveal. Sometimes there is little below. |
| `ch01.it05` | Steel-Manning: State It So the Objector Agrees | `procedural` | Steel-man restatement, Premise reconstruction, Objector-approval test | ch01.it04, ch00.it09, ch00.it10 | Stating an objection at full strength concedes it.; Steel-manning means rephrasing it into a question I already know how to answer. | - |
| `ch01.it06` | Calibrated Answers: Defense, Case, and 'I Don't Know Yet' | `conceptual` | Defense vs. positive case, Burden of proof, Calibrated confidence, Honest concession | ch01.it05, ch00.it11 | Answering an objection proves Christianity true.; Admitting uncertainty forfeits credibility. | - |

## Chapter 2: Letters: Trace the Argument, Then Test Arguments for God

Letters reason step by step, so mapping an apostle's logic builds the same skill needed to test arguments about God.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch02.it01` | Find the Load-Bearing Statement | `procedural` | Sentence-flow diagram, Main assertion, Dependence shown by indentation | ch00.it07, ch00.it08, ch01.it02 | A dependent clause is unimportant.; The first verse of a paragraph states its main point. | `metaphor_illustration`: A hanging mobile whose pieces are clauses from Ephesians 2: cut a support and everything under it falls, yet a low-hanging piece can still be the most precious thing on it. |
| `ch02.it02` | Hinge Words: For, Therefore, So That, But | `mixed` | Ground, Inference, Purpose or result, Contrast | ch02.it01 | Connectors are filler that can be skipped when summarizing.; Every English 'for' introduces a reason. | - |
| `ch02.it03` | The Big Idea: Subject Plus Complement | `procedural` | Subject (what the author is discussing), Complement (what the author says about it), Exegetical idea | ch02.it02, ch01.it01 | A one-word topic such as 'grace' is a main idea.; The most quotable verse is automatically the main idea. | - |
| `ch02.it04` | From Flow Diagram to Exegetical Outline | `procedural` | Exegetical outline, Points that mirror main assertions, Order and proportion check | ch02.it03, ch00.it08 | A good outline always has three points.; Neat alliteration shows the structure came from the text. | - |
| `ch02.it05` | 'Science Explains It Now': Layers of Explanation | `conceptual` | Mechanism vs. purpose explanation, God-of-the-gaps reasoning, Scientism | ch01.it05, ch00.it10 | Explaining how something happens rules out anyone intending it.; Whatever science cannot yet explain is evidence for God. | `annotated_object`: One boiling kettle carrying two separate annotation layers, one for flame, heat transfer, and steam and one for a person wanting tea, each complete on its own terms. |
| `ch02.it06` | The Cosmological Argument and Its Critics | `conceptual` | Kalam cosmological argument, Premise-by-premise testing, Scope of the conclusion | ch02.it05, ch01.it06, ch00.it09 | The argument's first premise says that everything has a cause.; The Big Bang proves the Christian God. | - |
| `ch02.it07` | The Moral Argument and the Euthyphro Dilemma | `conceptual` | Objective moral values and duties, Grounding vs. knowing morality, Euthyphro dilemma, God's nature as a third option | ch02.it06, ch00.it05, ch00.it10 | The argument claims unbelievers cannot behave well.; Moral disagreement shows there are no moral facts. | - |

## Chapter 3: Narrative: Follow the Plot, Test the Sources

Stories make their point through plot, and the Gospel stories also raise the question of whether they can be trusted.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch03.it01` | Plot: Setting, Tension, Turn, Resolution | `procedural` | Setting, Rising tension, Turning point, Resolution | ch00.it03, ch01.it02 | Every detail in a story hides a separate spiritual meaning. | - |
| `ch03.it02` | What the Narrator Wants You to See | `conceptual` | Narrator's cues (dialogue, repetition, comment), God-centered narrative point, Moralizing and allegorizing | ch03.it01, ch02.it03, ch00.it02 | The hero of a Bible story is mainly there for me to imitate.; Whatever a biblical character does, the Bible approves. | `comparison`: The same disciples in the same boat at two moments, terror at the waves and then a deeper awe on flat water, showing fear moving from the storm to the one who stilled it (Jesus need not be shown face-on). |
| `ch03.it03` | The Bridge: From Then to Now | `procedural` | Theological principle, Homiletical idea, Purpose statement | ch03.it02, ch02.it03, ch00.it04 | The sermon's idea may say something the passage does not, as long as it is memorable.; Every command given to a biblical figure is given to me. | - |
| `ch03.it04` | 'The Text Has Been Changed': Copies and Variants | `mixed` | Manuscripts and textual variants, Textual criticism, Transmission vs. truth | ch00.it11, ch01.it05, ch01.it06 | The text passed down a single chain like a game of telephone.; Having many manuscripts proves the events happened. | - |
| `ch03.it05` | 'Constantine Chose the Books': Recognizing the Canon | `factual` | Canon, Marks of recognition (apostolic link, consistent teaching, wide use), Gradual recognition and disputed books | ch03.it04 | A church council created the New Testament by vote in 325.; Every book was accepted everywhere as soon as it was written. | - |
| `ch03.it06` | 'Legends Written Too Late': Dates, Genre, and Witnesses | `mixed` | Gospels as ancient biography, Dating ranges and living memory, Eyewitness sources (Luke 1:1–4) | ch03.it05, ch00.it11 | An account written decades later must be legend.; An early date guarantees accuracy. | - |
| `ch03.it07` | 'The Gospels Contradict Each Other' | `procedural` | Difference vs. contradiction, Selection, compression, and paraphrase, Honest residual difficulty | ch03.it06, ch00.it09 | Any difference in detail is a contradiction.; Any harmonization, however strained, settles the matter. | `comparison`: Two witnesses on different street corners whose sketches of one incident differ without conflicting, beside a second pair whose claims cannot both be true. |

## Chapter 4: Resurrection: Preach It and Weigh It

The resurrection sits at the center of both the sermon and the historical case, so the outline and the argument are built side by side.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch04.it01` | Roads to Christ Without Shortcuts | `conceptual` | Redemptive-historical context, Warranted links (promise, pattern, theme, need), Forced allegory | ch00.it02, ch03.it03 | Any incidental object in a story can be read as a symbol of Christ.; Adding Jesus in the last sentence makes a sermon Christian. | `metaphor_illustration`: A village (the passage) and a city (Christ) joined by existing roads labeled promise, pattern, theme, and need, beside a bulldozed shortcut across fields labeled forced allegory. |
| `ch04.it02` | Grace Before Duty: Application That Grows from the Text | `conceptual` | Fallen condition focus, Indicative and imperative, Concrete application | ch04.it01, ch02.it02, ch00.it06 | Application means giving people more to do.; 'Trust God more' is specific enough. | - |
| `ch04.it03` | Building the Sermon Outline | `procedural` | Sermon points as full sentences, Transitions, Explain-then-apply development | ch04.it02, ch02.it04, ch03.it03 | One-word labels make adequate sermon points.; The sermon outline must copy the exegetical outline word for word. | - |
| `ch04.it04` | 'Dead People Don't Rise': Miracles and Prior Assumptions | `conceptual` | Miracle, Hume's argument from uniform experience, Background assumptions about God | ch01.it05, ch02.it05, ch02.it06 | Science has proven miracles impossible.; Hume can be dismissed in one line. | - |
| `ch04.it05` | The Data: What Is Widely Granted and What Is Disputed | `factual` | Early tradition in 1 Corinthians 15:3–8, Widely granted data, Contested data (including the empty tomb) | ch04.it04, ch03.it06 | Historians generally agree that the resurrection happened.; The case rests only on 'the Bible says so'. | - |
| `ch04.it06` | Weighing Rival Explanations | `procedural` | Inference to the best explanation, Explanatory scope and power, Ad hoc patching, Prior plausibility | ch04.it05, ch00.it09, ch01.it06 | Refuting the rivals I know of proves my explanation.; The word 'hallucination' explains any report. | `scene`: A driveway at dawn with wet pavement, wet neighboring roofs, a dry rectangle where a car stood, and a coiled dry hose, so rain, sprinkler, and hose explanations must compete before the method is applied to history, where prior plausibility is far more disputed. |

## Chapter 5: Lament: Preaching Pain and Facing the Problem of Evil

Biblical lament teaches a sermon to hold complaint and trust together, which is also an honest place to begin on suffering.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch05.it01` | Parallel Lines and Stanzas | `procedural` | Parallelism (echo, contrast, build), Strophe, Poetic outline | ch00.it03, ch02.it04 | Each paired line is a separate fact needing its own sermon point. | - |
| `ch05.it02` | Image, Mood, and Movement | `conceptual` | Function of imagery, Movement of a lament, Tone-faithful preaching | ch05.it01, ch04.it03 | Every painful text must be preached to a cheerful ending.; Complaining to God is a failure of faith. | - |
| `ch05.it03` | Illustrations That Serve the Text | `procedural` | Job of an illustration, Illustration takeover, Truthfulness and consent in stories | ch05.it02, ch04.it03 | A more dramatic story is always a better illustration.; An invented story may be told as true if its point is true. | - |
| `ch05.it04` | The Logical Problem of Evil | `conceptual` | Alleged contradiction, Free will defense, Defense vs. theodicy | ch00.it05, ch00.it09, ch01.it05, ch02.it07 | The free will defense explains why this particular tragedy happened.; Believers must deny that evil is real. | - |
| `ch05.it05` | The Evidential Problem: Suffering That Seems Pointless | `conceptual` | Apparently gratuitous suffering, Limits of the human vantage point, Remaining force of the objection | ch05.it04, ch00.it11 | Seeing no reason proves there is none.; Appealing to mystery makes the objection disappear. | `comparison`: Two looks into a tent: not seeing a large dog is good evidence that none is there, while not seeing a tiny midge is not, leaving open which case God's reasons resemble. |
| `ch05.it06` | 'Why Doesn't God Show Himself?' | `conceptual` | Argument from divine hiddenness, Nonresistant nonbelief, Relationship-based replies | ch05.it05, ch01.it04 | Everyone who doubts is secretly resisting God. | - |
| `ch05.it07` | When the Question Is a Wound | `mixed` | Intellectual vs. personal problem of suffering, Presence and lament before argument, Harmful comforts | ch05.it06, ch05.it02 | A grieving person mainly needs an explanation.; 'Everything happens for a reason' is a safe comfort. | - |

## Chapter 6: Hard Texts, Hard Questions: Ethical Objections

The passages and doctrines that trouble people most demand careful exposition and answers that admit what remains difficult.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch06.it01` | Reading Hard Old Testament Texts in Their Place | `procedural` | Description vs. prescription, Covenant setting, Whole-canon reading | ch00.it02, ch03.it02, ch04.it01 | Christians must either keep every Old Testament law or pick among them arbitrarily. | - |
| `ch06.it02` | 'God Commanded Genocide': The Conquest Texts | `mixed` | Devotion to destruction (herem), Judgment framing, War-hyperbole proposal, Unresolved moral weight | ch06.it01, ch01.it05, ch02.it07 | These texts license religious violence today.; Calling the language hyperbole removes every moral difficulty. | - |
| `ch06.it03` | 'The Bible Endorses Slavery' | `mixed` | Biblical servitude laws compared with race-based chattel slavery, Regulation vs. endorsement, Direction of the canon (Philemon) | ch06.it01, ch00.it11 | Biblical servitude was always mild and voluntary.; Every biblical servitude law matches American chattel slavery. | - |
| `ch06.it04` | Judgment and Hell | `conceptual` | Final judgment, Proportionality objection, Views of hell (eternal punishment, conditional immortality, universal reconciliation) | ch00.it05, ch00.it06, ch01.it05, ch02.it07 | Christians have only ever held one view of hell.; Defending judgment requires sounding glad about it. | - |
| `ch06.it05` | 'All Paths Lead to God': The Exclusivity of Christ | `conceptual` | Exclusivism, inclusivism, pluralism, Self-inclusion test, Tolerance vs. agreement | ch06.it04, ch02.it02, ch00.it10 | Holding that one religion is true is intolerant by definition.; All religions teach essentially the same thing. | `metaphor_illustration`: Blindfolded people each touching one part of an elephant, with the storyteller drawn into the scene as the only figure who sees the whole animal. |
| `ch06.it06` | 'The Church Has Done Terrible Harm' | `mixed` | Confession of real wrongs, Christ's teaching vs. its betrayal, No-true-Scotsman evasion | ch01.it05, ch00.it10, ch00.it11 | Defending the faith means minimizing the church's failures.; Atrocities by non-Christians cancel out those by Christians. | - |
| `ch06.it07` | The Teaching Outline: Leading a Room Through a Hard Text | `procedural` | Teaching outline vs. sermon outline, Text-driven discussion questions, Facilitating open objections | ch06.it02, ch06.it03, ch04.it03 | 'What does this verse mean to you?' is a good opening question.; The teacher must resolve every tension before time ends. | - |

## Chapter 7: Unaided: The Whole Sermon and the Open Floor

Assemble everything on unseen passages and objections, then audit your own work for fidelity and honesty.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch07.it01` | Openings and Endings | `procedural` | Introduction that raises the need the text addresses, Conclusion that lands the idea | ch04.it03, ch05.it03 | The introduction's job is to entertain before the Bible starts.; The conclusion is the place for one more point. | - |
| `ch07.it02` | Apologetics Inside the Sermon | `procedural` | Defeater belief, Placement and proportion, Brief answer with a follow-up path | ch07.it01, ch01.it06, ch06.it05 | Every sermon needs an apologetics detour.; If I skip a difficulty, hearers will not notice. | - |
| `ch07.it03` | The Self-Audit: Fidelity and Honesty | `procedural` | Fidelity audit, Overclaim audit, Revision from findings | ch07.it02, ch02.it04 | If the doctrine is sound, the sermon is faithful to this passage. | - |
| `ch07.it04` | The Cumulative Case | `conceptual` | Cumulative case, What each strand can and cannot carry, Counter-evidence in the balance | ch02.it06, ch02.it07, ch04.it06, ch05.it05 | Enough worthless arguments add up to a good one.; If one argument fails, the whole case collapses. | `metaphor_illustration`: A rope whose sound strands share a load, beside a chain that fails at one weak link and a bundle of already snapped threads that holds nothing however many are added. |
| `ch07.it05` | The Open Floor: Answering Unseen Objections | `procedural` | Listen, clarify, steel-man, respond, invite routine, 'I don't know' with follow-through | ch07.it04, ch01.it05, ch01.it06, ch06.it06 | A faster answer is a better answer.; The routine is a script that works the same way on everyone. | - |
| `ch07.it06` | Capstone: Unseen Passage, Unseen Challenge | `mixed` | Genre-matched tool selection, Integrated unaided production | ch07.it03, ch07.it05, ch06.it07, ch05.it02, ch03.it03 | One structural method fits every genre. | - |
