---
deck: Learning::aieng_02_retrieval_and_grounded_generation_systems
tags: [weave, ch02]
status: draft
---

Q: [Ch02 / Block Model] Your pipeline must now ingest a new file format. What do you build so that downstream stages can stay the same?

A: A parser that outputs the same block record.

Extra: [Inference] The shared record separates format-specific parsing from chunking.

---

Q: [Ch02 / Block Model] A RAG system gives a wrong answer. What do you check before blaming retrieval or generation?

A: Whether the gold evidence span is present and correct in the parsed blocks.

Extra: [Inference] Retrieval over these blocks cannot recover evidence that the parser lost.

---

Q: [Ch02 / Block Model] A block's offsets are verified correct. Why can its content still be wrong?

A: Offsets locate text in a source. They do not show that extraction preserved its content or structure.

Extra: [Inference] A scrambled two-column extraction can have accurate offsets into the scrambled text.

---

Q: [Ch02 / Block Model] What two things must you state so that a source offset can be interpreted?

A: What it counts and which text it points into.

Extra: [Inference] Byte and character offsets can differ, for example on non-ASCII text in UTF-8.

---

Q: [Ch02 / Block Model] One block has range `[10, 25)` and the next has `[25, 40)`. Do they overlap?

A: No. A half-open range includes its start and excludes its end.

Extra: Position 25 belongs only to the second block.

---

Q: [Ch02 / Block Model] A Python parser advances `offset` by `len(line.strip())`. Why do later block ranges drift?

A: `strip()` removes surrounding whitespace, including newlines, so those characters are never counted.

Extra: The error is silent and carries into every later block.

---

Q: [Ch02 / Block Model] All the words of a PDF table were extracted. How do you check that its structure survived?

A: Compare the parsed output with the displayed page.

Extra: Successful text extraction can still lose rows, columns or reading order.

---

Q: [Ch02 / Block Model] A parser reports no problems. Why is that not proof that nothing was lost?

A: An empty problem report does not verify that the output is complete.

Extra: [Inference] A parser can only report failures that it detects.

---

Q: [Ch02 / Fixed Splitting] A chunk says "this limit does not apply," but the limit is defined in another chunk. What kind of damage is this?

A: An orphaned reference.

Extra: The pointer is present, but its target is not.

---

Q: [Ch02 / Fixed Splitting] Why can fixed-token splitting cut through any dependency in a document?

A: It counts tokens without reading what they mean or how they relate.

Extra: Boundary damage separates text that needs to be read together.

---

Q: [Ch02 / Overlap] Chunk size is 100 tokens and overlap is 20. Is a 21-token evidence span always intact in at least one chunk?

A: Yes, because `L ≤ O + 1`.

Extra: This assumes fixed windows with step `T = S − O`.

---

Q: [Ch02 / Overlap] Chunk size is 100 tokens and overlap is 20. What decides whether a 60-token evidence span stays intact?

A: Its position relative to the chunk boundaries.

Extra: This is the case `O + 1 < L ≤ S`.

---

Q: [Ch02 / Overlap] Chunk size is 100 tokens. Can any amount of overlap below 100 keep a 101-token span intact in one chunk?

A: No.

Extra: When `L > S`, no window is large enough to hold the span.

---

Q: [Ch02 / Structure-First] You reach a new heading while the open chunk holds body content. What should the chunker do?

A: Close the open chunk.

Extra: This stops one chunk from mixing two sections.

---

Q: [Ch02 / Structure-First] You reach a subheading while the open chunk holds only its parent heading. Should you close the chunk?

A: No. Keep the headings with the content that follows.

Extra: [Inference] Closing here would create a heading-only chunk with little usable evidence.

---

Q: [Ch02 / Structure-First] A prose paragraph is too big even for a fresh chunk. At what boundaries do you split it?

A: Sentence boundaries, packing sentences up to the budget.

Extra: A single sentence that is still too big stays whole and is flagged.

---

Q: [Ch02 / Structure-First] A code block exceeds budget `B` in the basic structural chunker, which has no code-specific splitting. What happens to it?

A: It stays whole and is flagged as oversized.

Extra: The flag needs handling, for example by splitting at function boundaries.

---

Q: [Ch02 / Structure-First] A section is 3,000 tokens and the budget is 400. Why is "one chunk per heading" the wrong rule?

A: Headings force cuts, but the token budget controls chunk size.

Extra: A long section needs several chunks.

---

Q: [Ch02 / Structure-First] A chunk fits your word limit. Why might it still exceed what the encoder accepts?

A: The encoder counts tokens, not words.

Extra: Measure the budget in the unit that the encoder uses.

---

Q: [Ch02 / Tables] A table must be split into row groups. What must travel with each group so its rows can be read alone?

A: The table's interpreting context: caption, headers and units.

Extra: Each data row still appears exactly once and in order, and blank cells stay marked.

---

Q: [Ch02 / Tables] Why is ordinary overlap unreliable for carrying a table header into later chunks?

A: Overlap copies neighboring text, which for a later chunk is usually more rows.

