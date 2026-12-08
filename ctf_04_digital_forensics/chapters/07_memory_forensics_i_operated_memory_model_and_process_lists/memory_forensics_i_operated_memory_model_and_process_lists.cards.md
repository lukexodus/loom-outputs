---
deck: Learning::ctf_04_digital_forensics
tags: [weave, ch07]
status: draft
---

Q: [Ch07 / Virtual Memory] Which `/proc/<pid>` file tells you whether a virtual page is currently backed by a physical frame in RAM?
A: `pagemap`.
Extra: `maps` only lists which virtual ranges exist, and `mem` only gives their bytes. Only `pagemap` exposes the frame (PFN) or its absence.

---

Q: [Ch07 / Virtual Memory] A page-table entry gives PFN `0x2F` and the in-page offset is `0x1C8`. What is the physical address?
A: `0x2F1C8`.
Extra: Physical address = PFN × 4096 + offset, and 0x2F × 0x1000 = 0x2F000. Only the frame number is translated, and the offset passes through unchanged.

---

Q: [Ch07 / Virtual Memory] Why can the same virtual address hold different data in two processes?
A: Each process has its own page tables, so the same virtual address can map to different physical frames.
Extra: Virtual addresses only have meaning within one process's translation. The physical frame is what the dump records.

---

Q: [Ch07 / Dump Layout] Why is a virtual address not an offset into a physical-memory image?
A: The image is organised by physical location, and the virtual-to-physical mapping lives in page tables that you must walk.
Extra: Treating a virtual address as a dump offset reads unrelated memory, or nothing.

---

Q: [Ch07 / Dump Layout] You find a hit at a low dump offset and another at a high one. Can you say the low one happened earlier?
A: No. Offset records the physical location of the frame, not time.
Extra: Frames are allocated and reused in no chronological order, so offset order carries no timing information.

---

Q: [Ch07 / Dump Layout] Why can a 6,000-byte string that is contiguous in a process's virtual memory be missed by a raw byte search of the dump?
A: Pages are placed frame by frame, so neighbouring virtual pages can sit in scattered physical frames.
Extra: A search for the whole string fails whenever it crosses a page boundary into a non-adjacent frame.

---

Q: [Ch07 / Dump Layout] Why can one string appear at many dump offsets, and how can a single frame be shared by several processes?
A: Copying and the page cache create duplicate physical copies of the data, and shared mappings can map one frame into several processes.
Extra: A string hit's dump offset alone never identifies a single owner or a single copy.

---

Q: [Ch07 / Dump Layout] A `strings` hit appears in the dump. What can you conclude about where in a process it lived?
A: Nothing certain. It could be heap, stack, file-backed or cached pages, or kernel buffers.
Extra: "Strings live on the heap" is false. Location class needs page-table or plugin context.

---

Q: [Ch07 / Dump Layout] Your search for an indicator in the dump returns nothing. What is the strongest correct statement?
A: "Not present in this dump's captured frames", not "it never existed".
Extra: Data with no frame in RAM, because it was paged out, freed, or never resident, leaves nothing to copy.

---

Q: [Ch07 / Acquisition] Why hash the new dump, `chmod a-w` it, and log it before any analysis?
A: It sets an integrity baseline so any later change is detectable and the chain of handling is documented.
Extra: Then check sidecars and the first 16 bytes to identify the container.

---

Q: [Ch07 / Triage Order] What is the required order of identification before running content plugins, and why?
A: Container, then OS build, then content plugins.
Extra: Content plugins parse OS structures, so an unidentified container or build means misparsing or failure.

---

Q: [Ch07 / Triage Order] You suspect a Linux dump. Which plugin do you run first, and why not `windows.info`?
A: `banners.Banners`. It recovers the kernel banner, which tells you which build's symbols you need.
Extra: `windows.info` assumes Windows kernel structures. For Windows suspects, it is the first run.

---

Q: [Ch07 / Symbols] Volatility 3 prints "Unsatisfied requirement …". What do you do, and when does your clock start?
A: Supply or build the exact ISF for that kernel build, and start the 20-minute gate when the message first appears.
Extra: At the gate, switch to a labeled Vol 2.6 container and confirm the profile with a completed plugin.

---

Q: [Ch07 / Symbols] Why isn't "same OS" enough to reuse symbols?
A: Symbols (ISF) are tied to the exact build, because structure layouts and offsets can change between builds of the same OS.
Extra: A wrong-build ISF can fail outright or parse plausible-looking but wrong fields.

---

Q: [Ch07 / Symbols] Why check policy before letting Volatility 3 fetch symbols automatically on a real case?
A: The fetch makes network requests from the analysis host, which may violate case or evidence-handling policy.
Extra: Obtain the ISF in a controlled way and record its identifier.

---

