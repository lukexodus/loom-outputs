# Course Blueprint: Biblical Hermeneutics

- **Expertise Level:** `novice`
- **Learning Goal:** Given an unseen biblical passage across any genre (narrative, law, poetry, prophecy, gospel, epistle, apocalyptic), perform grammatical-historical, literary-structural, and redemptive-historical exegesis to state the author's intended meaning and valid application — unaided.
- **Assumed Prerequisites:** Reading fluency in everyday English, Ability to write a few clear sentences in one's own words, Access to a Bible in at least two modern translations (print or free online)
- **Detected Pre-Training Gaps:** Bible layout and reference navigation, How and why translations differ, Sentence grammar: main and dependent clauses, statements and commands, Logical connector words, Context-dependent word senses and figurative language, Reasoning from claim to evidence to inference, Moving between specific cases and general principles, Outline of the biblical storyline and its major eras

## Learner Baseline

Target Expertise Level: novice
Do NOT Assume (teach from scratch if needed): Any domain's foundations or prerequisites — teach and reinforce fundamentals explicitly from first principles in every topic, Syntax-level code recall — require the learner to produce code in the course rather than supplying it for them, Manual derivation of formulas — derive every formula in-place instead of skipping to the result, Algebraic manipulation beyond rearranging a single equation, Calculus as an active tool (limits, derivatives, integrals), Probability and statistics formalism (distributions, estimators, hypothesis tests), Formal proof technique and abstraction hierarchies, Tutorial-style step-following that never requires unaided production

## Prerequisite Flow

