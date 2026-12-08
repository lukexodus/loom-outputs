---
deck: Learning::ctf_04_digital_forensics
tags: [weave, ch06]
status: draft
---

Q: [Ch06 / Login Records: wtmp/btmp] A `wtmp` file's size is not a multiple of 384. What is the correct next step?
A: Stop parsing with the 384-byte layout and re-triage the platform and record format.
Extra: [Inference] 384 bytes applies to x86-64 glibc; other platforms use different record sizes, so a remainder signals a layout mismatch.

---

Q: [Ch06 / Login Records: wtmp/btmp] Contrast `auth.log` timestamps with `wtmp` timestamps: what must you do before merging them?
A: Convert `auth.log` from local time with no year to UTC with an assumed year; `wtmp`'s `tv_sec` is already epoch UTC.
Extra: A missing year and an unknown zone make the `auth.log` time ambiguous until you anchor it against another artifact.

---

Q: [Ch06 / Login Records: wtmp/btmp] Why is disagreement between `auth.log` and `wtmp` treated as data rather than as an error to resolve?
A: Separate programs write separate logs, so a mismatch shows which writer saw or missed an event.
Extra: A gap in one source but not the other can point to selective deletion, a different writing path, or differing rotation.

---

Q: [Ch06 / Login Records: wtmp/btmp] Two rotated `wtmp` files have identical sizes. Why can't you conclude they hold the same logins?
A: Size reflects only record count, not record content, and the fields can differ.
Extra: Compare contents (hashes, parsed records), because tampering can overwrite records in place without changing length.

---

Q: [Ch06 / Login Records: wtmp/btmp] You parse a `wtmp` record with type 8. What event does it represent, and how does it pair with type 7?
A: Type 8 is a logout; pair it with the earlier type 7 login for the same session to bound its duration.
Extra: A type 7 with no matching type 8 means the session was still open, ended abnormally, or fell outside the window.

---

Q: [Ch06 / Login Records: findings rule] Name the four parts every login-record finding must carry.
A: A claim, a supporting artifact, a falsifying artifact, and a window.
Extra: The falsifier and window make the claim testable and scoped, so it cannot silently overreach.

---

Q: [Ch06 / Login Records: transfer] You are given a retired practice image and want login evidence. What do you do before any analysis, and why?
A: Check the file sizes against the record layout and state the coverage window, because retention of `wtmp`/`btmp`/`auth.log` is unconfirmed.
Extra: Without that check you can't tell whether silence means "nothing happened" or "nothing retained."

---

Q: [Ch06 / Shell History] Why does a process killed with SIGKILL leave no `.bash_history` line for its commands?
A: Bash holds history in memory and only writes it to the file at exit, and SIGKILL skips that write.
Extra: The same loss happens on a crash or when `HISTFILE` is overridden, giving "no line, no file."

---

Q: [Ch06 / Shell History] Why can't `.bash_history`'s mtime tell you when a given command ran?
A: The mtime is only the last write to the file, not a per-command timestamp.
Extra: Per-command times exist only if `HISTTIMEFORMAT` was set beforehand, so it is the setting, not the file time, that decides this.

---

Q: [Ch06 / Shell History] If `HISTFILESIZE` is smaller than the existing history file, what happens on the next write, and what does that imply for your analysis?
A: Old lines are truncated away, so the file can be missing earlier commands that were once recorded.
Extra: A short history file is not proof of a short history; the user-controlled settings can destroy older lines.

---

Q: [Ch06 / Shell History] Two shells overlap in time. In what order do their commands appear in `.bash_history`?
A: Order follows when each session exited, not when it started.
Extra: Because history is flushed at exit, interleaved sessions can make the file order misleading as a timeline.

---

Q: [Ch06 / Shell History: transfer] The history file's mtime predates the incident window. Where should you pivot, and why?
A: Pivot to persistence locations (cron, systemd units, `authorized_keys`) and auth logs rather than reading more history.
Extra: A file untouched during the window can't contain the window's commands, so more reading yields nothing new.

---