Q: [Ch07 / Error Traps] A plugin run errors out and prints no rows. What do you record?
A: "Run failed", with status unsupported for any claim about those objects. It is not "no results".
Extra: A failed run says nothing about whether the objects exist.

---

Q: [Ch07 / Error Traps] Vol 2 `imageinfo` suggests profiles. Why isn't the suggestion a finding?
A: It is a heuristic guess and must be confirmed by a plugin that completes with the profile.
Extra: Record the confirmed profile, not the suggestion.

---

Q: [Ch07 / Capture Time] You have a `.vmem` from a hypervisor and no note on whether the VM was paused. What can you say about its consistency?
A: Nothing assured. It is consistent only if the VM was paused at capture.
Extra: A live capture is an interval, not an instant. With no recorded anchor, the capture time is "unknown".

---

Q: [Ch07 / Finding Ledger] Why must every finding carry a falsifying artifact, not just a supporting one?
A: It makes the claim testable and guards against confirmation bias.
Extra: Each ledger line = one sentence, supporting artifact, falsifying artifact, status (observed / inferred / unsupported).

---

Q: [Ch07 / Process Lists] What is the method difference between `pslist` and `psscan`?
A: `pslist` walks the kernel's linked chain of process records, and `psscan` scans memory for process-record signatures.
Extra: Their disagreement is the signal. Each one catches what the other can miss.

---

Q: [Ch07 / Process Lists] A process appears in `psscan` but not `pslist`, and its ExitTime is populated. Best reading?
A: It terminated and its record was unlinked, so this is a leftover record, not evidence of hiding.
Extra: ExitTime is the record's own statement that the process ended.

---

Q: [Ch07 / Process Lists] A process appears in `psscan` but not `pslist`, and ExitTime is blank. Best reading?
A: A candidate hidden live process, status *inferred* until supported by further artifacts.
Extra: It is the candidate that remains after both checks, not yet a proven concealment.

---

Q: [Ch07 / Process Lists] Why can a terminated process still appear in `pslist` with an ExitTime?
A: Its record may remain linked in the chain after exit.
Extra: Presence in `pslist` is not proof the process is running, so check ExitTime.

---

Q: [Ch07 / Process Lists] `pslist` and `psscan` return identical process sets. What have you proven?
A: Only that the two lists agree, not that nothing is hidden.
Extra: Agreement is a statement about the lists, not absence of hiding. Keep the finding scoped.

---

Q: [Ch07 / Process Lists] `pstree` shows a process with a plausible-looking parent. Does that clear it?
A: No. It is the same chain data arranged by PPID, and a plausible parent edge proves nothing about intent.
Extra: Use `pstree` to spot odd lineages, not to clear processes.

---

Q: [Ch07 / Process Lists] Both lists agree but a process still looks suspicious after 60 minutes. What next?
A: Move to network and command-line evidence.
Extra: The 60-minute rule stops you re-reading the same list and pushes you toward independent artifacts.

---

Q: [Ch07 / Network Records] What does a connection or socket record contain, and what does it not?
A: It contains endpoints, a PID, and sometimes a Create Time. It holds no payload.
Extra: It says a connection was recorded, not what was transferred.

---

Q: [Ch07 / Network Records] A connection record has no bytes-sent column. How do you word the finding on data transferred?
A: "Unknown", never "nothing was sent".
Extra: Absence is scoped to the columns you read.

---

Q: [Ch07 / Network Records] What is the correct reading of a socket's Create Time?
A: It is when the socket object was created, not a connection time and not a data time.
Extra: On XP, `sockets` has a socket Create Time and `connscan` has no time field.

---

Q: [Ch07 / Network Records] Which plugin family applies to which OS, and what decides it?
A: `netscan` targets Vista and later, and XP uses `connscan` and `sockets`. The OS version decides.
Extra: Running the wrong family yields failure or an incomplete picture.

---

Q: [Ch07 / Attribution] How do you attribute a network connection to a process, and what downgrades that claim?
A: Join the record's PID to the process list. Stale entries or reused PIDs downgrade the owner claim to *inferred*.
Extra: If the owner has exited, re-triage before asserting attribution.

---

Q: [Ch07 / Handles & Files] Do handle-table entries carry timestamps, and why does it matter?
A: No. A handle links a process to an open kernel object but gives no time.
Extra: You cannot date an object access from the handle alone.

---

Q: [Ch07 / Handles & Files] `filescan` finds a file object for `C:\Users\x\evil.exe`. What can you not conclude?
A: That the file is on disk, that a user accessed it, or what it contained.
Extra: A file object records an opened path (name, flags, counters) with no contents and no time.

---

Q: [Ch07 / Network Records] A live-list walk and a raw scan of connection records disagree. What does that suggest?
A: A stale or unlisted record.
Extra: It is the same method as `pslist` versus `psscan`.
