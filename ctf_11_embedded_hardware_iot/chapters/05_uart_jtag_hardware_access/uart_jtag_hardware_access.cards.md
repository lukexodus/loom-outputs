---
deck: Learning::ctf_11_embedded_hardware_iot
tags: [weave, ch05]
status: draft
---

Q: [Ch05 / Finding UART: Pin roles] Whose perspective names the pins TX and RX, and how does that decide which adapter pin each one goes to?
A: The device's own. Device TX (out) goes to the adapter's RX, and device RX (in) goes to the adapter's TX.
Extra: Each side's output must land on the other side's input, so a straight TX-to-TX wire hears nothing.

---

Q: [Ch05 / Finding UART: Identifying TX] Why is the TX pad the one that shows a moving reading during boot?
A: It is the data line out of the device, so the boot log makes its voltage change while the other pads sit still.
Extra: Moving during boot means data out (TX). Steady means a rail or ground.

---

Q: [Ch05 / Finding UART: VCC] Why is a steady-rail pad (VCC) never wired to the USB-serial adapter?
A: The board already has its own supply. Tying a second source onto that rail risks the two supplies fighting or damaging something.
Extra: You only need GND, TX and RX for a console, so there is no reason to connect VCC.

---

Q: [Ch05 / Finding UART: Logic level] Why must you know the pad's rail voltage before connecting the adapter?
A: The adapter's HIGH level must match the pad's rail. A wrong HIGH level driven into a pin can damage it.
Extra: Measure the rail first and set the adapter to match, because there is no error message before the damage.

---

Q: [Ch05 / Finding UART: Continuity vs voltage] What does a continuity check on an unpowered board tell you that a voltage reading during boot does not?
A: Continuity shows what a pad is wired to, such as ground or a particular component. A boot-time voltage reading shows which pad is active.
Extra: Continuity needs no power and finds GND. Voltage needs a powered boot and finds TX and the rail.

---

Q: [Ch05 / Finding UART: Meter limits] Why can't a multimeter reading on a toggling data line be taken as that line's logic level?
A: The meter reports a blend of the HIGH and LOW states, which is not a true logic level.
Extra: Use the reading only to learn "this line moves". Take the rail voltage from a steady pad.

---

Q: [Ch05 / Finding UART: Finding RX] How is the RX pad identified, and why can't you rely on its idle voltage?
A: By elimination, once GND, VCC and TX are known. Its idle voltage varies from board to board, so it has no reliable signature.
Extra: That is why RX is the last pad you identify rather than the first.

---

Q: [Ch05 / Finding UART: Free path first] You find a public pinout for your router online. What should you do before trusting it, and why?
A: Check that the board revision matches, then confirm the pads with measurements (GND by continuity, TX by boot activity).
Extra: Pinouts are per revision. A pinout from the wrong revision costs time, and the measurement catches the mismatch.

---

Q: [Ch05 / Finding UART: Risk posture] Why is a researcher connecting 5 V directly to the pin not a safe default to copy?
A: It was one researcher accepting a specific risk. The safe default is to match the adapter's HIGH to the pad's rail.
Extra: Treat a documented risky choice as an accepted risk, not as a recommendation.

---

Q: [Ch05 / Baud & Framing: No clock] Why must both ends of a UART link agree on baud rate in advance?
A: UART has no clock wire, so each side independently decides how wide a bit slot is. Only a shared rate lines the slots up.
Extra: With no clock line, an agreed rate is the only synchronization there is.

---

Q: [Ch05 / Baud & Framing: Wrong-rate symptom] Why does a wrong baud rate produce junk instead of an error?
A: The receiver samples at the wrong moments and still decodes bytes. They are just different bytes, often ≥ 0x80.
Extra: UART has no mechanism to flag a timing mismatch, so you diagnose it by the pattern of junk.

---

Q: [Ch05 / Baud & Framing: Ladder design] Why is walking 115200 → 57600 → 38400 → 9600 a reliable method?
A: The rungs differ by at least 50%, so each one is either clearly right or clearly wrong, far outside the roughly ±5% tolerance.
Extra: The ideal tolerance is about ±5%, and real hardware may tolerate less `[Inference]`.

---

Q: [Ch05 / Baud & Framing: Triage] The terminal shows nothing at all. Why is changing the baud rate the wrong move?
A: A wrong baud rate still delivers bytes, as junk. Total silence means no signal is arriving, so check pins, GND and a TX/RX swap.
Extra: Junk means a timing problem. Nothing means a wiring problem.

---

Q: [Ch05 / Baud & Framing: Triage] Output is mostly readable with only sparse junk characters. Why is baud not the likely culprit?
A: A wrong baud rate corrupts nearly every character. Sparse junk points to noise or a poor cable.
Extra: The proportion of junk separates a timing fault from a signal-quality fault.

---

Q: [Ch05 / Baud & Framing: Frame check] Boot output is readable at one baud rate, but characters you type come back as junk. What should you check next?
A: The frame format, for example 8N1 versus 7E1.
Extra: The baud rate is already proven by the readable output, so the remaining mismatch is in the bits around each byte.

---

Q: [Ch05 / Baud & Framing: Boot stages] Text is readable at first, then turns to junk partway through boot. Why might repeating the ladder fix it?
A: Different boot stages can use different rates, so the stage that turns to junk may need its own rung.
Extra: Redo the ladder at the stage that fails, since a rate good for one stage says little about the next.

---