Extra: Repeat the header deliberately.

---

Q: [Ch02 / Tables] Users mostly ask about single items in a large table. Which representation should you consider?

A: Row-as-sentence.

Extra: [Inference] It puts an item's values next to their field names, but may be less suited to comparing many rows.

---

Q: [Ch02 / Tables] All table-chunker assertions pass. Which earlier stage could still have made the table wrong?

A: The parser.

Extra: The assertions check how the chunker handled its input, not whether that input matches the document.

---

Q: [Ch02 / Code] After splitting a source file, what test shows that no code was lost, added or reordered?

A: Joining the pieces rebuilds the source exactly.

Extra: [Inference] Passing this test does not show that the cuts fall at useful function boundaries.

---

Q: [Ch02 / Breadcrumbs] The query names a product that appears in a section heading but not in the chunk body. Which fix addresses this?

A: Add the heading path to the chunk's searched text.

Extra: Generic or wrong headings give little help or can mislead.

---

Q: [Ch02 / Breadcrumbs] Deleted files have different retention periods on Free and Enterprise. Why can't breadcrumbs resolve "How long are deleted files kept?"

A: The query does not say which plan it means.

Extra: A breadcrumb adds context to the chunk, not to the query.

---

Q: [Ch02 / Parent-Child] In parent-child retrieval, how do the roles of child and parent differ?

A: The child is matched and cited. The parent is read by the model.

Extra: The parent can restore conditions or references that are elsewhere in the same section.

---

Q: [Ch02 / Parent-Child] Three top-ranked children come from the same section. How many copies of its parent go into the prompt?

A: One.

Extra: Deduplicated parents are ordered by their best child hit.

---

Q: [Ch02 / Parent-Child] One document has two sections with identical heading paths. What goes wrong if the path is the parent key?

A: The two sections are merged into one parent.

Extra: Number repeated headings so each section has a distinct key.

---

Q: [Ch02 / Breadcrumbs] After you add a breadcrumb to a chunk's searched text, what should its source offsets point to?

A: The original source span, not the prefixed text.

Extra: The breadcrumb is added search context.

---

Q: [Ch02 / Chunk Records] After re-ingestion, how do you tell whether a chunk's content has changed?

A: Compare content-hash IDs.

Extra: To locate the text in the original, use the document version and source span.

---

Q: [Ch02 / ACLs] A document's permissions change but its text does not. What do you update, and what can you reuse?

A: Overwrite the chunk record and reuse its vector.

Extra: [Inference] Reuse assumes the embedded text and embedding model are unchanged.

---

Q: [Ch02 / ACLs] A document arrives with permission data missing. Should ingestion treat it as public?

A: No. Reject it.

Extra: Permissions come from the source system, never from guesses based on the text.

---

Q: [Ch02 / ACLs] An update to an indexed document is rejected. What must happen to its old chunk records?

A: They must not remain searchable.

Extra: [Inference] Old records could expose content under permissions that are no longer valid.

---

Q: [Ch02 / ACLs] Why apply permission filtering before top-k instead of after it?

A: [Inference] Unauthorized chunks would otherwise take top-k slots and could crowd out relevant permitted chunks.

Extra: No user may see a chunk that fails `can_read`.

---

Q: [Ch02 / Evaluation] How does evidence-intact rate differ from Recall@k?

A: Evidence-intact rate tests whether the chunks can hold the evidence. Recall@k tests whether retrieval brings it into the top `k`.

Extra: One evaluates what chunking made available, the other what retrieval selected.

---

Q: [Ch02 / Diagnosis] Evidence is not intact in any chunk. After confirming that parsing is correct, how do you tell a boundary miss from budget-driven fragmentation?

A: Check whether the required unit fits within the budget.

Extra: If it fits, the cut is a boundary miss. If it does not, the budget forces fragmentation.

---

Q: [Ch02 / Evaluation] Two chunkers are compared at `k = 3`, using 200-token and 800-token chunks. What must you report beside Recall@k?

A: Delivered tokens.

Extra: Equal `k` can give one system up to four times as much text.

---

Q: [Ch02 / Evaluation] A chunk passes the evidence-intact test, but its vector never represented the evidence. What input limit could cause this?

A: The encoder or its library truncated the chunk before encoding the evidence.

Extra: Check the length of the text actually sent to the encoder.

---

Q: [Ch02 / Evaluation] In parent-child retrieval, the child is ranked but the parent is read. Which text should you score for delivered evidence?

A: The text the model receives.

Extra: Apply the same scoring rule in every run being compared.

---

Q: [Ch02 / Diagnosis] The required evidence reached the model, but its answer is unsupported. Which stages do you inspect next?

A: Prompt assembly and generation.

Extra: [Inference] Based on observed patterns of LLM behavior, supplying the evidence does not guarantee a grounded answer.

---

Q: [Ch02 / Evaluation] You change chunk size and overlap together, and Recall@k improves. Why can't you credit chunk size?

A: Two variables changed, so their effects are mixed.

Extra: A fair comparison changes one variable at a time.