```mermaid
flowchart TD
    ch00_it01["ch00.it01: Finding Your Way Around the Bible"]
    ch00_it02["ch00.it02: Translations Are Decisions"]
    ch00_it01 --> ch00_it02
    ch00_it03["ch00.it03: How a Sentence Carries a Thought"]
    ch00_it04["ch00.it04: Connector Words: The Hinges of Reasoning"]
    ch00_it03 --> ch00_it04
    ch00_it05["ch00.it05: Words Mean Things in Context"]
    ch00_it02 --> ch00_it05
    ch00_it03 --> ch00_it05
    ch00_it06["ch00.it06: Claims, Evidence, and Levels of Generality"]
    ch00_it04 --> ch00_it06
    ch00_it07["ch00.it07: The Bible's Storyline in One Pass"]
    ch00_it01 --> ch00_it07
    ch01_it01["ch01.it01: Whose Meaning? Author, Audience, Reader"]
    ch00_it05 --> ch01_it01
    ch00_it07 --> ch01_it01
    ch01_it02["ch01.it02: Exegesis Versus Eisegesis"]
    ch00_it06 --> ch01_it02
    ch01_it01 --> ch01_it02
    ch01_it03["ch01.it03: Observe Before You Interpret"]
    ch00_it03 --> ch01_it03
    ch00_it04 --> ch01_it03
    ch01_it02 --> ch01_it03
    ch01_it04["ch01.it04: Circles of Context"]
    ch00_it01 --> ch01_it04
    ch01_it03 --> ch01_it04
    ch01_it05["ch01.it05: Dismantling Proof-Texting"]
    ch00_it07 --> ch01_it05
    ch01_it04 --> ch01_it05
    ch01_it06["ch01.it06: Your First Defended Reading"]
    ch00_it06 --> ch01_it06
    ch01_it05 --> ch01_it06
    ch02_it01["ch02.it01: The Main Clause and Its Supports"]
    ch00_it03 --> ch02_it01
    ch01_it03 --> ch02_it01
    ch02_it02["ch02.it02: Tracing an Argument"]
    ch00_it04 --> ch02_it02
    ch02_it01 --> ch02_it02
    ch02_it03["ch02.it03: Word Meanings Without Word-Study Fallacies"]
    ch00_it02 --> ch02_it03
    ch00_it05 --> ch02_it03
    ch01_it04 --> ch02_it03
    ch02_it04["ch02.it04: Rebuilding the Historical Situation"]
    ch00_it07 --> ch02_it04
    ch01_it04 --> ch02_it04
    ch02_it05["ch02.it05: Cultural Background and Its Limits"]
    ch02_it04 --> ch02_it05
    ch02_it06["ch02.it06: Weighing Competing Readings"]
    ch02_it02 --> ch02_it06
    ch02_it03 --> ch02_it06
    ch02_it05 --> ch02_it06
    ch03_it01["ch03.it01: Genre Is a Reading Contract"]
    ch00_it05 --> ch03_it01
    ch01_it06 --> ch03_it01
    ch03_it02["ch03.it02: Where Does the Passage Begin and End?"]
    ch01_it04 --> ch03_it02
    ch03_it01 --> ch03_it02
    ch03_it03["ch03.it03: Structure: Frames, Sandwiches, and Mirrors"]
    ch01_it03 --> ch03_it03
    ch03_it02 --> ch03_it03
    ch03_it04["ch03.it04: The Storyline of Promise: Covenants"]
    ch00_it07 --> ch03_it04
    ch01_it04 --> ch03_it04
    ch03_it05["ch03.it05: Typology Without Allegorizing"]
    ch01_it02 --> ch03_it05
    ch03_it04 --> ch03_it05
    ch03_it06["ch03.it06: Pathways to Fulfillment"]
    ch03_it05 --> ch03_it06
    ch03_it07["ch03.it07: The Bridge to Application"]
    ch00_it06 --> ch03_it07
    ch01_it06 --> ch03_it07
    ch03_it06 --> ch03_it07
    ch04_it01["ch04.it01: How Narrative Makes Its Point"]
    ch03_it01 --> ch04_it01
    ch03_it03 --> ch04_it01
    ch04_it02["ch04.it02: Descriptive or Prescriptive?"]
    ch04_it01 --> ch04_it02
    ch04_it03["ch04.it03: Exegeting a Story Unaided"]
    ch03_it07 --> ch04_it03
    ch04_it02 --> ch04_it03
    ch04_it04["ch04.it04: Law Inside the Story"]
    ch03_it04 --> ch04_it04
    ch04_it01 --> ch04_it04
    ch04_it05["ch04.it05: From Ancient Case to Living Principle"]
    ch02_it05 --> ch04_it05
    ch03_it07 --> ch04_it05
    ch04_it04 --> ch04_it05
    ch04_it06["ch04.it06: Law and the New Covenant"]
    ch03_it06 --> ch04_it06
    ch04_it05 --> ch04_it06
    ch05_it01["ch05.it01: Parallelism: Thinking in Paired Lines"]
    ch03_it01 --> ch05_it01
    ch05_it02["ch05.it02: From Picture to Point: Imagery"]
    ch00_it05 --> ch05_it02
    ch05_it01 --> ch05_it02
    ch05_it03["ch05.it03: Psalms: Types and Turns"]
    ch03_it02 --> ch05_it03
    ch05_it02 --> ch05_it03
    ch05_it04["ch05.it04: Wisdom Is Not a Guarantee"]
    ch05_it01 --> ch05_it04
    ch05_it05["ch05.it05: The Prophet as Covenant Messenger"]
    ch03_it04 --> ch05_it05
    ch04_it04 --> ch05_it05
    ch05_it02 --> ch05_it05
    ch05_it06["ch05.it06: Near and Far Horizons"]
    ch03_it06 --> ch05_it06
    ch05_it05 --> ch05_it06
    ch05_it07["ch05.it07: Exegeting an Oracle Unaided"]
    ch02_it04 --> ch05_it07
    ch03_it07 --> ch05_it07
    ch05_it06 --> ch05_it07
    ch06_it01["ch06.it01: Gospels as Theological Narrative"]
    ch03_it06 --> ch06_it01
    ch04_it01 --> ch06_it01
    ch06_it02["ch06.it02: The Kingdom: Already and Not Yet"]
    ch05_it06 --> ch06_it02
    ch06_it01 --> ch06_it02
    ch06_it03["ch06.it03: Parables Without Allegorizing"]
    ch03_it05 --> ch06_it03
    ch06_it01 --> ch06_it03
    ch06_it04["ch06.it04: Reading Other People's Mail"]
    ch02_it04 --> ch06_it04
    ch03_it01 --> ch06_it04
    ch06_it05["ch06.it05: Following a Letter's Logic"]
    ch02_it02 --> ch06_it05
    ch06_it04 --> ch06_it05
    ch06_it06["ch06.it06: Cultural Form or Lasting Command?"]
    ch03_it07 --> ch06_it06
    ch06_it05 --> ch06_it06
    ch07_it01["ch07.it01: How Apocalyptic Symbols Work"]
    ch05_it02 --> ch07_it01
    ch05_it05 --> ch07_it01
    ch07_it02["ch07.it02: Old Testament Echoes as the Decoder"]
    ch03_it06 --> ch07_it02
    ch07_it01 --> ch07_it02
    ch07_it03["ch07.it03: Reading Revelation Responsibly"]
    ch06_it02 --> ch07_it03
    ch06_it04 --> ch07_it03
    ch07_it02 --> ch07_it03
    ch07_it04["ch07.it04: The Whole Method on One Passage"]
    ch03_it07 --> ch07_it04
    ch05_it03 --> ch07_it04
    ch07_it03 --> ch07_it04
    ch07_it05["ch07.it05: Fading the Supports Across Genres"]
    ch04_it03 --> ch07_it05
    ch04_it06 --> ch07_it05
    ch05_it04 --> ch07_it05
    ch05_it07 --> ch07_it05
    ch06_it03 --> ch07_it05
    ch06_it06 --> ch07_it05
    ch07_it04 --> ch07_it05
    ch07_it06["ch07.it06: The Unseen Passage Gauntlet"]
    ch07_it05 --> ch07_it06
```

