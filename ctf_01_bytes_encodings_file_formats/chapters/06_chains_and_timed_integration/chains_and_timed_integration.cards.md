---
deck: Learning::ctf_01_bytes_encodings_file_formats
tags: [weave, ch06]
status: draft
---

Q: [Ch6 / Peel Loop] A decoder returns without raising an error. Why is that not evidence the layer was correct?  
A: Many decoders accept inputs loosely, so "no exception" only shows the decoder could run, not that it should have.  
Extra: Confirm by re-identifying the output (signature row, alphabet, length rule) and checking it against the fingerprint.

---

Q: [Ch6 / Peel Loop] When you hit a new blob, what do you test first, and what comes after it?  
A: First the head for a signature row (magic bytes); only if none fires, the alphabet and length rows.  
Extra: Magic at offset 0 beats the extension and the `file` verdict, because the type lives in the bytes.

---

Q: [Ch6 / Peel Loop] Chains A and B used the same decoder code but different layer orders. What invariant does that enforce?  
A: Order is read from the artifact at each step and never assumed from a previous chain or a table.  
Extra: Re-identify after every peel; the table order is a ranking heuristic, not a proof.

---

Q: [Ch6 / Peel Loop] Why does a peel loop need both a depth guard and an entropy check?  
A: Without a depth guard it can spin forever on junk; without an entropy check it can keep "decoding" an unknown residue.  
Extra: Entropy near 8 with no row firing means a keyed or compressed residue: log it and stop.

---

Q: [Ch6 / Peel Loop] Why use `b64decode(..., validate=True)` on a suspected residue instead of the default call?  
A: The default silently discards non-alphabet characters, so garbage can "decode" and look like a success.  
Extra: Strict validation makes a wrong hypothesis fail loudly, which is exactly what a verifier should do.

---

Q: [Ch6 / Peel Loop] Why must you write the stop conditions and the re-triage trigger before running the first command?  
A: Once you are mid-chain, sunk cost distorts judgment, so limits chosen in advance are the only ones you'll honor.  
Extra: Typical limits: depth over 12, or no fingerprint after a pass, then restart from raw bytes.

---

Q: [Ch6 / Peel Loop] Why log depth, length and a sha256 prefix on every pass?  
A: It lets you retrace the exact path and detect a changed intermediate, so you can backtrack to a specific layer.  
Extra: Hashes and lengths from another tool version's run aren't trustworthy; re-record on your pinned image.

---

Q: [Ch6 / Ambiguity] Why is a hex-only string a fork between hex and base64 (and base32) rather than a single answer?  
A: Hex characters are a subset of the base64 alphabet, so a hex string is also a legal base64 alphabet string (if the length fits).  
Extra: The fingerprint says a decoder can run; only the output's printable ratio and structure say which should.

---

Q: [Ch6 / Ambiguity] A base64 string starts with M, N or O. What does that suggest, and why?  
A: It suggests the payload is digit text (hex-in-base64), because ASCII digits 0x30-0x39 encode to leading characters in that range.  
Extra: Treat it as a smell to verify by arithmetic and output inspection, not as proof.

---

Q: [Ch6 / Ambiguity] Why does a layer of XOR between two base64 layers force a 256-key search?  
A: XOR output leaves the base64 alphabet, so no alphabet test can identify the next layer, leaving only trying keys against a fingerprint.  
Extra: Pure base64 repetition stays in-alphabet and is cheap; any keyed layer breaks that.

---

Q: [Ch6 / Ambiguity] ROT13 was applied before percent-decoding and corrupted the data. What exactly went wrong?  
A: ROT13 rotated the `B` in `%7B` to `O`, which broke the escape sequence and left an invalid percent-encoding.  
Extra: Order errors usually show as a decoder error on the outer header, so a failure is evidence about order.

---

Q: [Ch6 / Ambiguity] Why can output entropy alone pass a wrong branch when the output is short?  
A: A short output caps the measurable entropy (55 bytes max about 5.78 bits), so a wrong decode can sit in the same range as a right one.  
Extra: Combine entropy with printable ratio, structure, and fingerprint, never entropy alone.

---

Q: [Ch6 / Ambiguity] A fingerprint test says a decoder can run. What additional evidence tells you whether it should have?  
A: The output itself: its printable ratio, whether it re-identifies against a signature row, and whether it parses.  
Extra: Rank candidates by length rule, alphabet, subset tightness, then output printable ratio.

---

Q: [Ch6 / Ambiguity] What are the stop-and-re-triage thresholds, and what do you do when one trips?  
A: 30 decoder calls, depth over 8, or 10 minutes without a new fingerprint; restart from raw bytes with a new hypothesis.  
Extra: Restarting with the same hypothesis only repeats the sunk cost.

---

Q: [Ch6 / Magic Audit] Why make a prediction before running CyberChef Magic?  
A: A prior prediction gives the tool something to be scored against; otherwise you only recognize its answer after the fact.  
Extra: Recognition is not retrieval, so skipping the prediction hides gaps in your own understanding.

---

