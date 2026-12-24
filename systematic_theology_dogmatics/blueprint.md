# Course Blueprint: Systematic Theology (Dogmatics)

- **Expertise Level:** `novice`
- **Learning Goal:** Trace core Christian doctrines (Scripture, Trinity, Creation/Fall, Christology, Soteriology, Pneumatology, Ecclesiology, Eschatology) from exegetical foundations, distinguish primary vs secondary issues, and detect historical heresies — unaided.
- **Assumed Prerequisites:** Adult-level reading comprehension in English, Access to a complete Bible in a modern English translation
- **Detected Pre-Training Gaps:** Bible navigation: Testaments, literary divisions, references and the overall storyline, Biblical hermeneutics, rebuilt from scratch: context, genre, authorial intent, exegesis vs eisegesis, Argument basics: claim, evidence, necessary vs possible inference, Contradiction vs mystery, equivocation and analogical language, Church history bearings: eras, creeds, councils and major traditions

## Learner Baseline

Target Expertise Level: novice
Do NOT Assume (teach from scratch if needed): Any domain's foundations or prerequisites — teach and reinforce fundamentals explicitly from first principles in every topic, Syntax-level code recall — require the learner to produce code in the course rather than supplying it for them, Manual derivation of formulas — derive every formula in-place instead of skipping to the result, Algebraic manipulation beyond rearranging a single equation, Calculus as an active tool (limits, derivatives, integrals), Probability and statistics formalism (distributions, estimators, hypothesis tests), Formal proof technique and abstraction hierarchies, Tutorial-style step-following that never requires unaided production

## Prerequisite Flow

