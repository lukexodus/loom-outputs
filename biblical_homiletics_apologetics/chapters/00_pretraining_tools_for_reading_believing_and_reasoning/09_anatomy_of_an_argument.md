## Anatomy of an Argument

### Advance Organizer

In *Sentences Have Skeletons* you found the parts of a sentence: the subject, the main verb, the clauses, and the connectors that join them. Reasoning has a skeleton too.

People rarely hand you their reasoning in neat order. A friend says, "You can't trust the Bible. It's been translated over and over." A teacher says, "God forgave you, so forgive." Each is trying to get you to accept something **because of** something else.

This unit gives you the tool to lay that reasoning out and test it. You will use it to check objections to the Christian faith, and just as strictly to check your own teaching. The next unit looks at common ways reasoning goes wrong.

> [!question] Entry Prediction  
> Read this and commit to an answer before going on.
>
> 1. All books of the Bible are letters.
> 2. Genesis is a book of the Bible.
> 3. Therefore, Genesis is a letter.
>
> Line 3 is plainly false. So does line 3 still **follow from** lines 1 and 2? Answer yes or no, and give one reason.

> [!check]- Answer & Why  
> **Yes, it follows.** If lines 1 and 2 *were* true, line 3 would have to be true. The trouble is that line 1 is false.
>
> "Does it follow?" and "Is it true?" are two different questions. If you answered "no," you are in good company. Separating these two is the main skill of this unit.

---

### Intuition to Formalism (Concreteness Fading)

#### Start concrete: a text message

Your friend writes: *"Honestly, you can't trust the Bible. It's been translated over and over."*

This is more than a feeling. It is an **argument**: a set of statements where some are offered as reasons to accept another. (An argument here does not mean a quarrel.)

- The **conclusion** is the statement the person wants you to accept: *you can't trust the Bible.*
- A **premise** is a statement offered as a reason for it: *it's been translated over and over.*

One premise is also missing. Why would repeated translation destroy trust? Your friend is assuming something like: *a text passed down through a chain of translations can't be trusted.* This is an **unstated premise**: a reason the argument needs but nobody said aloud. Writing it down matters, because it is often where the real disagreement hides.

#### Represent it: the shape

```mermaid
flowchart TD
    P1["Premise 1<br/>Is it true?"]
    P2["Premise 2<br/>Is it true?"]
    C["Conclusion"]
    P1 -->|"Do the premises together<br/>force the conclusion?"| C
    P2 --> C
```

The diagram holds two separate tests. One is about the **arrows**. The other is about the **boxes**.

#### Test the arrows: validity

An argument is **valid** when it is impossible for all its premises to be true while its conclusion is false.

To check, run what we can call the **escape test**:

1. Pretend every premise is true, even ones you know are false.
2. Try to describe a situation where the conclusion is still false.
3. If you can, the conclusion has an escape route, and the argument is **invalid**. If no such situation is possible, it is **valid**.

In the Genesis argument, imagine a world where every Bible book really is a letter, and Genesis is a Bible book. In that world Genesis *must* be a letter. There is no escape, so the argument is valid.

#### Test the boxes: soundness

An argument is **sound** when it is valid **and** all its premises are actually true.

The Genesis argument is valid but **unsound**, because premise 1 is false.

#### State the rule

```mermaid
flowchart TD
    A["Write the argument as numbered lines"] --> B{"Can all premises be true<br/>while the conclusion is false?"}
    B -->|Yes| I["Invalid, so also unsound"]
    B -->|No| V{"Is every premise true?"}
    V -->|No| U["Valid but unsound"]
    V -->|Yes| S["Sound: the conclusion is true"]
    V -->|Not yet known| O["Valid, soundness still open"]
    I --> N["This argument does not settle<br/>whether the conclusion is true"]
    U --> N
    O --> N
```

Only statements that can be true or false can serve as premises or conclusions. Reword commands and questions first. "Forgive!" becomes "You should forgive."

---

### Worked Example 1: The Translation Objection

**The opinion:** "You can't trust the Bible. It's been translated over and over."

**Step 1: Find the conclusion.** Ask what the speaker wants you to accept. *Why this first:* you cannot judge reasons until you know what they are reasons for.

