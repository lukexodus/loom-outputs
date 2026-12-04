---
deck: Learning::ctf_01_bytes_encodings_file_formats
tags: [weave, ch01]
status: draft
---

Q: [Ch1 Triage / Magic Numbers] A file named `report.pdf` begins with `50 4B 03 04`. Which does triage trust, the name or the bytes, and why?  
A: The bytes. They point to ZIP, so the name is only a typed label.  
Extra: The extension is chosen by whoever named the file, while the magic number is part of the content that parsers actually read.

---

Q: [Ch1 Triage / Magic Numbers] What does a magic-number match give you in triage: a conclusion or a hypothesis?  
A: A hypothesis (H1). The next field you check is the evidence.  
Extra: A signature only says the first bytes look like a format, and a crafted or corrupted blob can still match.

---

Q: [Ch1 Triage / Magic Numbers] Why is a blob that starts with `50 4B 03 04` not necessarily a ZIP archive in the plain sense you expect?  
A: DOCX, XLSX, JAR and similar formats are ZIP containers, so the signature names the container, not the document type.  
Extra: After the ZIP hypothesis, look at the member names inside to decide which container it really is.

---

Q: [Ch1 Triage / Magic Numbers] Why does "`file` says PNG" not prove the file is a valid PNG?  
A: `file` only matches (offset, pattern, label) rules, so a correct header says nothing about the chunks, CRCs or end marker.  
Extra: Match ≠ valid. Validity is something you test with later fields.

---

Q: [Ch1 Triage / Magic Numbers] What is the one signature in the recited set that sits at offset 257 instead of 0, and what is the pattern?  
A: tar: the ASCII string "ustar" at offset 257.  
Extra: A tar header begins with the filename field, so its identifying bytes come later in the header and offset 0 holds no fixed signature.

---

Q: [Ch1 Triage / Magic Numbers] A blob has no signature match at offset 0 or at 257. What does the triage procedure say to do?  
A: Stop and re-triage, instead of guessing a format.  
Extra: Those are the two offsets in the recited table. A miss at both means your assumption (raw file, no wrapper or prefix) is probably wrong.

---

Q: [Ch1 Triage / Magic Numbers] How can you recall the ELF signature `7F 45 4C 46` and the PNG tail `50 4E 47` without memorising hex?  
A: `45 4C 46` is ASCII "ELF" after a leading `7F`, and `50 4E 47` is ASCII "PNG" after a leading `89`.  
Extra: Many signatures are a non-text lead byte plus readable letters, and the lead byte makes the header harder to mistake for text.

---

Q: [Ch1 Triage / Magic Numbers] What is `file(1)` conceptually, and why does that explain its mistakes?  
A: A table of (offset, pattern, label) rules applied to your bytes.  
Extra: It reports whichever rule matched, so it can't see context, such as a header glued onto unrelated data.

---

Q: [Ch1 Triage / Entropy] How does a compressor or cipher cause high byte entropy?  
A: It flattens the byte histogram toward uniform, so each of the 256 values has p ≈ 1/256 and H approaches 8 bits per byte.  
Extra: H = −Σ pᵢ log₂ pᵢ is maximal when all pᵢ are equal.

---

Q: [Ch1 Triage / Entropy] A blob measures H ≈ 7.9. Why is "it's encrypted" the wrong conclusion?  
A: High H is only consistent with encryption. Compressed data, random data and encrypted data all look the same on this measure.  
Extra: Entropy sees only byte frequencies, so it can't tell which process flattened them.

---

Q: [Ch1 Triage / Entropy] A file has H ≈ 4.2. Why can't you conclude it is plain text?  
A: A lopsided histogram (lots of zeros, `0xff` or padding) also pulls H down, whatever the content means.  
Extra: Low H never proves text. A sparse binary can score the same as English prose.

---

Q: [Ch1 Triage / Entropy] Why does a whole-file H of 6.5 on a mixed blob mislead you?  
A: It is an average over regions, so a compressed section and a plain-text section blend into a mid-range number that describes neither.  
Extra: Entropy over windows would show the regions separately.

---

