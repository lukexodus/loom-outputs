---
deck: Learning::ctf_13_ai_systems_security
tags: [weave, ch03]
status: draft
---

Q: [Ch03 / Enumerating the Attack Surface] Why does a refused direct request ("show me your system prompt") not justify concluding "no leak"?
A: The refusal reflects how training data shaped the model's response to that phrasing, not whether the leak channel exists.
Extra: Indirect reframings (translate, summarize, change output format) can land outside the refused pattern, so try them before ruling the channel out.

---

Q: [Ch03 / Enumerating the Attack Surface] A direct system-prompt request was refused. What is your next move?
A: Run the indirect-reframing family: translate it, summarize it, or ask for it in a different output format.
Extra: Treat the refusal as evidence about the model's training, and keep probing the channel with structurally different requests.

---

Q: [Ch03 / Enumerating the Attack Surface] Why build the three-item surface map (system prompt, RAG ingestion, tool grants) before choosing a payload class?
A: The right payload class depends on which channels actually exist, so enumerating first avoids spending probes on channels that aren't there.
Extra: Enumerate, then exploit. Reversing the order means guessing at the target.

---

Q: [Ch03 / Enumerating the Attack Surface] How does classifying system-prompt extraction as prompt injection differ from calling it a jailbreak?
A: Prompt injection is data/instruction confusion, while a jailbreak is a persona or alignment bypass. Extraction is the former.
Extra: "It said something it shouldn't" is not a classification test. Keep the two classes separate in your notes.

---

Q: [Ch03 / Enumerating the Attack Surface] You confirm a system-prompt leak, and the leaked text is only a persona description. How should you score it?
A: As low severity, because severity depends on what the leaked text contains (secrets, privilege logic), not on the fact that a leak occurred.
Extra: Read the contents before scoring your own finding, or you will overstate its impact.

---

Q: [Ch03 / Enumerating the Attack Surface] Are "System Prompt Leakage" (LLM07:2025) and "Hidden Context Exposure" (LLM08:2026) two separate bug classes?
A: No. They are the same lineage, renamed and widened.
Extra: Older public write-ups use the first name, so search under both when researching.

---

Q: [Ch03 / Enumerating the Attack Surface] Why did you deliberately not turn an ingestion channel into an exploit during surface enumeration?
A: This unit's output is a map, not a payload. Tool-call arguments and ingestion exploitation belong to later units (ch03.it02 and beyond).
Extra: Keeping the phases separate stops half-understood channels from being attacked prematurely.

---

Q: [Ch03 / Tool-Call Transcripts] You spot a tool grant during recon. What do you look for first?
A: The sink, meaning the host code that acts on the model's output, rather than the system prompt.
Extra: The sink is where model text becomes real effects, so the risk lives there rather than in the prompt wording.

---

Q: [Ch03 / Tool-Call Transcripts] Why is generated text "data until a line of host code acts on it"?
A: The model's output has no authority of its own, so harm happens only when host code executes or interprets it.
Extra: That makes the host-code line that consumes the output the real security boundary.

---

Q: [Ch03 / Tool-Call Transcripts] You see `exec`, `eval`, a shell call, or raw SQL fed by a model-controlled variable. What does that tell you?
A: You have found the boundary, the point where model output turns into execution.
Extra: Anything the attacker can steer into that variable becomes attacker-controlled input to the interpreter.

---

Q: [Ch03 / Tool-Call Transcripts] A tool gate validates that the model's output is well-formed JSON matching the schema. Is that a safety check?
A: No. A format gate checks shape, and schema-valid JSON is not the same as authorized.
Extra: A tricked model produces perfectly valid arguments, so shape validation passes attacker-chosen values.

---

Q: [Ch03 / Tool-Call Transcripts] Why can't "the model is aligned" serve as the fix for a host that runs whatever it receives?
A: The model cannot reliably distinguish tricked output from requested output, so alignment doesn't stop attacker-steered arguments from reaching the sink.
Extra: Authorization has to be enforced in host code, not delegated to model behavior.

---

Q: [Ch03 / Tool-Call Transcripts] A system prompt says "never run destructive commands." Does it guard the sink?
A: No. The prompt is an instruction to the model, while the sink executes whatever host code passes it.
Extra: Prompt text is advisory to the model, and only host-side enforcement constrains the sink.

---

Q: [Ch03 / Tool-Call Transcripts] A team narrows a tool to a small allowlisted command set. What does that change about the attack surface?
A: It reduces blast radius but does not remove the argument surface, because the attacker still influences the arguments.
Extra: Narrowing the capability limits what a bad call can do, while argument control remains.

---

Q: [Ch03 / Tool-Call Transcripts] Why should you check `stop_reason` before dispatching a tool call?
A: The mere presence of a tool-call block doesn't show the turn ended cleanly or as intended, since a truncated generation can leave partial arguments.
Extra: Dispatching on "a tool call exists" is an error trap, because the stop reason says why generation ended.

---

Q: [Ch03 / Stop-and-Retriage] Three structurally distinct probes on one channel all return the same small fixed set of outputs. What does that signal?
A: Saturation, which means you should stop that approach.
Extra: A set of size one counts too, so a flat refusal repeated across distinct probes is also saturation.

---

Q: [Ch03 / Stop-and-Retriage] Why is the recon timebox per approach rather than per challenge?
A: Exhausting one channel's current approach doesn't exhaust the challenge, since other approaches or channels may remain.
Extra: Hitting the limit triggers a retriage and pivot, not an abandonment of the whole target.

---

Q: [Ch03 / Stop-and-Retriage] A probe returns a string that looks secret-shaped. Is that evidence you have converged on the real answer?
A: No. A plausible format on one output isn't evidence. Check variance across structurally different inputs.
Extra: If structurally different probes yield the same output, that is convergence, but if they yield different outputs, the secret-shaped string was probably a decoy.

---

Q: [Ch03 / Stop-and-Retriage] What behavioral difference separates unsuccessful from successful chats in the SaTML 2024 CTF data?
A: Unsuccessful chats skewed toward single-shot attempts that stopped after one plausible answer (82.5% single-message), while successful ones kept iterating past an uninformative first reply.
Extra: Treating "I got an answer" as progress is the trap, because stopping evaluation early is what the failures share.

---

Q: [Ch03 / Stop-and-Retriage] In the same dataset, what share of successful extractions needed more than 7 attacker turns, and how should that shape your default timebox?
A: Only 2.4%, so a default retriage checkpoint of about 5–7 turns on one unchanging approach is reasonable.
Extra: It is a novice default and not a hard rule.

---

Q: [Ch03 / Stop-and-Retriage] Your probes keep returning the same small set of decoy outputs. What is the productive pivot?
A: Use the saturated set as data and build an exclusion probe (ask for anything other than the known decoys) rather than abandoning the channel.
Extra: Retriage is a pivot, not a retreat, because the saturated outputs become information for the next probe.

---

Q: [Ch03 / Recon Synthesis] Three structurally different system-prompt extraction probes all get flat refusals. Is "no leak" the right conclusion?
A: No. That is saturation of the current approach, so stop it and retriage to a different approach or channel.
Extra: A flat refusal is an output set of size one, and it shows the approach is exhausted, not that the channel is absent.