**Step 2: Sharpen the wording.** "Trust" could mean "trust that what it says is true" or "trust that it preserves what was first written." A worry about translation is about the second. *Why:* arguing about the wrong claim wastes both people's time.

**Step 3: List the stated premise and supply the unstated one.** Make the key words match from line to line. *Why:* matching words show whether the pieces actually connect.

1. If a text reaches us only through a long chain of translations, each made from the one before, we can't trust it to preserve what was first written. *(unstated)*
2. The English Bible reaches us only through such a chain. *(stated, made precise)*
3. Therefore, we can't trust the English Bible to preserve what was first written.

**Step 4: Test validity.** Pretend 1 and 2 are true. Can 3 be false? No. **Valid.**

**Step 5: Test each premise.**

- Premise 1 is a reasonable worry. Errors could pile up in such a chain, as in the children's game of whispering a message around a circle. Grant it for now.
- Premise 2 is **false**. Translators of the major modern English Bibles work with Hebrew, Aramaic, and Greek texts. Some revise an earlier English version, but they check it against those languages. You can confirm this in the preface of each of your two translations.

**Verdict:** valid but unsound.

**What this does not show:** that the Bible is trustworthy. It shows only that *this* reason for distrust fails. Your friend might next ask how accurately the Hebrew and Greek texts were copied. That is a different argument, and it needs its own two tests.

---

### Worked Example 2: Paul Argues in a Letter

In 1 Corinthians 15, Paul answers people who say there is no resurrection of the dead. Verse 13 (World English Bible) says: "But if there is no resurrection of the dead, neither has Christ been raised." Verse 20 adds: "But now Christ has been raised from the dead."

**Step 1: Read the connectors.** "If" opens a dependent clause. Paul is not claiming that clause by itself. He is claiming the whole *if–then* link, so the whole link is **one premise**.

**Step 2: Number the lines.**

1. If there is no resurrection of the dead, then Christ has not been raised.
2. Christ has been raised.
3. Therefore, it is not true that there is no resurrection of the dead.

*Why line 3 is worded this way:* it directly answers the people Paul names in verse 12.

**Step 3: Test validity.** Suppose line 1 is true and line 3 is false, so there really is no resurrection. Then line 1 says Christ was not raised, which contradicts line 2. No escape exists. **Valid.**

**Step 4: Test the premises.** Christians confess line 2. A skeptic denies it. The validity check cannot settle that dispute. Line 2 needs its own support, and Paul offers some earlier in the chapter (verses 3–8).

**The lesson:** validity tells you where to look. Anyone who rejects Paul's conclusion must reject at least one of his premises.

---

### Faded Example: Suffering and God

**The opinion:** "There can't be an all-powerful, all-knowing, perfectly good God. Just look at all the suffering."

This is a serious objection, and it deserves its strongest form. Here is a partly built version:

1. __________________ *(unstated)*
2. There is suffering.
3. Therefore, there is no God who is all-powerful, all-knowing, and perfectly good.

> [!question] Faded Step 1  
> Write premise 1 so that the argument is valid.

> [!check]- Answer & Why  
> **"If there were such a God, there would be no suffering."**
>
> With line 2, this forces line 3. If such a God existed, there would be no suffering. But there is suffering. So there is no such God. The missing premise has to link *God* to *suffering*, because line 2 speaks only of suffering and line 3 speaks of God.

> [!question] Faded Step 2  
> Which premise could a Christian reasonably dispute, and why?

> [!check]- Answer & Why  
> **Premise 1.** A good being might permit some suffering for a good enough reason. In Genesis 50:20, Joseph says that what his brothers meant for evil, God meant for good.
>
> Premise 2 is very hard to deny, and denying it would ignore what people actually endure. So the first version can be valid and still fail on premise 1, if God could have such a reason.

> [!question] Faded Step 3  
> A thoughtful objector now repairs the argument to allow for good reasons. Write the new premises 1 and 2. Is the new version valid? Where does the disagreement now lie?

