## Quantifiers, negation, and implication

### Advance Organizer

**Where this fits.** Later in this book you will prove claims about algorithms, such as "for every input, the output is correct" or "some input makes this slow." To prove or refute a claim like that, you must know exactly what it takes to break it. This unit gives you the three tools for that: words for "all" and "some," a mechanical way to flip a claim into its opposite, and a precise reading of if-then.

**What you already have.** You already reason with if, then, and, or, and not in everyday speech: "If it rains, I bring an umbrella."

**The learning arc.**

1. We need the words for *all* and *some* first, because you can't flip a claim until you can see its parts.
2. Then we see why the *order* of those words matters.
3. Then we negate (flip) claims.
4. Last, we sharpen if-then into *implication*.

Two terms to pin down now:

- A **claim** is a sentence that is either true or false, never both.
- A **counterexample** is a single case that breaks an "all" claim.

> [!question] Entry Prediction  
> A shop sign says: **"All items in this shop are on sale."** You discover the sign is wrong. Which must you have found?  
> (a) No item in the shop is on sale.  
> (b) At least one item in the shop is not on sale.  
> Commit to an answer before opening the check.

> [!check]- Answer & Why  
> **(b).** The sign promised something about *every* item, so it takes only *one* item that isn't on sale to make it wrong. Option (a) says far more than "the sign is wrong." The sign would also be wrong in a shop where some items are on sale and some aren't. This is the core idea of the unit: breaking an "all" claim needs only one failure.

---

### Intuition to Formalism (Concreteness Fading)

#### Stage 1: A concrete room (all vs. some)

Four people arrive on a rainy day. We record who brought an umbrella:

| Person | Brought an umbrella? |
| --- | --- |
| Ana | ✓ |
| Ben | ✓ |
| Chloe | ✗ |
| Dev | ✓ |

Check two claims against the table:

- **Claim A:** "*Everyone* brought an umbrella." Scan the rows. Chloe fails, so Claim A is **false**. Chloe is a counterexample.
- **Claim B:** "*Someone* brought an umbrella." Ana succeeds, so Claim B is **true**. One success is enough.

#### Stage 2: The rule, in symbols

We give these two ideas names and symbols:

| Phrase | Symbol | Meaning | True when... | False when... |
| --- | --- | --- | --- | --- |
| **for all** | $\forall$ | every case works | no case fails | at least one case fails |
| **there exists** | $\exists$ | at least one case works | at least one case works | every case fails |

"There exists" means **at least one**, not "exactly one." If all four people had umbrellas, "someone brought an umbrella" would still be true.

> [!question] Checkpoint 1  
> In the table above, is "Someone did **not** bring an umbrella" true or false? Which case makes it so?

> [!check]- Answer & Why  
> **True.** Chloe did not bring one, and one such case is enough for "there exists." You have just seen something we will name in a moment: the flip of an "all" claim is a "some" claim.

---

#### Stage 3: Why the order of "all" and "some" matters

Three doors and three keys. A ✓ means that key opens that door.

|  | Door 1 | Door 2 | Door 3 |
| --- | --- | --- | --- |
| **Key 1** | ✓ | ✗ | ✗ |
| **Key 2** | ✗ | ✓ | ✗ |
| **Key 3** | ✗ | ✗ | ✓ |

Two sentences that use the same words in a different order:

- **Sentence X:** "For every door, there is a key that opens it." Door 1 has Key 1, Door 2 has Key 2, Door 3 has Key 3. **True.** In symbols: $\forall\,\text{door}\;\exists\,\text{key}$.
- **Sentence Y:** "There is a key that opens every door." Key 1 fails on Door 2, Key 2 fails on Door 1, and Key 3 fails on Door 1. No single key works everywhere. **False.** In symbols: $\exists\,\text{key}\;\forall\,\text{door}$.

**The rule:** read quantifiers left to right, because each one is chosen *after* the ones before it.

- In X, the key may change with the door, since the door is picked first.
- In Y, one key must be picked first and then survive every door.

Swapping the order changed a true claim into a false one.

> [!question] Checkpoint 2  
> Using the same table, say in plain words what "$\exists\,\text{door}\;\forall\,\text{key}$" claims, and whether it is true.

> [!check]- Answer & Why  
> "There is a door that every key opens." Door 1 is opened only by Key 1, Door 2 only by Key 2, and Door 3 only by Key 3, so no door is opened by all three keys. **False.** The first-picked item (the door) must hold up against *every* key, and none does.

---

### First-Principles Mechanism & Misconceptions

#### Why negation flips the quantifier

The **negation** of a claim is the claim that is true exactly when the original is false, in every possible situation. That is the test for any proposed negation.

Why the flip happens:

- An **"all" claim** is broken by one failing case. So its negation says a failing case **exists**: $\neg\forall$ becomes $\exists\neg$.
- A **"some" claim** is broken only when every case fails. So its negation says **every** case fails: $\neg\exists$ becomes $\forall\neg$.

Here $\neg$ is read "not."