```mermaid
flowchart TD
    ch00_it01["ch00.it01: Finding Your Way in the Bible"]
    ch00_it02["ch00.it02: Context and Genre"]
    ch00_it01 --> ch00_it02
    ch00_it03["ch00.it03: Exegesis: Observe, Interpret, Apply"]
    ch00_it02 --> ch00_it03
    ch00_it04["ch00.it04: From Texts to Claims: Evidence and Inference"]
    ch00_it03 --> ch00_it04
    ch00_it05["ch00.it05: Contradiction, Mystery and Analogy"]
    ch00_it04 --> ch00_it05
    ch00_it06["ch00.it06: A Map of Church History"]
    ch00_it01 --> ch00_it06
    ch01_it01["ch01.it01: Revelation: How God Is Known"]
    ch00_it03 --> ch01_it01
    ch01_it02["ch01.it02: Inspiration: God's Word in Human Words"]
    ch01_it01 --> ch01_it02
    ch00_it04 --> ch01_it02
    ch01_it03["ch01.it03: The Doctrine Trace: From Passage to Formulation"]
    ch01_it02 --> ch01_it03
    ch00_it04 --> ch01_it03
    ch01_it04["ch01.it04: Canon: Which Books and Why"]
    ch01_it02 --> ch01_it04
    ch00_it06 --> ch01_it04
    ch01_it05["ch01.it05: Authority, Truthfulness and Tradition"]
    ch01_it03 --> ch01_it05
    ch01_it04 --> ch01_it05
    ch01_it06["ch01.it06: Triage and Heresy Detection"]
    ch01_it05 --> ch01_it06
    ch00_it05 --> ch01_it06
    ch00_it06 --> ch01_it06
    ch02_it01["ch02.it01: The One God"]
    ch01_it03 --> ch02_it01
    ch02_it02["ch02.it02: Father, Son and Spirit in the Text"]
    ch02_it01 --> ch02_it02
    ch02_it03["ch02.it03: One Essence, Three Persons"]
    ch02_it02 --> ch02_it03
    ch00_it05 --> ch02_it03
    ch02_it04["ch02.it04: Nicaea and the Trinitarian Heresies"]
    ch02_it03 --> ch02_it04
    ch01_it06 --> ch02_it04
    ch02_it05["ch02.it05: Eternal Relations and Historical Missions"]
    ch02_it04 --> ch02_it05
    ch03_it01["ch03.it01: Creation from Nothing"]
    ch02_it01 --> ch03_it01
    ch01_it06 --> ch03_it01
    ch03_it02["ch03.it02: Providence and Secondary Causes"]
    ch03_it01 --> ch03_it02
    ch00_it05 --> ch03_it02
    ch03_it03["ch03.it03: Humanity in God's Image"]
    ch03_it01 --> ch03_it03
    ch03_it04["ch03.it04: The Fall and Original Sin"]
    ch03_it03 --> ch03_it04
    ch03_it05["ch03.it05: Pelagius, Augustine and the Need for Grace"]
    ch03_it04 --> ch03_it05
    ch01_it06 --> ch03_it05
    ch04_it01["ch04.it01: Truly God, Truly Human"]
    ch02_it02 --> ch04_it01
    ch03_it03 --> ch04_it01
    ch04_it02["ch04.it02: Chalcedon: One Person, Two Natures"]
    ch04_it01 --> ch04_it02
    ch02_it03 --> ch04_it02
    ch04_it03["ch04.it03: Diagnosing Christological Heresies"]
    ch04_it02 --> ch04_it03
    ch01_it06 --> ch04_it03
    ch04_it04["ch04.it04: Cross, Resurrection and Reign"]
    ch04_it02 --> ch04_it04
    ch03_it04 --> ch04_it04
    ch04_it05["ch04.it05: Models of the Atonement"]
    ch04_it04 --> ch04_it05
    ch05_it01["ch05.it01: Union with Christ and the Shape of Salvation"]
    ch04_it05 --> ch05_it01
    ch05_it02["ch05.it02: Election and Grace"]
    ch05_it01 --> ch05_it02
    ch03_it02 --> ch05_it02
    ch03_it05 --> ch05_it02
    ch05_it03["ch05.it03: Justification"]
    ch05_it01 --> ch05_it03
    ch00_it05 --> ch05_it03
    ch05_it04["ch05.it04: New Birth, Adoption and Sanctification"]
    ch05_it03 --> ch05_it04
    ch05_it05["ch05.it05: Perseverance and Assurance"]
    ch05_it02 --> ch05_it05
    ch05_it04 --> ch05_it05
    ch06_it01["ch06.it01: The Spirit's Person and Mission"]
    ch02_it05 --> ch06_it01
    ch04_it04 --> ch06_it01
    ch06_it02["ch06.it02: The Spirit in the Believer"]
    ch06_it01 --> ch06_it02
    ch05_it04 --> ch06_it02
    ch06_it03["ch06.it03: Spiritual Gifts and Discernment"]
    ch06_it02 --> ch06_it03
    ch01_it05 --> ch06_it03
    ch01_it06 --> ch06_it03
    ch07_it01["ch07.it01: The People of God"]
    ch06_it02 --> ch07_it01
    ch05_it01 --> ch07_it01
    ch07_it02["ch07.it02: Marks and Purity of the Church"]
    ch07_it01 --> ch07_it02
    ch01_it06 --> ch07_it02
    ch07_it03["ch07.it03: Baptism"]
    ch07_it01 --> ch07_it03
    ch05_it04 --> ch07_it03
    ch07_it04["ch07.it04: The Lord's Supper"]
    ch07_it01 --> ch07_it04
    ch04_it02 --> ch07_it04
    ch07_it05["ch07.it05: Government, Discipline and Mission"]
    ch07_it02 --> ch07_it05
    ch08_it01["ch08.it01: Already and Not Yet"]
    ch04_it04 --> ch08_it01
    ch07_it01 --> ch08_it01
    ch08_it02["ch08.it02: Return, Resurrection and Judgment"]
    ch08_it01 --> ch08_it02
    ch03_it03 --> ch08_it02
    ch08_it03["ch08.it03: Final Destinies"]
    ch08_it02 --> ch08_it03
    ch08_it04["ch08.it04: The Millennium and the Rapture"]
    ch08_it02 --> ch08_it04
    ch07_it01 --> ch08_it04
    ch08_it05["ch08.it05: Capstone: The Unaided Doctrinal Audit"]
    ch05_it05 --> ch08_it05
    ch06_it03 --> ch08_it05
    ch07_it05 --> ch08_it05
    ch08_it03 --> ch08_it05
    ch08_it04 --> ch08_it05
```

## Chapter 0: Pre-training: Reading, Reasoning and Historical Bearings *(Pre-Training)*