Q: [Ch06 / Persistence] Why is checking cron, systemd units, and `authorized_keys` a tractable approach to persistence rather than an open-ended hunt?
A: Persistence lives in named, finite locations the system itself consults.
Extra: Each location has a defined file or directory, so you can enumerate and compare it against a baseline.

---

Q: [Ch06 / Persistence] A persistence file's mtime looks old. What cross-check should you run on a real image before trusting it?
A: Compare mtime against ctime for the same file.
Extra: mtime can be set by the user, while ctime updates on inode changes and is harder to forge, so a mismatch is a flag.

---

Q: [Ch06 / Shell History: boundary] How should you word a negative result when you find no evidence of a command in the history?
A: Scope it: "not in this file, this directory, this image."
Extra: Absence is bounded by what was searched and what the system retains, never universal.

---

Q: [Ch06 / Shell History: boundary] Observations about history behavior were made on bash 5.2.21 / Ubuntu 24.04.5. What should you do on a different target?
A: Re-run the behavior checks on the target's own bash version.
Extra: History flush and filtering behavior can vary across versions, so a result from one build isn't a guarantee.

---

Q: [Ch06 / Access Logs] An access-log row shows status 206 with a small bytes-sent value. Why does that number understate a full file transfer?
A: A 206 answers a Range request, so the bytes cover only one slice of the file.
Extra: To estimate total transfer you need to sum the slices or find the full-size reference, not read one row.

---

Q: [Ch06 / Access Logs] What does the bytes-sent field actually measure, and what does `-` mean there?
A: It measures the response body bytes for that one response; `-` means no body was sent.
Extra: It excludes headers and covers only one request, so it isn't a running total of data leaving the server.

---

Q: [Ch06 / Access Logs: LFI] An LFI page pastes a target file into its HTML response. Why is the bytes-sent value not the file's size, and how do you correct for it?
A: The bytes equal page overhead plus the file content; read a baseline request to measure the overhead and subtract it.
Extra: The subtraction only works if the overhead is constant between the baseline and the exfiltration requests.

---

Q: [Ch06 / Access Logs] Why does the `%t` timestamp need an offset before you merge it with UTC artifacts?
A: `%t` records local server time with a zone offset, not UTC.
Extra: An independent anchor, such as the NTFS UTC modified time of the log file, can confirm the offset you assume.

---

Q: [Ch06 / Access Logs] Contrast the client address column behind a proxy versus a direct connection.
A: Behind a proxy it identifies the proxy, not the real client; directly it identifies the connecting host.
Extra: Treat it as evidence about the proxy until `X-Forwarded-For` or the proxy's own log names the real client.

---

Q: [Ch06 / Access Logs] Why can compression undermine using bytes-sent as a measure of exfiltrated content?
A: The logged bytes count the compressed body, which differs from the original content size.
Extra: The ratio depends on the content, so you can't convert back to the original size without knowing the compression.

---

Q: [Ch06 / Access Logs] What does a log row prove about exfiltration, and what does it never prove?
A: It proves the server sent bytes; it never proves anyone received or kept them.
Extra: Network loss, aborted connections, or a discarded response all leave the same row, so reception needs a separate artifact.

---

Q: [Ch06 / Access Logs: boundary] The default combined log format omits request bodies and the Range header. How does that limit a finding?
A: You can't see what was uploaded or which byte range was requested, so claims about content or slices stay unsupported.
Extra: You must look elsewhere (app logs, proxy logs, packet capture) or state the limitation in the finding.

---

Q: [Ch06 / Access Logs: transfer] You searched an access log for 206 rows and found none in the rotated window. How do you report it?
A: As a scoped result: "no 206 rows in this log, for this window."
Extra: It is a legitimate finding, but rotation limits coverage, so it can't rule out range-based transfer outside the window.

---

Q: [Ch06 / Cross-cutting] Why do rotation, retention, and separate writers all point toward stating a coverage window in every finding?
A: Each limits what a source can show, so a claim is only valid inside the period and scope the source actually covers.
Extra: Stating the window turns a vague absence into a checkable, falsifiable result.
