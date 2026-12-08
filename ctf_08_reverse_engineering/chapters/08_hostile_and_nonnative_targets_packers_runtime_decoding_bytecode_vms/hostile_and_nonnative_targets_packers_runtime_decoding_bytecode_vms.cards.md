---
deck: Learning::ctf_08_reverse_engineering
tags: [weave, ch08]
status: draft
---

Q: A binary has no sections, few strings, a tiny code area after the entry point, and a `UPX!` marker. What do you run first?
A: `upx -t`, then `upx -d`.
Extra: The static unpack is the cheapest reversible path and yields a clean file; dumping is the fallback.

---

Q: `upx -d` refuses, or its output will not run. What do you do instead?
A: Let the stub run, catch its last syscall, and dump the unpacked image.
Extra: A tampered file can break the static tool, but the stub still has to produce real code in memory to execute it.

---

Q: Why does a runtime dump succeed against a packer whose static unpacker is broken?
A: The stub must decompress the real code into memory before it jumps there, so the plaintext exists at that moment.
Extra: A packer can hide the file on disk, but not the code from the CPU.

---

Q: Nothing about a binary is recognisable. Which `strace` pattern signals unpacking?
A: A reservation `mmap` followed by `mmap`/`mprotect` pairs.
Extra: The stub reserves address space, fills it, then flips protections to make the image executable.

---

Q: Where do you read the unpacked image's start address and length?
A: From the arguments of the stub's reservation `mmap` (here `0x400000`, `929792`).
Extra: These are the exact bounds to dump, so you do not guess a size.

---

Q: How do you identify the original entry point (OEP) of the unpacked program?
A: It is where the first control transfer lands in the freshly mapped, executable range (here `0x401c90`, `_start`).
Extra: Everything before that transfer is stub bookkeeping; the program's logic starts here.

---

Q: Why is disassembling the stub a mistake when reversing a packed binary?
A: The stub is only a few KB of bookkeeping (decompress, map, jump), not the program's logic.
Extra: Your analysis effort belongs after the OEP, in the unpacked image.

---

Q: What counts as proof that your unpack is correct?
A: `upx -d` and the dump produce the same code bytes, and the program behaves identically on both.
Extra: Two independent methods agreeing rules out a corrupted dump or a bad static unpack.

---

Q: Why is output file size a poor check that an unpack succeeded?
A: Sizes differ across UPX versions (1,002,408 vs 1,006,877 here).
Extra: Compare code bytes and behaviour, which do not depend on the tool version.

---

Q: A binary has no `UPX!` marker. Does that mean it is not packed?
A: No. The marker is a convenience, not the definition of packed.
Extra: Rely on structure (no sections, few strings, tiny code area) and on the `strace` mapping pattern.

---

Q: A compare reads a stack or heap slot, and `.rodata`/`.data` hold no matching string. What does that tell you?
A: The secret is built at runtime.
Extra: Static searching cannot find a value the file never stores in the clear.

---

Q: How do you choose the breakpoint to capture a runtime-built secret?
A: Put a watchpoint on the slot to find the writer, then break on the first instruction after the writer loop's backward jump.
Extra: Plaintext is complete only after its last writer runs, so every buffer read has a timestamp.

---

Q: `strings` finds nothing for the expected secret. What can you conclude?
A: Only that it is not stored as a printable run, never that it cannot be produced.
Extra: The program can compute the bytes at runtime, which is exactly what the decode loop does.

---

Q: In the FactCheck challenge, why did dumping one instruction too early give a wrong result?
A: The last writer had not yet stored the final byte, so the closing `}` was missing.
Extra: Dumping mid-loop and guessing the tail has the same flaw, which is why you break after the loop.

---

Q: A counter is reset right after a decode loop exits. What does that suggest?
A: Another decode stage follows.
Extra: The first loop's output may be the second loop's input, so one breakpoint may not be enough.

---

Q: Why does treating a decoded blob as a single-byte XOR fail when the key depends on `i`?
A: A constant key cannot reproduce a per-position key, so only part of the output looks sane.
Extra: Read the loop body to recover the key expression, or let it run and dump the result.