Before any doctrine, learn to find a text, read it in context, argue from it soundly and place it in the church's history.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch00.it01` | Finding Your Way in the Bible | `factual` | Testaments and literary divisions, Book-chapter-verse references, Six-stage storyline (creation, fall, Israel, Christ, church, new creation) | Adult-level reading comprehension in English, Access to a complete Bible in a modern English translation | Chapter and verse numbers came from the original authors; Books appear in the order in which they were written |
| `ch00.it02` | Context and Genre | `procedural` | Literary context, Historical context, Genre | ch00.it01 | A verse keeps the same meaning when lifted out of its paragraph; Whatever a biblical narrative reports, it also commands |
| `ch00.it03` | Exegesis: Observe, Interpret, Apply | `procedural` | Authorial intent, Exegesis vs eisegesis, Observation-interpretation-application sequence, Word-study fallacies | ch00.it02 | A word's root reveals its real meaning in every sentence; Application can be drawn before asking what the author meant |
| `ch00.it04` | From Texts to Claims: Evidence and Inference | `procedural` | Claim, evidence and inference, Stated vs necessarily implied vs merely possible, Doctrine as a claim synthesized from texts | ch00.it03 | If no verse says it word for word, it cannot be biblical; If a verse is compatible with an idea, the verse proves it |
| `ch00.it05` | Contradiction, Mystery and Analogy | `conceptual` | Contradiction (same sense, same respect, same time), Mystery (coherent but not fully comprehensible), Analogical language, Equivocation | ch00.it04 | Mystery means a contradiction that believers agree to ignore; Words about God mean exactly what they mean about creatures, so God's 'arm' is a physical limb |
| `ch00.it06` | A Map of Church History | `factual` | Eras of church history, Creeds and ecumenical councils, Major Christian traditions | ch00.it01 | The Council of Nicaea invented the deity of Christ; Creeds are later inventions with no connection to the biblical text |

## Chapter 1: Scripture and Theological Method

God makes himself known, and doctrine is built by tracing, weighing and testing what that revelation says.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch01.it01` | Revelation: How God Is Known | `conceptual` | Revelation, General revelation, Special revelation | ch00.it03 | Creation alone communicates the gospel of Christ's death and resurrection; 'Revelation' in theology refers only to the last book of the Bible |
| `ch01.it02` | Inspiration: God's Word in Human Words | `conceptual` | Inspiration (God-breathed), Dual authorship, Verbal-plenary vs dictation vs insight-only accounts | ch01.it01, ch00.it04 | Inspiration means the writers were passive stenographers; 'Inspired' means the same as 'inspiring' or artistically gifted |
| `ch01.it03` | The Doctrine Trace: From Passage to Formulation | `procedural` | Biblical theology (development across the canon), Systematic theology or dogmatics (synthesis by topic), Proof-texting, Doctrine trace (question, texts, exegesis, synthesis, test) | ch01.it02, ch00.it04 | A long list of verse references is itself a proof; Systematic theology replaces exegesis once the conclusions are known |
| `ch01.it04` | Canon: Which Books and Why | `mixed` | Canon, Recognition criteria (apostolic origin, orthodoxy, wide church use), Deuterocanon or Apocrypha | ch01.it02, ch00.it06 | The Council of Nicaea chose the books of the Bible; A church vote turned ordinary books into God's word |
| `ch01.it05` | Authority, Truthfulness and Tradition | `conceptual` | Sola Scriptura vs Scripture-and-Tradition models, Inerrancy vs infallibility, Clarity of Scripture | ch01.it03, ch01.it04 | Sola Scriptura means creeds and church history carry no weight; Inerrancy requires modern scientific precision from every sentence |
| `ch01.it06` | Triage and Heresy Detection | `procedural` | Theological triage (first, second, third order), Heresy vs error vs schism, Diagnostic test (restate, find denied affirmation, check texts, assign weight) | ch01.it05, ch00.it05, ch00.it06 | Secondary means unimportant; Any position I think mistaken is a heresy |

## Chapter 2: The Doctrine of God: Trinity

Hold three claims together (one God; Father, Son and Spirit are each God; the three are distinct) without dissolving any one.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch02.it01` | The One God | `conceptual` | Monotheism, Creator-creature distinction, Divine attributes (unique to God vs reflected in creatures) | ch01.it03 | God is the strongest being inside the universe; God's love and God's justice are competing parts of him |
| `ch02.it02` | Father, Son and Spirit in the Text | `mixed` | Deity of the Son, Deity of the Spirit, Personal distinction among Father, Son and Spirit | ch02.it01 | The word 'Trinity' is absent from the Bible, so the doctrine is absent; The Son first became divine at his baptism or resurrection |
| `ch02.it03` | One Essence, Three Persons | `conceptual` | Essence (ousia): what God is, Person (hypostasis): who each is, Analogy breakdown points | ch02.it02, ch00.it05 | Water, ice and steam is a sound picture of the Trinity; Each person is one third of God |
| `ch02.it04` | Nicaea and the Trinitarian Heresies | `mixed` | Arianism, Modalism (Sabellianism), Tritheism, Homoousios (of one being) | ch02.it03, ch01.it06 | A supreme but created Son is close enough to Nicene faith; God was Father in the Old Testament, then became Son, then Spirit |
| `ch02.it05` | Eternal Relations and Historical Missions | `conceptual` | Eternal generation and procession, Immanent vs economic Trinity, Filioque dispute | ch02.it04 | 'Begotten' means the Son had a beginning; The Son's earthly obedience shows he is a lesser being than the Father |