#### Predict → Refute → Repair (misconception 1)

A tempting guess is that the negation of "Everyone brought an umbrella" is "Everyone did *not* bring an umbrella" (that is, $\forall$ stays $\forall$ and only the ending is negated).

> [!question] Predict  
> In the umbrella room (Ana ✓, Ben ✓, Chloe ✗, Dev ✓), the original claim is false. If the guess were a real negation, what truth value would it need? What truth value does it actually have?

> [!check]- Answer & Why  
> A real negation of a false claim must be **true**. The guess, "Everyone did not bring an umbrella," says nobody brought one. That is **false**, since Ana brought one. Original and guess are both false here, so they are not opposites. **Repair:** the correct negation is "*Someone* did not bring an umbrella," which is true here, as it must be. Negating the ending alone is not enough. The quantifier has to flip too.

**Boundary case.** In an *empty* room, "Everyone brought an umbrella" is true, because no one is available to be a counterexample. "Someone brought an umbrella" is false, because there is no success to point to. This is consistent with the rules in the table above.

---

#### The mechanical recipe for nested claims

1. Walk left to right. Swap each $\forall$ for $\exists$ and each $\exists$ for $\forall$.
2. Negate the claim at the very end.

**Worked Example 1.** Negate Sentence Y: "There is a key that opens every door," that is, $\exists\,\text{key}\;\forall\,\text{door}\;(\text{key opens door})$.

| Step | Action | Reason | Result |
| --- | --- | --- | --- |
| 1 | Swap first quantifier | "Some key works for all doors" is broken only if *every* key fails somewhere | $\forall\,\text{key}$ |
| 2 | Swap second quantifier | "Works for all doors" fails if *some* door escapes | $\exists\,\text{door}$ |
| 3 | Negate the ending | the final claim must now say the key *doesn't* open it | (key does **not** open door) |

**Negation:** "For every key, there is a door it does not open." Check against the table: Key 1 misses Door 2, Key 2 misses Door 1, and Key 3 misses Door 1. Every key has a door it misses, so the negation is **true**, which is right because Sentence Y was false.

**Faded Example 1.** Negate "Every student has a book they have finished," that is, $\forall\,\text{student}\;\exists\,\text{book}\;(\text{finished})$. Step 1 is done for you: the first quantifier becomes $\exists\,\text{student}$.

> [!question] Complete steps 2 and 3  
> What are the second quantifier and the ending, and what is the full sentence?

> [!check]- Answer & Why  
> Step 2: $\exists$ becomes $\forall$, giving $\forall\,\text{book}$. Step 3: the ending becomes "has *not* finished." Full sentence: "There is a student such that, for every book, they have not finished it." In plain words: some student has finished no book at all. The reason: one student with an empty record is enough to break "every student has finished something."

---

### Implication, Converse, and Contrapositive

#### Implication as a promise

**Implication** is the precise form of if-then. We write "if $P$ then $Q$" as $P \Rightarrow Q$, where $P$ and $Q$ are just names for two claims. Treat it as a promise: *"If you pass the exam, I'll buy you a coffee."*

| Pass ($P$)? | Coffee bought ($Q$)? | Promise kept? |
| --- | --- | --- |
| yes | yes | ✓ kept |
| yes | no | ✗ **broken** |
| no | yes | ✓ kept (I was just generous) |
| no | no | ✓ kept (nothing was promised) |

An implication is false in exactly one situation: **$P$ true and $Q$ false**. Otherwise it is true.

#### Converse and contrapositive

Starting from "if $P$ then $Q$":

- **Converse:** swap the two parts: "if $Q$ then $P$."
- **Contrapositive:** swap *and* negate both: "if not $Q$ then not $P$."

```mermaid
flowchart LR
  A["Original: if P then Q"] <-->|"always the same truth value"| B["Contrapositive: if not Q then not P"]
  A -.->|"truth value can differ"| C["Converse: if Q then P"]
```

The contrapositive is equivalent because it breaks in exactly the same single situation. It is false only when "not $Q$" is true and "not $P$" is false, which means $Q$ is false and $P$ is true. That is the same ($P$ true, $Q$ false) case that breaks the original.

#### Predict → Refute → Repair (misconception 2)

Take "If it rained, the street is wet." A tempting belief is that this also guarantees "If the street is wet, it rained."

> [!question] Predict  
> Find a situation where the original is true but the converse is false.

> [!check]- Answer & Why  
> A street-cleaning truck passes by on a dry day. The street is wet ($Q$ true), but it did not rain ($P$ false). The original promise is not broken, since it only speaks about rainy days. The converse is broken: the street is wet, yet it did not rain. **Repair:** an implication only controls what happens when $P$ is true. It says nothing about other causes of $Q$. Only the contrapositive, "if the street is not wet, it did not rain," is guaranteed.

---

#### Negating an implication that covers every case

**Worked Example 2.** Negate "Every ticket that is stamped is valid," that is, $\forall\,\text{ticket}\;(\text{stamped} \Rightarrow \text{valid})$.