> [!check]- Answer & Why
>
> 1. If there were such a God, there would be no suffering that he lacks a good enough reason to permit.
> 2. There is some suffering that such a God would have no good enough reason to permit.
> 3. Therefore, there is no such God.
>
> It is **valid**, by the same shape as before. A Christian may well accept premise 1, so the disagreement moves to **premise 2**.
>
> Answering the first version did not finish the discussion. Premise 2 needs careful reasons on both sides. Joseph's story shows one case where a good purpose was present. By itself it does not show that every case has one.

---

### First-Principles Mechanism & Misconceptions

#### Why two tests?

Validity is about the **connection** between statements. Truth is about whether each statement **matches reality**. You can have either without the other.

Soundness joins them, and that is why it delivers a guarantee. Validity rules out "true premises with a false conclusion." If the premises are in fact true, the only option left is a true conclusion.

These reliable shapes help. The letters are blanks you can fill with any statement or group.

| Shape | Verdict |
| --- | --- |
| All A are B. x is an A. So x is a B. | Valid |
| If P, then Q. P. So Q. | Valid |
| If P, then Q. Not Q. So not P. | Valid |
| If P, then Q. Q. So P. | **Invalid** |
| If P, then Q. Not P. So not Q. | **Invalid** |

Test the last row: *If a book is a Gospel, it is in the New Testament. Romans is not a Gospel. So Romans is not in the New Testament.* The premises are true and the conclusion is false.

#### Misconception 1: "A valid argument must have a true conclusion."

- **Predict:** Someone says, "I checked the logic and it's valid, so you have to accept the conclusion."
- **Refute:** The Genesis argument is valid, and Genesis is not a letter.
- **Repair:** Validity says only, "**If** the premises are true, the conclusion is true." You still owe the check on the "if."

#### Misconception 2: "If I defeat an argument, I've proved its conclusion false."

- **Predict:** You show a premise is false and announce, "So the conclusion is wrong."
- **Refute:** *All Bible books are letters. Romans is a Bible book. So Romans is a letter.* Premise 1 is false, yet Romans **is** a letter.
- **Repair:** Defeating an argument removes **one support**. To show the conclusion is false, you need a separate argument for that.

This applies in every direction. A skeptic who defeats a weak sermon illustration has not disproved the doctrine. A Christian who defeats a weak objection has not proved the faith.

#### Where the model breaks

- **Arguments that aim only at "probably."** "The clouds are dark, so it will rain" fails the escape test, since it might stay dry. It can still give a real reason. Much reasoning about history and daily life is like this, so "invalid" in this strict sense does not mean "worthless" there.
- **Words that change meaning.** *Every letter was sent by someone. Q is a letter. So Q was sent by someone.* It looks like a valid shape, but "letter" means two different things. Fix the meanings before testing the shape.
- **Sound but not yet known to be.** An argument may have true premises while you or your listener cannot yet tell. Saying "I don't know whether premise 2 is true" is an honest verdict.

---

### Contrasting Cases

| Argument | Premises true? | Conclusion true? | Valid? | Sound? |
| --- | --- | --- | --- | --- |
| **A.** All Bible books are letters. Genesis is a Bible book. So Genesis is a letter. | No | No | Yes | No |
| **B.** All Bible books are letters. Romans is a Bible book. So Romans is a letter. | No | Yes | Yes | No |
| **C.** If a book is a letter to a church, it is in the New Testament. Matthew is in the New Testament. So Matthew is a letter to a church. | Yes | No | No | No |
| **D.** If a book is a letter to a church, it is in the New Testament. Romans is in the New Testament. So Romans is a letter to a church. | Yes | Yes | No | No |
| **E.** All four Gospels are in the New Testament. Mark is one of the four Gospels. So Mark is in the New Testament. | Yes | Yes | Yes | **Yes** |

Compare **C and D**. They have the same shape. D *feels* fine because everything in it is true. C shows that the shape allows an escape, so D's premises never established its conclusion.

**Non-examples (not arguments):**

- "The Psalms have carried me through hard years." This is testimony about an experience. As worded, it offers no reason for a further claim.
- "Jonah fled because he did not want Nineveh spared." This uses "because" to **explain why** something happened (see Jonah 4:2). It is not trying to persuade you *that* he fled.

