---
deck: Learning::seceng_05_detection_engineering_and_incident_response
tags: [weave, ch01]
status: draft
---

Q: [Ch01 / Process creation] Why can a successful `execve` record appear without any new process being created by that call?
A: `execve` replaces the program inside the calling process. `fork` or `clone` is what creates a process.
Extra: The PID stays the same across `execve`, so one process can run several programs in turn.

---

Q: [Ch01 / Shell execution] In an interactive shell, `cd /tmp && ls | grep x` succeeds, with `ls` and `grep` as external programs. How many successful `execve` calls does this line cause, and why?
A: Two: one for `ls` and one for `grep`. `cd` is a built-in that the shell performs itself.
Extra: Counting `execve` events does not count typed lines or typed commands.

---

Q: [Ch01 / Clone records] A successful process-creating `clone` record shows `pid=800` and result (`exit`) `812`. Which PID is the child?
A: 812. The record's `pid` (800) is the caller, which is the parent.
Extra: `clone` can also create threads, so check its flags before adding a process node.

---

Q: [Ch01 / Event reassembly] Why must audit lines be grouped into events before you filter or count commands?
A: One event often spans several records, so a single line may hold only part of the evidence.
Extra: Records of one event share the time and serial stamp; across hosts, add the host name to the key.

---

Q: [Ch01 / Field namespaces] A parser merges all records of an event into one flat dictionary. Why can this corrupt the command's arguments?
A: `SYSCALL a0` and `EXECVE a0` collide: one is a raw system call argument, the other is the program's first argument string.
Extra: A field name has meaning only within its record type, so key fields by record type.

---

Q: [Ch01 / Hex encoding] An `EXECVE` record shows `a2=636174202F6574632F686F737473` without quotes. Does this show that the attacker obfuscated the argument?
A: No. The audit system hex-encoded it, here because it contains a space. It decodes to `cat /etc/hosts`.
Extra: This rule applies to text fields; an unquoted numeric field is not encoded text.

---

Q: [Ch01 / Audit rules] On an x86-64 host, why is an `execve` rule written only for `arch=b64` a coverage gap?
A: Programs making 32-bit system calls are not matched, so those executions go unrecorded by that rule.
Extra: Add the corresponding `b32` rule.

---

Q: [Ch01 / Rule keys] An event carries a key named for a suspicious behavior. What does the key alone establish?
A: Only which audit rule matched.
Extra: Whether it was an attack depends on the event's content and context.

---

Q: [Ch01 / Identity] A record shows `uid=0 euid=0 auid=1001 ses=7`. What does it indicate about the origin of this root activity?
A: It descends from a login by account 1001, then gained root identity. It was not a direct root login.
Extra: It does not show which human was at the keyboard or whether the account was stolen.

---

Q: [Ch01 / uid vs euid] A process shows `uid=1001 euid=0`. Which identity gets permissions checked, and which says whose process it is?
A: `euid=0` is used for permission checks; `uid=1001` says whose process it is.
Extra: Running a set-user-ID root program is one way to produce this split.

---

Q: [Ch01 / auid] Why does `auid` still identify the original account after `sudo`?
A: It is set at login and inherited by children; `sudo` changes `uid`/`euid` but not `auid`.
Extra: This traces the login account, while `ses` helps locate the particular login.

---

Q: [Ch01 / Unset auid] A web service started at boot spawns a command with `auid=4294967295`. What does that value tell you?
A: No login identity was recorded for this process chain. It says nothing about whether the command is benign.
Extra: A detection filtering out unset `auid` would hide commands run through exploited boot services.

---

Q: [Ch01 / comm vs exe] A process has a familiar `comm`, but you need to know which file was loaded and from where. Why is `comm` insufficient, and what should you check?
A: `comm` is a short, changeable name. Check `exe`.
Extra: A matching path still does not prove the bytes are the expected ones; compare the file hash.

---

Q: [Ch01 / argv] Why can a process's `argv[0]` claim to be one program while `exe` points to another?
A: The caller supplies `argv` separately from the file to execute.
Extra: Treat `argv` as the caller's claim, not as identification of the binary.

---

Q: [Ch01 / Hash blocklists] An attacker appends one byte to a blocked tool and it still runs. Why does an exact-hash blocklist miss it?
A: The bytes changed, so the hash changed, although the program's behavior did not.
Extra: A hash identifies exact bytes, not a tool or its behavior.