Q: [Ch05 / Baud & Framing: OS hint trap] The shell shows `console=ttyS0,115200` in `/proc/cmdline`. Why doesn't that prove the bootloader's baud rate?
A: It describes the kernel's console. The bootloader is an earlier, separate stage that may use a different rate.
Extra: Use it as a good first guess, not as evidence.

---

Q: [Ch05 / Baud & Framing: Cable trap] Why is plugging an RS232-level serial cable into a 3.3 V board a mistake?
A: RS232 levels swing far beyond 3.3 V, which can damage the board's pins. A 3.3 V board needs a logic-level adapter.
Extra: A cable that looks like a serial cable is not necessarily the right voltage standard.

---

Q: [Ch05 / Baud & Framing: Process] Before re-soldering when you get no readable text, what should you try first, and why?
A: Change the terminal settings (baud, then frame). They are free and reversible, while soldering is neither.
Extra: Exhaust the cheap software settings before touching the hardware.

---

Q: [Ch05 / JTAG/SWD: JTAG vs UART] Why is "JTAG is just UART #2" wrong?
A: JTAG controls the CPU hardware: halt, step, and read or write registers and memory. UART only converses with software that is already running.
Extra: UART needs cooperating firmware. A debug port does not.

---

Q: [Ch05 / JTAG/SWD: When to use] The firmware prints nothing but you need runtime values. Why does the debug port work where UART can't?
A: The debug port halts the CPU in hardware, so it needs no cooperation from the firmware.
Extra: If the firmware never prints, UART gives nothing to read, but a halted CPU still shows its state.

---

Q: [Ch05 / JTAG/SWD: Free vs real path] When you move from Renode emulation to a real board, what stays identical?
A: The GDB commands and workflow. Only the server behind the connection changes: Renode (`StartGdbServer 3333`) becomes OpenOCD plus an adapter.
Extra: Practice on the free path and the same debugging skills carry over to hardware.

---

Q: [Ch05 / JTAG/SWD: Attach check] What does a successful attach look like at the very start?
A: The CPU is stopped at its first instruction.
Extra: If the target is already running, the debug port is not halting it, so suspect the attach.

---

Q: [Ch05 / JTAG/SWD: ARM Thumb] Why does a return address in `lr` on Thumb code have its low bit set?
A: That bit is only a mode marker for Thumb. It is not part of the real address.
Extra: Mask it off before treating the value as an address.

---

Q: [Ch05 / JTAG/SWD: Leaf function] In a leaf function, why look in `lr` rather than at `$sp` for the return address?
A: A leaf function doesn't push `lr` to the stack, so the return address is still in `lr`.
Extra: The stack only holds the return address once something saves it there.

---

Q: [Ch05 / JTAG/SWD: Patching state] You write a register to change a value, but the code behaves as before. Why, and what do you do instead?
A: The code re-reads its own memory copy of the value, which overwrites your register write. Write the memory slot.
Extra: Change the copy the code actually reads, not a transient register.

---

Q: [Ch05 / JTAG/SWD: Renode pitfall] Why does letting Renode's console input close kill your GDB session?
A: Closing the console disposes the machine, and its GDB port goes with it.
Extra: Keep Renode's console input open for as long as GDB is attached.

---

Q: [Ch05 / Decision Procedure: Rung costs] Contrast the three acquisition rungs on cost and risk: blob-only, UART, JTAG/SWD.
A: Blob-only costs $0 with no bricking risk. UART is a cheap, low-risk, read-mostly probe. JTAG/SWD costs more and carries a real bricking risk.
Extra: Each step up the ladder buys more control at higher cost and risk.

---

Q: [Ch05 / Decision Procedure: Escalation rule] State the condition for climbing to the next hardware rung.
A: Escalate only when the current rung shows the goal unmet and evidence already exists that the next rung is viable, within the remaining timebox.
Extra: Otherwise stop, or retreat toward an alternate acquisition channel.

---

Q: [Ch05 / Decision Procedure: JTAG prerequisites] Why can JTAG stall completely even when you have the adapter and board in hand?
A: It needs both a matching OpenOCD target config and a found TAP. Missing either one stops it.
Extra: Hardware in hand is not enough, because the software side needs a matching config.

---

Q: [Ch05 / Decision Procedure: Misconception] IoTGoat is solved with no hardware at all. What misconception does that refute?
A: "JTAG is always strictly better." Sometimes the blob alone meets the goal at $0 with no bricking risk.
Extra: Judge a rung by whether it meets the goal, not by how powerful it is.

---

Q: [Ch05 / Decision Procedure: Transfer] You find a TAP on a TP-Link board but have no datasheet or target config. What does the rule say?
A: Don't escalate. A TAP alone is useless without a matching config, so stop or retreat to another acquisition channel.
Extra: The next-rung viability evidence is incomplete, so the escalation condition fails.

---

Q: [Ch05 / Decision Procedure: Transfer] A secured UART (the Keysight case) blocks you. Why isn't JTAG the obvious next step?
A: Getting past UART doesn't guarantee JTAG works, and no evidence says it is viable. The rule requires evidence before the move.
Extra: A failed rung is not by itself a reason to climb. It can be a reason to retreat.

---

Q: [Ch05 / Decision Procedure: Scope boundary] What does this procedure deliberately not decide?
A: Whether emulation could replace the hardware rungs, and how to weigh static, emulated and hardware approaches as peers. That comes in ch06.it01.
Extra: Here the ladder is hardware-centric. The wider comparison is a later synthesis.