## Chapter 3: Creation, Humanity and the Fall

A good world and an image-bearing humanity, ruptured by sin, set up the problem the rest of doctrine answers.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch03.it01` | Creation from Nothing | `conceptual` | Creation ex nihilo, Goodness of the material world, Dualism and Gnosticism | ch02.it01, ch01.it06 | Salvation means escaping matter because the physical is evil; One view of the age of the earth is a creedal test |
| `ch03.it02` | Providence and Secondary Causes | `conceptual` | Preservation and governance, Concurrence of primary and secondary causes, Problem of evil | ch03.it01, ch00.it05 | God made the world and then left it to run by itself; If God governs events, human choices are fake |
| `ch03.it03` | Humanity in God's Image | `conceptual` | Image of God (capacity, role and relationship accounts), Unity of body and soul, Universal human dignity | ch03.it01 | The fall erased the image of God completely; The true self is a soul merely housed in a body |
| `ch03.it04` | The Fall and Original Sin | `conceptual` | The fall, Original sin, Adam-Christ parallel, Pervasive depravity | ch03.it03 | Pervasive depravity means everyone is as evil as possible; Sin is only a list of individual bad acts |
| `ch03.it05` | Pelagius, Augustine and the Need for Grace | `mixed` | Pelagianism, Semi-Pelagianism, Necessity of prior grace | ch03.it04, ch01.it06 | Affirming that humans make real choices is automatically Pelagian; Grace is only helpful information or a good example |

## Chapter 4: Christology: The Person and Work of Christ

One person, truly God and truly human, whose life, death, resurrection and reign answer the problem of sin.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch04.it01` | Truly God, Truly Human | `conceptual` | Incarnation, True and sinless humanity, Docetism, Adoptionism | ch02.it02, ch03.it03 | 'Emptied himself' (Philippians 2:7) means he stopped being God; Someone without sin cannot be really human |
| `ch04.it02` | Chalcedon: One Person, Two Natures | `conceptual` | Hypostatic union, Four negations (no confusion, change, division, separation), Communication of attributes | ch04.it01, ch02.it03 | Jesus is half God and half human; 'Person' and 'nature' are interchangeable words |
| `ch04.it03` | Diagnosing Christological Heresies | `procedural` | Apollinarianism, Nestorianism, Eutychianism, Monothelitism | ch04.it02, ch01.it06 | Every church that rejects Chalcedon teaches Eutychianism; Replacing Jesus' human mind with the divine Word leaves his humanity intact |
| `ch04.it04` | Cross, Resurrection and Reign | `mixed` | Threefold office (prophet, priest, king), Bodily resurrection, Ascension and present reign | ch04.it02, ch03.it04 | The resurrection means only that Jesus' influence lived on; At the ascension Christ shed his humanity |
| `ch04.it05` | Models of the Atonement | `conceptual` | Penal substitution, Satisfaction, Christus Victor, Moral influence | ch04.it04 | Exactly one atonement model is true and the rest are false; An angry Father punished an unwilling Son |

## Chapter 5: Soteriology: Salvation Applied