---

Q: [Ch01 / Gap vs loss] How does a coverage gap differ from event loss?
A: In a gap, no hook or rule selects the action. In loss, the event qualifies but there is no room to deliver it.
Extra: Gaps need better coverage; loss needs less volume, faster consumption, or more capacity for bursts.

---

Q: [Ch01 / Sensor tradeoffs] Why can adding broad, unfiltered rules make you lose evidence you were previously collecting?
A: They raise the event arrival rate. If it exceeds the read rate long enough, the buffer fills and events are dropped.
Extra: Check the sensor's loss counters after changing rules.

---

Q: [Ch01 / Absence of evidence] Host sensors show nothing, but an off-host flow record shows an outbound connection. What can you conclude?
A: The connection is visible from the network vantage point; which process made it is only inferred.
Extra: Treat "no host record" as "not seen" until you have shown the sensor would have seen it.

---

Q: [Ch01 / PID reuse] Why is a lookup such as `table[pid]` unsafe for building process trees?
A: PIDs are reused, so a newer process can overwrite an older one and receive the wrong links.
Extra: Identify a node by PID and start time, scoped to one host and boot.

---

Q: [Ch01 / Reparenting] A `fork` record shows PID 500 created PID 620. Later, 620 reports `ppid=1` after 500 exits. How should the tree represent this?
A: Keep 500 as the creator and record PID 1 as the current parent after adoption.
Extra: On Linux an orphan can also be adopted by a subreaper, so the new parent need not be PID 1.

---

Q: [Ch01 / Event order] Why can a child's `execve` have an earlier audit serial than the parent's `clone` record that created it?
A: A syscall record is produced as the call finishes, and the child can run before the parent's `clone` record is produced.
Extra: Serial order is not cause-and-effect order; use the parent and child identities to link them.

---

Q: [Ch01 / Missing links] During replay, a process appears with no record of its creation. How should you represent it?
A: Mark its creation as unseen. Do not present a guessed link as observed.
Extra: A later `ppid` shows a reported parent at that moment, which may not be the creator.

---

Q: [Ch01 / Reverse shell wiring] Why can a shell started after `dup2` remain connected to a remote peer through `execve`?
A: `dup2` redirects its standard streams to the connection, and `execve` normally preserves those file descriptors.
Extra: Descriptors marked close-on-exec do not survive.

---

Q: [Ch01 / Reverse shell boundary] A shell's fds 0, 1, and 2 are pipes, not sockets. Why does this not rule out remote control?
A: Another process can relay data between the pipes and a network connection.
Extra: Follow the other ends of the pipes rather than inspecting only the shell.

---

Q: [Ch01 / Socket ambiguity] A shell's standard stream is labeled "socket". What must you confirm before calling it a network reverse shell?
A: That the socket is actually a network connection and not a local link between programs.
Extra: **[Unverified]** Node commonly connects to its children with local sockets.

---

Q: [Ch01 / Lineage baseline] A web service spawns a shell. Why is this process tree alone insufficient to declare an intrusion?
A: Some services legitimately use shells; the lineage is anomalous only relative to that service's normal behavior.
Extra: Inspect the arguments, stream wiring, and connections to test the hypothesis.

---

Q: [Ch01 / Persistence] An intrusion process writes a new file, but nothing is known to read or trigger it. Why is persistence not yet established?
A: A return path needs a stored change, something that reads it, and a trigger that leads to code or access.
Extra: The file is still suspicious evidence; check configurations that could reference it.

---

Q: [Ch01 / File watches] A write watch fires on a startup configuration file. What does the hit not tell you?
A: What content was written, if any.
Extra: The watch records who opened the location for change, so inspect the file and compare it with a known-good copy.

---

Q: [Ch01 / Watch placement] Why watch a trusted reader's configuration rather than only the directories where payloads usually appear?
A: The launched program can be almost anywhere, but the reader must be directed to it.
Extra: Watches cover only listed paths, and only from the time they are loaded.

---

Q: [Ch01 / Log tampering] Audit hits stop after a rule is removed or the daemon is stopped. Why can you no longer treat the silence as evidence of inactivity?
A: The sensor may no longer be able to record the action.
Extra: Establish when coverage changed, and compare with sources forwarded off-host or observed independently.