1. Flip $\forall$ to $\exists$: *there is a ticket* for which the implication fails.
2. When does an implication fail? Only when its first part is true and its second part is false, as the promise table showed.

**Negation:** "There is a ticket that is stamped **and** not valid." That ticket is the counterexample, and it is exactly what a ticket inspector hunts for.

**Faded Example 2.** Negate "Every program that compiles runs without crashing." Step 1 is done: $\exists\,\text{program}$.

> [!question] Finish the negation  
> What follows "there is a program such that..."?

> [!check]- Answer & Why  
> "...it compiles **and** it crashes." The implication fails only when its first part holds and its second fails, so the counterexample has to satisfy both: compiles ($P$ true), crashes ($Q$ false). The wrong move would be "there is a program that compiles and runs without crashing," which negates only the ending and leaves the quantifier and the shape of the claim wrong.

---

### Contrasting Cases

| Original | Correct move | Tempting but wrong (non-example) | Why the wrong one fails |
| --- | --- | --- | --- |
| **Case 1.** Every ticket is valid. | Negation: some ticket is invalid. | Every ticket is invalid. | A mixed batch makes both the original and this false, so they are not opposites. |
| **Case 2.** Some student has finished. | Negation: every student has not finished (nobody finished). | Some student has not finished. | In a mixed class, both the original and this are true, so they are not opposites. |
| **Case 3.** There is a key that opens every door. | Negation: for every key, some door stays shut. | There is a key that opens no door. | It is far stronger than needed. A key missing just one door already breaks the original. |
| **Case 4.** If stamped, then valid. | Equivalent: if not valid, then not stamped (contrapositive). | If valid, then stamped (converse). | A valid ticket can be unstamped, for instance a free pass. The converse can fail while the original holds. |

Cases 1 to 3 differ in shape (one quantifier, the other quantifier, two nested). Case 4 shows the same discipline for implication. In each row, the wrong column is the version that changes the claim without changing it in the *opposite* direction.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Apply the two-step recipe to negate: "For every door there is a key that opens it." Then say which quantifier became which.

> [!check]- Answer & Why  
> "There is a door such that no key opens it" (equivalently, "for every key, it does not open that door"). The first quantifier $\forall$ became $\exists$, the second $\exists$ became $\forall$, and the ending flipped to "does not open." The reason is that a single door with no working key is the one thing that breaks "every door has a key."

> [!question] 2. Discrimination  
> Given "If a shape is a square, then it has four sides," which of these is equivalent to it, and which one is not even guaranteed to be true?  
> (i) If a shape has four sides, then it is a square.  
> (ii) If a shape does not have four sides, then it is not a square.

> [!check]- Answer & Why  
> (ii) is the contrapositive, so it is equivalent and true. (i) is the converse and is not guaranteed. A rectangle that is not a square has four sides, and that is a counterexample. Equivalence comes from sharing the single failing case, not from using the same words.

> [!question] 3. Novel transfer  
> Negate this three-level claim: "Every team has a player who scored in every game."

> [!check]- Answer & Why  
> Pattern: $\forall\,\text{team}\;\exists\,\text{player}\;\forall\,\text{game}\;(\text{scored})$. Swap each quantifier and negate the end: $\exists\,\text{team}\;\forall\,\text{player}\;\exists\,\text{game}\;(\text{did not score})$. In words: "There is a team in which every player failed to score in at least one game." Each swap reflects what it takes to break the matching part of the original. Even the best player on that team misses somewhere.

> [!question] 4. Spiral link (back to everyday if-then reasoning)  
> You know "If I get the job, I'll celebrate." (a) Tom celebrated. Can you conclude he got the job? (b) Tom did not celebrate. What can you conclude?

> [!check]- Answer & Why  
> (a) **No.** He may celebrate for other reasons. That would be treating the converse as if it were the original. (b) **Yes: he did not get the job.** That is the contrapositive at work: if there was no celebration, the promise's first part cannot have held. Everyday reasoning already uses these patterns, and now you can tell which direction is safe.

---

### Retention Anchors

**Lean primitives**

- $\forall$ ("for all") is true when no case fails and false when one case fails (a counterexample).
- $\exists$ ("there exists") means at least one case works. It is false only when every case fails.
- $P \Rightarrow Q$ is false in exactly one situation: $P$ true and $Q$ false.

**Causal edges**

- Order matters because quantifiers are picked left to right, so a later choice may depend on earlier ones.
- Negation flips quantifiers because breaking "all" needs one failure, and breaking "some" needs every case to fail.
- The contrapositive is equivalent because it fails in the same single case as the original. The converse fails in a different case.
- Negating "for all, if $P$ then $Q$" gives "there exists a case with $P$ and not $Q$."

**Refuted misconceptions**

- ✗ The negation of "for all, $P$" is "for all, not $P$." ✓ It is "there exists, not $P$."
- ✗ "If $P$ then $Q$" also guarantees "if $Q$ then $P$." ✓ Only the contrapositive, "if not $Q$ then not $P$," is guaranteed.