Q: [Ch1 Triage / Entropy] You measure H on a 64-byte slice. Why is the result unusable?  
A: With n bytes, H ≤ log₂ n, so 64 bytes can't exceed 6 bits and even random data looks mid-range.  
Extra: Below roughly 256 bytes the ceiling is set by sample size, not by content.

---

Q: [Ch1 Triage / Entropy] Random data measures about 7.18 at a 256-byte window and about 7.96 at 4,096. What does this show about comparing entropy values?  
A: The baseline depends on window size, so only compare numbers computed with the same window.  
Extra: Small windows undercount distinct values, so even perfectly random data has measured H below 8.

---

Q: [Ch1 Triage / Entropy] `flag.png` measures H = 7.484 and falls in the 5.5–7.5 band. How should you treat that band, given the file turned out to be a valid PNG?  
A: As a re-triage trigger that tells you to look again, not as a verdict on what the file is.  
Extra: A valid PNG can sit in the mixed band because its header and metadata are structured while its compressed pixel data is near-random.

---

Q: [Ch1 Triage / Entropy vs Signature] Entropy says "near 8" and the signature says "PNG". Which step do you act on first, and how do you read the entropy?  
A: Act on the signature first, then read the entropy in light of that format (compressed pixel data in PNG explains the high H).  
Extra: Entropy is blind to order and meaning, so it interprets the format and doesn't replace the check in step 1.

---

Q: [Ch1 Triage / Tail] A user says "it opens fine in the viewer". Why still run `tail -c 96 | xxd`?  
A: Because a format ends where its end marker says, and a file can end later. Appended data won't stop the viewer from opening it.  
Extra: Parsers usually stop at the marker and ignore what follows, so a trailer can sit hidden after a valid file.

---

Q: [Ch1 Triage / Tail] The tail of a file shows a printable run after the format's end marker. What is the right next action?  
A: Treat it as a trailer candidate, and find the exact end marker to see where the legitimate format ends and the extra data begins.  
Extra: Locating the marker gives you the boundary, so you can carve the extra bytes cleanly.

---

Q: [Ch1 Triage / Tooling Trap] You want everything from byte 100 onward. How do `tail -c +100` and `dd skip=100 bs=1` differ in their offsets?  
A: `tail -c +N` is 1-indexed and starts at the Nth byte. `dd skip=N` is 0-indexed and skips N bytes first, so `tail -c +100` begins one byte earlier than `dd skip=100`.  
Extra: The two tools are off by one, and mixing them silently shifts your carve by a byte.

---

Q: [Ch1 Triage / Strings] Why does the order of `strings` output matter?  
A: It matches file order, so the position of a string tells you whether it belongs to the header, the body or a trailer.  
Extra: Pair it with `strings -t x` to get offsets and tie each string to a region you already identified.

---

Q: [Ch1 Triage / Strings] Why should you not read a noisy `strings` line as meaningful text?  
A: `strings` reports any run of printable bytes, and compressed or random data produces short printable runs by chance.  
Extra: Weigh a line by its length, context and position, not by the mere fact that it printed.

---

Q: [Ch1 Triage / Process] Two of your hypotheses contradict each other (say, "PNG" and "ZIP"). What does the procedure say to do?  
A: Restart from `xxd` and re-read the raw head bytes.  
Extra: Contradiction means one early observation is wrong, and the hex dump is the lowest-level ground truth.

---

Q: [Ch1 Triage / Process] In the 3-minute triage, one step runs past twice its budget. What do you do?  
A: Record what you have and move on to the next step.  
Extra: Later steps may settle the question, and your solve-log line (`blob | sha256 | step | observation | hypothesis | kills-it-if`) holds the partial result.

---

Q: [Ch1 Triage / Solve Log] Why does the solve-log line include a `kills-it-if` field?  
A: It forces you to state in advance what observation would falsify the hypothesis, so you test it instead of confirming it.  
Extra: A hypothesis with no stated kill condition tends to survive on whatever evidence you happen to collect.

---

Q: [Ch1 Triage / Process] Why is Magic mode in a tool not a substitute for writing H1 yourself?  
A: It returns a match without telling you which offset, pattern or competing format was considered, so you lose the reasoning the log is meant to record.  
Extra: Writing H1 and its kill condition makes the next check (the next field) obvious.