## Chapter 0: Before Interpreting: Reading Foundations *(Pre-Training)*

Interpretation runs on sentences, connectors, word senses, reasons, and a rough map of the Bible, so these are built explicitly first.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch00.it01` | Finding Your Way Around the Bible | `factual` | Two Testaments as a library of books, Book-chapter-verse references, Chapter and verse numbers as later additions | - | Chapter and verse divisions are part of the original text and mark complete thoughts; The Bible is one book by one human writer in one style | - |
| `ch00.it02` | Translations Are Decisions | `conceptual` | Source languages: Hebrew, Aramaic, Greek, Form-based to meaning-based translation spectrum, Parallel translation comparison | ch00.it01 | The most word-for-word translation is automatically the most accurate; Differences between translations mean the meaning cannot be known | - |
| `ch00.it03` | How a Sentence Carries a Thought | `procedural` | Subject and main verb, Statement versus command, Dependent clause, Modifying phrase | - | The most memorable phrase in a sentence is its main point | - |
| `ch00.it04` | Connector Words: The Hinges of Reasoning | `procedural` | Reason connectors (for, because), Conclusion connectors (therefore, so), Purpose and result (so that), Contrast and condition (but, if) | ch00.it03 | Connectors are filler and each sentence can be read on its own | - |
| `ch00.it05` | Words Mean Things in Context | `conceptual` | Range of senses, Context selects the sense, Literal versus figurative speech | ch00.it02, ch00.it03 | A word carries all its dictionary meanings every time it appears; Taking the Bible seriously means reading every statement literally | - |
| `ch00.it06` | Claims, Evidence, and Levels of Generality | `conceptual` | Claim and supporting evidence, Observation versus inference, Specific-to-general ladder | ch00.it04 | Strong conviction or a moving experience counts as evidence for what a text says | - |
| `ch00.it07` | The Bible's Storyline in One Pass | `factual` | Creation, fall, redemption, new creation, Major eras from patriarchs to early church, Book order versus event order | ch00.it01 | Biblical books are arranged in the order their events happened | - |

## Chapter 1: The Task: Recover What the Author Meant

Meaning is inferred from textual evidence in context, not poured into the text by the reader.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch01.it01` | Whose Meaning? Author, Audience, Reader | `conceptual` | Authorial intent, Original audience, Meaning versus application | ch00.it05, ch00.it07 | A passage means whatever it means to me | - |
| `ch01.it02` | Exegesis Versus Eisegesis | `conceptual` | Exegesis: drawing meaning out, Eisegesis: reading meaning in, Textual warrant | ch00.it06, ch01.it01 | If an idea is true or edifying, this passage must be able to teach it | - |
| `ch01.it03` | Observe Before You Interpret | `procedural` | Observation log, Repetition and contrast markers, Questions raised by observations | ch00.it03, ch00.it04, ch01.it02 | A familiar passage needs no fresh looking; Observation and interpretation are the same act | - |
| `ch01.it04` | Circles of Context | `conceptual` | Immediate context, Book context, Whole-Bible context | ch00.it01, ch01.it03 | Any cross-reference using the same word is as decisive as the surrounding paragraph | - |
| `ch01.it05` | Dismantling Proof-Texting | `conceptual` | Proof-texting, Paragraph as the minimum unit, Addressee check for promises | ch00.it07, ch01.it04 | A verse that sounds like a promise is a promise made directly to me; Stacking many verses proves a point regardless of their contexts | `comparison`: One photograph shown twice: a tight crop of a hand shoving a shoulder, then the full frame showing the shove pushing a friend clear of a toppling stack of crates. Cropping a verse from its paragraph can likewise reverse its apparent meaning. |
| `ch01.it06` | Your First Defended Reading | `procedural` | One-sentence main idea, Verse-cited support, Confidence levels: clear, probable, speculative | ch00.it06, ch01.it05 | A good interpretation is a list of interesting insights rather than a supported claim | - |