What Christ did becomes true of people through union with him, by grace, through faith and into a changed life.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch05.it01` | Union with Christ and the Shape of Salvation | `conceptual` | Union with Christ, Three tenses of salvation, Order of salvation (ordo salutis) | ch04.it05 | Salvation is only a ticket to heaven after death; Salvation's benefits can be received apart from Christ himself |
| `ch05.it02` | Election and Grace | `conceptual` | Election, Effectual vs prevenient grace, Reformed, Arminian and Lutheran accounts | ch05.it01, ch03.it02, ch03.it05 | Classical Arminianism is just Pelagianism; Belief in election makes prayer and evangelism pointless |
| `ch05.it03` | Justification | `conceptual` | Justification, Imputed vs infused righteousness, Relation of faith and works | ch05.it01, ch00.it05 | Paul and James flatly contradict each other; Catholic teaching says people can earn salvation without grace |
| `ch05.it04` | New Birth, Adoption and Sanctification | `conceptual` | Regeneration, Adoption, Sanctification (definitive and progressive), Legalism and antinomianism | ch05.it03 | Grace makes obedience optional; A person must become holy enough before God will accept them |
| `ch05.it05` | Perseverance and Assurance | `conceptual` | Perseverance, Apostasy warnings, Assurance | ch05.it02, ch05.it04 | A one-time decision guarantees salvation regardless of later life; Every serious sin means salvation has been lost |

## Chapter 6: Pneumatology: The Holy Spirit

The Spirit is a divine person who applies the Son's work to people and forms them into a community.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch06.it01` | The Spirit's Person and Mission | `conceptual` | Personhood of the Spirit, Pentecost as a redemptive-historical turning point, Pneumatomachian (Macedonian) heresy | ch02.it05, ch04.it04 | The Spirit is an impersonal power that believers use; The Spirit did nothing before Pentecost |
| `ch06.it02` | The Spirit in the Believer | `conceptual` | Indwelling, Spirit baptism and filling, Illumination, Fruit of the Spirit | ch06.it01, ch05.it04 | A person can belong to Christ without having the Spirit; Illumination adds new revelation on the level of Scripture |
| `ch06.it03` | Spiritual Gifts and Discernment | `mixed` | Spiritual gifts, Cessationism vs continuationism, Discernment tests, Montanism | ch06.it02, ch01.it05, ch01.it06 | Cessationists deny that the Spirit works today; Continuationists as a group claim to be adding books to Scripture |

## Chapter 7: Ecclesiology: The Church

The Spirit-formed people of God: what it is, how it is recognized and where Christians differ on its practices.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch07.it01` | The People of God | `conceptual` | Church as people, body and temple, Visible and invisible church, Israel-church relationship views | ch06.it02, ch05.it01 | The church is primarily a building or a weekly event; Only one view of Israel and the church is open to orthodox Christians |
| `ch07.it02` | Marks and Purity of the Church | `mixed` | One, holy, catholic and apostolic, Reformation marks (Word, sacraments, discipline), Donatism | ch07.it01, ch01.it06 | A sacrament is void if the minister was secretly unworthy; 'Catholic' in the Nicene Creed is just a denomination's name |
| `ch07.it03` | Baptism | `conceptual` | Sacrament vs ordinance, Case for believer's baptism, Case for infant baptism | ch07.it01, ch05.it04 | Only one side of the baptism dispute argues from Scripture; Everyone who baptizes infants teaches baptismal regeneration |
| `ch07.it04` | The Lord's Supper | `conceptual` | Transubstantiation, Sacramental union, Spiritual presence, Memorial view | ch07.it01, ch04.it02 | Transubstantiation claims the bread's taste and chemistry change; Lutherans teach a physical mixture of bread and body |
| `ch07.it05` | Government, Discipline and Mission | `mixed` | Episcopal, presbyterian and congregational polity, Offices (overseer or elder, deacon), Church discipline, Mission of the church | ch07.it02 | The New Testament hands down one undisputed organization chart; Discipline exists mainly to punish and expel |

## Chapter 8: Eschatology and Integration

A kingdom begun but not complete frames the firm hope and the disputed details, then the whole course is put to an unaided audit.

| Unit | Title | Type | Concepts Introduced | Prerequisites | Misconceptions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ch08.it01` | Already and Not Yet | `conceptual` | Inaugurated kingdom, Overlap of the two ages, Over- and under-realized eschatology | ch04.it04, ch07.it01 | Eschatology is only about events at the end of the world; Because the kingdom has come, faithful believers should not suffer |
| `ch08.it02` | Return, Resurrection and Judgment | `mixed` | Second coming, General bodily resurrection, Final judgment, Full preterism | ch08.it01, ch03.it03 | Resurrection means only the soul surviving death; Every promise of Christ's return was exhausted in AD 70 |
| `ch08.it03` | Final Destinies | `conceptual` | Intermediate state, New creation, Views of final punishment (conscious punishment, annihilation, universal restoration) | ch08.it02 | The final hope is a bodiless life in the clouds; People become angels when they die |
| `ch08.it04` | The Millennium and the Rapture | `conceptual` | Premillennialism (historic and dispensational), Amillennialism, Postmillennialism, Rapture timing | ch08.it02, ch07.it01 | Christians have always and everywhere taught a pre-tribulation rapture; News headlines allow the date of Christ's return to be calculated |
| `ch08.it05` | Capstone: The Unaided Doctrinal Audit | `procedural` | Doctrinal interconnection, Integrated audit (trace, triage, heresy test) | ch05.it05, ch06.it03, ch07.it05, ch08.it03, ch08.it04 | Each doctrine is a sealed box whose errors stay local; Attaching a heresy label completes the diagnosis |