---

Q: How do you confirm a recovered secret is right?
A: Use a pass/fail oracle, such as the exit status when you feed it back, not whether the text looks plausible.
Extra: Plausible text can still be truncated, off by one, or a suffix from another account's run.

---

Q: A writeup gives you the address of a decode loop. Why re-derive it yourself?
A: Addresses depend on the exact build, so confirm them with your own `objdump`.
Extra: The same applies to any handler fact you did not observe in your own run.

---

Q: How do you identify a bytecode target's runtime and which tool to open it with?
A: `file` plus the magic bytes name the runtime. Then use `dis` (same minor version), `javap -c -p`, or `monodis`.
Extra: Native disassemblers are authoritative for their format; decompilers are an optional convenience.

---

Q: Why is gdb the wrong tool for a Python or Java bytecode target?
A: The VM interprets the bytecode, so gdb shows the VM's own instructions, not the program's logic.
Extra: Read the bytecode listing, where the program's operations actually appear.

---

Q: What do you annotate when reading a bytecode listing, in place of registers?
A: A stack column tracking the operand stack after each instruction.
Extra: These VMs are stack machines, so the stack column is where the data flow shows up.

---

Q: Why can a decompiler give errors or misleading text on a target?
A: It selects its opcode table from the version label, so a version mismatch decodes opcodes wrongly.
Extra: This is also why `dis` must match the target's minor version, and why Debian 12's Python 3.11 can differ from a 3.12 listing.

---

Q: A decompiler fails on obfuscated bytecode. What is the fallback?
A: Stop after the 60-minute timebox and work from the disassembly listing.
Extra: The disassembly is always available because it makes no guess at source structure.

---

Q: You find ROT47 (a rotation over 94 characters) in the bytecode. What follows for the encoded flag?
A: The same function both encodes and decodes, so running it on the stored ciphertext gives the plaintext.
Extra: Rotating by 47 twice on a 94-character set returns the original character.

---

Q: Why does a single dispatch loop make static control-flow analysis of the native code useless?
A: Native control flow is identical for every program, so the program lives only in the bytecode data.
Extra: You must trace what the dispatcher executes, not read the CPU-level graph.

---

Q: What does the dispatcher's bounds-check constant tell you?
A: The size of the opcode table, meaning how many opcodes exist.
Extra: It tells you how many handlers to map before you can read a program.

---

Q: What do you log per dispatch, and how do you get instruction lengths from it?
A: Log (vpc, opcode, operand bytes), and read each length from the gap between successive vpc values.
Extra: Length is not encoded anywhere you can see, but the gaps in the trace give it for free.

---

Q: How do you reduce a long VM trace to something readable?
A: Spot the loop, annotate one iteration of the body once, then apply that to all iterations.
Extra: Backward slicing from the compare then exposes the transform (here an XOR whose key depends on the index).

---

Q: What is the limit of reading a VM trace?
A: It shows only the executed path; the fail and success code at `0x160` and `0x176` never appeared in the listing.
Extra: Re-trace with a different input if the check could branch.

---

Q: Why can `movsx` vs `movzx` on a byte read corrupt your reimplementation?
A: One sign-extends and the other zero-extends, so bytes at or above `0x80` become different values.
Extra: A decode that works for ASCII input can fail on high bytes if you pick the wrong one.

---

Q: An ELF's `main` is one indirect-jump loop over a data blob, and the compare reads a runtime buffer. Which technique do you apply first, and why?
A: Treat it as a custom VM: trace the dispatch (vpc, opcode, operands), then slice backward from the compare.
Extra: A break-after-decode alone misses the transform because it sits in the bytecode, not in native code.

---

Q: A decompiler fails on a Python bytecode file whose label says one version but your interpreter is another. What do you check first?
A: Whether the tool's version matches the file's, then fall back to `dis` on a matching minor version.
Extra: A mismatched opcode table produces errors or plausible-looking wrong text, so match the version before trusting output.