## Chapter 2: The Grammatical-Historical Lens

The author's grammar, word usage and historical situation limit what a passage can mean.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch02.it01` | The Main Clause and Its Supports | `procedural` | Proposition, Main versus supporting proposition, Indented clause layout | ch00.it03, ch01.it03 | Every clause carries equal weight | - |
| `ch02.it02` | Tracing an Argument | `procedural` | Relationship labels between propositions, Unmarked logical links, Argument paraphrase | ch00.it04, ch02.it01 | Summarizing a passage means listing its topics | - |
| `ch02.it03` | Word Meanings Without Word-Study Fallacies | `procedural` | Lexicon and concordance as usage evidence, Root fallacy, Loading every sense into one use, Anachronistic meaning | ch00.it02, ch00.it05, ch01.it04 | The root of a Greek or Hebrew word reveals its real meaning; A word study alone can decide what a passage teaches | - |
| `ch02.it04` | Rebuilding the Historical Situation | `procedural` | Occasion of speaking or writing, Clues inside the text, Outside historical sources | ch00.it07, ch01.it04 | Historical background can overrule what the text plainly says | - |
| `ch02.it05` | Cultural Background and Its Limits | `mixed` | Ancient custom and material life, Reliability tiers for background claims, Invented background | ch02.it04 | A vivid story about ancient customs heard in a sermon is reliable background | `annotated_object`: Cutaway of a modest first-century Galilean house: outside stair, flat roof of wooden beams, branches and packed clay, crowded room below, so that opening the roof in Mark 2:4 becomes physically imaginable. |
| `ch02.it06` | Weighing Competing Readings | `procedural` | Genuine ambiguity, Rival-reading evidence table, Provisional verdict | ch02.it02, ch02.it03, ch02.it05 | If scholars disagree, every reading is equally good | - |

## Chapter 3: Literary Shape, Redemptive History, and the Bridge to Today

A passage's genre, shape and place in the unfolding biblical story govern how its meaning reaches a reader today.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch03.it01` | Genre Is a Reading Contract | `conceptual` | Genre, Form signals, Genre-specific reading expectations | ch00.it05, ch01.it06 | Every biblical sentence should be read the same way; Calling a passage poetic means calling it untrue | - |
| `ch03.it02` | Where Does the Passage Begin and End? | `procedural` | Literary unit, Boundary markers, Place in the book's outline | ch01.it04, ch03.it01 | Printed headings and chapter breaks define the literary units | - |
| `ch03.it03` | Structure: Frames, Sandwiches, and Mirrors | `procedural` | Inclusio (matching frame), Intercalation (story sandwich), Chiasm (mirrored order) | ch01.it03, ch03.it02 | Finding a few repeated words proves a deliberate chiasm | - |
| `ch03.it04` | The Storyline of Promise: Covenants | `conceptual` | Covenant, Sequence of major covenants, Progressive revelation | ch00.it07, ch01.it04 | Every command and promise in the Bible applies directly to every reader | - |
| `ch03.it05` | Typology Without Allegorizing | `conceptual` | Typology: historical correspondence with escalation, Imposed allegory, Warrant tests for a connection | ch01.it02, ch03.it04 | Every detail in an Old Testament story secretly pictures Jesus; All Christ-centered reading of the Old Testament is illegitimate allegory | `metaphor_illustration`: Two panels: a solid object casting a shadow that shares its outline but has less substance (type and fulfillment), versus a hand chalking a shape on the ground that no object casts (imposed allegory). |
| `ch03.it06` | Pathways to Fulfillment | `procedural` | Promise and fulfillment, Theme traced across the canon, Analogy, Contrast | ch03.it05 | Redemptive-historical reading means jumping to Jesus before asking what the passage meant then | - |
| `ch03.it07` | The Bridge to Application | `procedural` | Theological principle, Continuity and discontinuity check, Validity test for an application | ch00.it06, ch01.it06, ch03.it06 | Application means doing whatever the characters did or claiming whatever they were told; Anything that feels relevant counts as application | `metaphor_illustration`: An ancient village and a modern town on opposite banks of a wide river (differences of culture, covenant and situation), joined by one solid bridge (the theological principle), with a tempting line of stepping stones that breaks off midstream. |