Q: [Ch6 / Magic Audit] Contrast: when your hand-derived layer 1 and Magic's layer 1 disagree, what do you do?  
A: Stop trusting both and re-inspect the raw bytes with `xxd` first.  
Extra: A tool can print plausible output on the wrong guess, so disagreement is a signal to return to the bytes.

---

Q: [Ch6 / Magic Audit] Name the conditions under which Magic tends to fail, and why.  
A: Chains deeper than its search depth, ambiguous alphabets (hex vs base64), and keyed layers, because it is a heuristic search, not a proof.  
Extra: Those are the same cases where your ranking habit and keyed search matter most.

---

Q: [Ch6 / Magic Audit] Why do you keep a speed ledger of hand time versus tool time per encoding?  
A: It shows where the tool actually saves time versus where hand decoding is as fast, so you choose by evidence.  
Extra: The ledger records only runs you did; Magic output you didn't run is not a result.

---

Q: [Ch6 / Timed Triage] Why is "speed comes from memorising recipes" wrong for timed triage?  
A: Speed comes from a table mapping artifact features to a branch, plus cutting off sunk cost at a step's budget.  
Extra: Recipes fail on a new chain; a dispatch table plus budgets transfers.

---

Q: [Ch6 / Timed Triage] A hypothesis dies mid-drill. Why is re-triaging the correct move rather than a failure?  
A: Re-triage is the planned response to a dead hypothesis; logging the dead branch and restarting at S1 is the point of the drill.  
Extra: Digging past a step's budget is the actual failure.

---

Q: [Ch6 / Timed Triage] A blob is 434 characters of only `[0-9a-f]`, and `base64 -d` exits non-zero but still writes bytes. Which branch applies, and what is your evidence?  
A: The hex branch: all characters are in `[0-9a-f]` with even length, and base64's non-zero exit shows it hit invalid input.  
Extra: Verify by decoding as hex and re-identifying the output; the written bytes from base64 are an artifact of loose decoding.

---

Q: [Ch6 / Timed Triage] Bytes exist after the logical end of a file. Which branch applies, and how do you find the boundary?  
A: S5, carve by length fields: chunk lengths (PNG) or the EOCD record (ZIP) give the logical end.  
Extra: The physical end (the tail) differs from the logical end, and the difference is the hidden payload.

---

Q: [Ch6 / Timed Triage] A parser rejects a file or a CRC check fails. What does the failure tell you, and what is the repair rule?  
A: A failing CRC points at the changed field; repair by editing the fewest bytes (here exactly one) and validate with the parser.  
Extra: Edits beyond one field leave a CRC or parser mismatch, so the parser is the oracle.

---

Q: [Ch6 / Timed Triage] Why is scoring printable ratio a trap on text-armoured data?  
A: Armoured data (hex, base64) is printable by construction, so a high ratio says nothing about whether you decoded correctly.  
Extra: Score the printable ratio of the decoded output, not of an armoured layer.

---

Q: [Ch6 / Timed Triage] Why can a flag regex firing still be an unreliable stop?  
A: The flag test is a substring test, so it can fire on a container (such as a file with the flag inside a larger structure) rather than the final payload.  
Extra: Confirm the oracle on the intended layer, using a parser or fingerprint as well.

---

Q: [Ch6 / Unaided Transfer] Why can a drill with notes open produce inflated results?  
A: Open notes turn the task into recognition rather than retrieval, so it feels easy but doesn't show you can do it unaided.  
Extra: Only the blank rerun exposes the gap.

---

Q: [Ch6 / Unaided Transfer] Contrast the symptoms of a wrong or missing fingerprint versus a wrong layer order.  
A: A wrong or missing fingerprint yields unrecognisable output; a wrong layer order yields a decoder error on the outer header.  
Extra: This lets you diagnose which of the two you are dealing with instead of guessing.

---

Q: [Ch6 / Unaided Transfer] You miss twice in the same class of problem. Do you reread the text or redo something else?  
A: Revisit that unit's artifact, not its text.  
Extra: Rereading prose restores recognition; redoing the artifact tests retrieval.

---

Q: [Ch6 / Unaided Transfer] Why are Magic mode and `binwalk` never evidence that you understand a chain?  
A: They are fast verifiers that find answers for you, so a correct result shows the tool worked, not that you can identify and peel layers by bytes.  
Extra: Use them to check your hand-derived result, not to produce it.

---

Q: [Ch6 / Transfer] Given an unfamiliar file for CTF 02/03/04/08, what four-step method carries over from this chapter?  
A: Identify by bytes, peel layers one at a time, repair minimal bytes, and stop by the oracle (parser or flag regex).  
Extra: Every step is evidence-driven and bounded by a depth and time budget.

---

Q: [Ch6 / Transfer] You must write a peel loop for an unknown blob. What three guard conditions go in it before the decode logic?  
A: A depth cap, an entropy check that stops on near-8 flat data, and a fingerprint (or flag) test as the only success condition.  
Extra: Log depth, length and sha256 prefix each pass so you can retrace after re-triage.