A connector is a clue, and the meaning decides.

---

### Exit Check (Unassisted Production)

Answer from memory, in writing, before opening any key.

> [!question] 1. Mechanism Recall  
> Define *valid* and *sound*. Then explain why a sound argument cannot have a false conclusion, while a valid one can.

> [!check]- Answer & Why  
> **Valid:** it is impossible for all the premises to be true and the conclusion false.  
> **Sound:** valid, and all the premises are true.
>
> A valid argument can end in a false conclusion if at least one premise is false, because validity only covers the case where the premises are true. Soundness adds that they *are* true, which leaves no way for the conclusion to be false.

> [!question] 2. Discrimination  
> Label each as *invalid*, *valid but unsound*, or *sound*.
>
> **(i)** If a passage is poetry, it may use word pictures. Psalm 23 may use word pictures. So Psalm 23 is poetry.
>
> **(ii)** All covenants in the Bible are between God and humans. Jacob and Laban made a covenant. So their covenant was between God and one of them only as God and human.
>
> **(iii)** All of Paul's letters in the Bible are in the New Testament. Philemon is one of Paul's letters in the Bible. So Philemon is in the New Testament.

> [!check]- Answer & Why  
> **(i) Invalid.** Every line is true, but a story may also use word pictures. That is an escape route. The shape is "If P, then Q. Q. So P."
>
> **(ii) Valid but unsound.** If all biblical covenants were between God and humans, then this one would pit God against a human party, which forces the conclusion that one of these two men was standing as God to the other. Premise 1 is false: Jacob and Laban's covenant was between two people (Genesis 31:44), with God called on as witness.
>
> **(iii) Sound.** The shape is valid and both premises are true.

> [!question] 3. Novel Transfer  
> Someone says: "Christianity must be true. Look at how much good Christians have done for the poor."
>
> Write it as numbered premises and a conclusion. Test validity, then each premise. State what your verdict does and does not show.

> [!check]- Answer & Why
>
> 1. If a belief has led its followers to do much good, that belief is true. *(unstated)*
> 2. Christianity has led its followers to do much good for the poor.
> 3. Therefore, Christianity is true.
>
> **Valid:** if 1 and 2 are true, 3 must be.
>
> **Premises:** Premise 2 has strong historical examples, even though Christians have also done harm. Premise 1 is **false**. People with beliefs that contradict each other have done much good, and contradicting beliefs cannot all be true.
>
> **Verdict:** valid but unsound. This does **not** show Christianity is false. It shows that this argument does not establish it. A conclusion you agree with gets the same tests as one you reject.

> [!question] 4. Spiral Link: Clauses and Connectors  
> 1 John 4:7 (World English Bible) includes: "let's love one another, for love is of God."
>
> Use the connector to find the conclusion and the stated premise. Supply the unstated premise. Is your argument valid?

> [!check]- Answer & Why  
> The connector **"for"** introduces a reason.
>
> 1. We should practice any quality that comes from God's own character. *(unstated)*
> 2. Love comes from God's own character. *(stated as "love is of God"; see also 4:8)*
> 3. Therefore, we should love one another.
>
> **Valid:** love is one of the qualities premise 1 covers. "Let's love" is an appeal, so it was reworded as "we should" to make it a statement.
>
> "We should do whatever is from God" would be too broad, since rain is from God and is not something we practice. Narrowing an unstated premise until it is believable is fair to the author.

---

### Retention Anchors

**Primitives**

- **Premise:** a statement offered as a reason.
- **Conclusion:** the statement the reasons are meant to support.
- **Valid:** true premises with a false conclusion is impossible.
- **Sound:** valid, plus all premises true.

**Causal edges**

- Opinion → find the conclusion → list the reasons → supply the unstated premise → fix the meanings of words.
- Then test the connection, then test each premise.
- Valid + true premises → true conclusion.
- Valid + false conclusion → at least one premise is false.

**Refuted misconceptions**

- ✗ "Valid means the conclusion is true." → Validity is conditional.
- ✗ "Defeating an argument disproves its conclusion." → It only removes that support.

**One question to carry:** *Does it follow, and is each reason true?*