## Chapter 4: Narrative and Law

Stories show what God does and laws are given inside that story, so neither becomes a rule for today without passing through its setting.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch04.it01` | How Narrative Makes Its Point | `conceptual` | Plot movement from tension to resolution, Characterization by speech and action, Narrator's evaluative comment | ch03.it01, ch03.it03 | Bible stories are a set of moral examples to copy or avoid | - |
| `ch04.it02` | Descriptive or Prescriptive? | `conceptual` | Description versus prescription, Endorsement signals, Book-wide narrative pattern | ch04.it01 | If a biblical hero did it and God answered, we should do it | - |
| `ch04.it03` | Exegeting a Story Unaided | `procedural` | Theological center: what God is doing, Narrative main-idea statement | ch03.it07, ch04.it02 | The main point of a story is always the human character's virtue or failure | - |
| `ch04.it04` | Law Inside the Story | `conceptual` | Covenant setting of law, Absolute command, Case law | ch03.it04, ch04.it01 | Israel received the law as the way to earn its rescue from Egypt; Case laws form an exhaustive code rather than samples of justice | - |
| `ch04.it05` | From Ancient Case to Living Principle | `procedural` | Purpose of a law, Modern analog by shared function, Too-narrow and too-broad principle check | ch02.it05, ch03.it07, ch04.it04 | Keeping a law's point means reproducing its ancient form; A law tied to ancient life has nothing to teach | `comparison`: Left: an ancient flat roof used as living space, edged by a low protective wall. Right: a modern home with a fenced pool. Different hardware, same duty to guard against foreseeable harm. |
| `ch04.it06` | Law and the New Covenant | `conceptual` | Fulfillment of the law in Christ, Major continuity frameworks, New Testament reuse as evidence | ch03.it06, ch04.it05 | The labels moral, civil and ceremonial are printed in the text; Either every Mosaic law binds as written or none of it matters | - |

## Chapter 5: Poetry, Wisdom, and Prophecy

Songs, sayings and oracles make real claims through compressed, figurative speech that must be read as such.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch05.it01` | Parallelism: Thinking in Paired Lines | `conceptual` | Restating parallelism, Contrasting parallelism, Advancing parallelism | ch03.it01 | Each poetic line states a separate, unrelated point; The second line only repeats the first | - |
| `ch05.it02` | From Picture to Point: Imagery | `procedural` | Image and referent, Point of comparison, Hyperbole and personification | ch00.it05, ch05.it01 | Every feature of an image transfers to the thing it describes | `comparison`: A fruiting tree beside water channels, roots visible in cross-section, next to dry chaff lifting off a threshing floor in the wind: rooted stability versus weightlessness. |
| `ch05.it03` | Psalms: Types and Turns | `mixed` | Lament, Praise and thanksgiving, The turn within a psalm | ch03.it02, ch05.it02 | Faithful prayer never complains, so lament shows weak faith | - |
| `ch05.it04` | Wisdom Is Not a Guarantee | `conceptual` | Proverb as general truth, Fitting a saying to its situation, Wisdom voices that qualify one another | ch05.it01 | A proverb is an unconditional promise, so Proverbs 22:6 guarantees how a child turns out | - |
| `ch05.it05` | The Prophet as Covenant Messenger | `conceptual` | Covenant lawsuit, Judgment and hope oracles, Forthtelling versus foretelling | ch03.it04, ch04.it04, ch05.it02 | Prophecy is mainly coded prediction about our own headlines | - |
| `ch05.it06` | Near and Far Horizons | `conceptual` | Near and far fulfillment, Prophetic foreshortening, Conditional prophecy | ch03.it06, ch05.it05 | Every prophecy is unconditional and has exactly one moment of fulfillment | `metaphor_illustration`: Mountain peaks that look like a single ridge from the front, paired with a side view of the same landscape revealing a wide valley between the near and far peaks. |
| `ch05.it07` | Exegeting an Oracle Unaided | `procedural` | Oracle situation reconstruction, Fulfillment trajectory statement | ch02.it04, ch03.it07, ch05.it06 | A New Testament use of a prophecy erases what it meant to its first hearers | - |

## Chapter 6: Gospel and Epistle

The Gospels narrate and interpret Jesus, and the letters bring that news to bear on particular churches' situations.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch06.it01` | Gospels as Theological Narrative | `conceptual` | Selection and arrangement, Side-by-side Gospel comparison, Each Gospel's emphasis | ch03.it06, ch04.it01 | The four accounts should be merged into one before interpreting; Gospel writers recorded events with no shaping purpose | - |
| `ch06.it02` | The Kingdom: Already and Not Yet | `conceptual` | Kingdom of God, Already and not yet | ch05.it06, ch06.it01 | The kingdom is either wholly future or wholly present | - |
| `ch06.it03` | Parables Without Allegorizing | `procedural` | Framing question and audience, Surprise reversal, Limited points of correspondence | ch03.it05, ch06.it01 | Every detail of a parable is a coded symbol | `scene`: The road from Jerusalem down to Jericho: a steep, narrow track through barren ravines with blind turns and one small solitary traveler, with no violence shown. |
| `ch06.it04` | Reading Other People's Mail | `conceptual` | Occasional letter, Disciplined mirror-reading, Letter form | ch02.it04, ch03.it01 | Letters are timeless theology manuals written to no one in particular | `metaphor_illustration`: A listener overhearing half of a phone call: solid speech bubbles for the audible side, dashed bubbles for the unheard caller, some firmly tethered to explicit replies and others drifting free. |
| `ch06.it05` | Following a Letter's Logic | `procedural` | Argument flow across paragraphs, Gospel statements grounding commands (indicative to imperative) | ch02.it02, ch06.it04 | Commands can be lifted away from the reasons that ground them | - |
| `ch06.it06` | Cultural Form or Lasting Command? | `procedural` | Grounding test, Cultural form versus underlying principle, Consistency check across cases | ch03.it07, ch06.it05 | Whatever feels uncomfortable can be dismissed as cultural; Everything in a letter transfers unchanged | - |

## Chapter 7: Apocalyptic and Unaided Exegesis

Symbol-laden visions are read chiefly through Scripture's own imagery, after which the whole method is performed unaided on unseen passages.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions | Visual Anchor |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ch07.it01` | How Apocalyptic Symbols Work | `conceptual` | Apocalyptic vision genre, Symbol and referent, Symbolic numbers | ch05.it02, ch05.it05 | An apocalyptic vision is a literal video of future events | `comparison`: The two-horned ram and charging one-horned goat of Daniel 8 beside a simple map of the Medo-Persian and Greek powers the passage names, linking each figure to its referent. |
| `ch07.it02` | Old Testament Echoes as the Decoder | `procedural` | Allusion, Tests for a real echo, What is heard versus what is seen | ch03.it06, ch07.it01 | Symbols are decoded by the reader's imagination or by modern technology | - |
| `ch07.it03` | Reading Revelation Responsibly | `conceptual` | Vision order versus event order, Preterist, historicist, futurist and idealist approaches, First-audience anchor | ch06.it02, ch06.it04, ch07.it02 | The order in which John sees visions must be the order in which events occur; Only one's own approach takes the book seriously | - |
| `ch07.it04` | The Whole Method on One Passage | `procedural` | Integrated exegetical workflow, Three-part exegetical statement | ch03.it07, ch05.it03, ch07.it03 | The three lenses are rival methods, so the reader should pick one | - |
| `ch07.it05` | Fading the Supports Across Genres | `mixed` | Mixed and embedded genres, Interpretive error audit | ch04.it03, ch04.it06, ch05.it04, ch05.it07, ch06.it03, ch06.it06, ch07.it04 | Each passage or book has exactly one genre | - |
| `ch07.it06` | The Unseen Passage Gauntlet | `procedural` | Unaided exegetical brief, Defense against a rival reading | ch07.it05 | A fluent, confident interpretation is sound even without shown evidence | - |
