---
deck: Learning::linux_containers_cloud_ai_infrastructure
tags: [weave, ch00]
status: draft
---

Q: [Ch0 / Shell] Contrast the jobs of the terminal and the shell when you enter a command.
A: The terminal carries the text. The shell interprets it as a command line.
Extra: Starting programs and controlling hardware belongs to the kernel, which programs reach through system calls.

---

Q: [Ch0 / Shell] You install a newer tool earlier in `PATH`, but your open shell still runs the old copy. Why, and what fixes it?
A: The shell remembered the old location. Run `hash -r` or open a new shell.
Extra: First-match `PATH` search can be skipped when a location is already cached.

---

Q: [Ch0 / Shell] Why must `cd` be a shell built-in rather than a separate program?
A: A separate program runs in a child process, so it could change only the child's working directory.
Extra: The shell itself must change its own process state.

---

Q: [Ch0 / Disposable Lab] Why is a VM snapshot a weak backup, even though it lets you roll back?
A: It sits on the same disk as the VM, so losing that disk can lose both.
Extra: A snapshot protects against bad changes; a backup must also survive loss of the original storage.

---

Q: [Ch0 / Permissions] You own a file with mode `040`, and you also belong to its group. Can you read it through these bits?
A: No. As owner, only the owner bits apply, and they grant nothing.
Extra: The kernel selects one class (owner, else group, else others) and does not combine them.

---

Q: [Ch0 / Permissions] On a directory, what can you do with `r` but no `x`, compared with `x` but no `r`?
A: With `r` only, you can see names but not use them. With `x` only, you can use a name you already know but cannot list the directory.
Extra: Listing and traversal are separate permissions.

---

Q: [Ch0 / Permissions] A file is read-only to you, but you have `w` and `x` on its directory. Why can you still delete it?
A: Deleting changes the directory's list of names, not the file's contents.
Extra: A sticky directory such as `/tmp` adds an ownership restriction on deletion.

---

Q: [Ch0 / Permissions] A file is world-readable, yet a service user gets "Permission denied". What should you inspect next?
A: Every directory along the path, using `id <user>` and `namei -l <path>`, looking for the first missing `x`.
Extra: Access to the target depends on being able to traverse all its parents.

---

Q: [Ch0 / Users] Why can a newly created account end up owning a deleted user's leftover files?
A: Files store numeric IDs, not names, so reusing the UID matches the old ownership.
Extra: User names are labels mapped onto numbers.

---

Q: [Ch0 / Processes] How do `fork` and `exec` differ in their effect on process identity?
A: `fork` creates a child with a new PID; `exec` replaces the program while keeping the PID.
Extra: A shell commonly forks first so that `exec` replaces the child rather than the shell.

---

Q: [Ch0 / Signals] Why can a program save its work on `SIGTERM` but not on `SIGKILL`?
A: `SIGTERM` can be caught by a handler. `SIGKILL` is carried out by the kernel without running program code.
Extra: Send `SIGTERM` first when cleanup matters.

---

Q: [Ch0 / Signals] `kill 4210` returns status 0. What has and has not been established?
A: The signal was sent. The process has not been shown to have ended.
Extra: Verify with `ps`; the target may catch or ignore `SIGTERM`.

---

Q: [Ch0 / Signals] A process remains in zombie state after `kill -9`. Why?
A: It has already ended; its entry remains until the parent collects the exit status.
Extra: Fix or end the parent, not the zombie.

---

Q: [Ch0 / Exit Status] A shell reports status 143 for a command. Which ending does this suggest?
A: Termination by signal 15, `SIGTERM` ($128 + 15$).
Extra: A program can also exit with 143 deliberately, so use context to confirm.

---

Q: [Ch0 / Descriptors] Why does `cmd > log 2>&1` capture errors in `log`, while `cmd 2>&1 > log` may not?
A: `2>&1` copies where fd 1 points at that moment. In the second form, fd 1 has not yet moved to `log`.
Extra: Redirections are applied from left to right.

---

Q: [Ch0 / Pipes] In `build | grep warning`, why might error messages bypass `grep`?
A: The pipe connects only fd 1, while errors are normally written to fd 2.
Extra: `build 2>&1 | grep warning` sends both into the pipe.

---

Q: [Ch0 / Descriptors] Why can `sort data > data` destroy the input?
A: The shell empties `data` while setting up `>`, before `sort` runs.
Extra: Write to a separate file, then move it into place.

---

Q: [Ch0 / Proc] You delete a huge log, but disk space is not released. What is the likely cause?
A: A process still holds the file open.
Extra: Inspect `/proc/PID/fd/`; closing the descriptor or ending the process releases it once nothing else refers to the file.

---

Q: [Ch0 / Scripts] `file="my report.txt"`: why does `rm $file` differ from `rm "$file"`?
A: Unquoted, it becomes two arguments, `my` and `report.txt`. Quoted, it stays one.
Extra: Unquoted expansions are split and then pattern-expanded.

---

Q: [Ch0 / Scripts] Under `set -e`, why can `export token=$(false)` continue running?
A: The line takes its status from `export`, which succeeds.
Extra: Assign first, check the result, then export.

---

Q: [Ch0 / Scripts] In Bash's default mode with `set -e`, why can `x=$(false; echo ok)` succeed?
A: The command substitution does not inherit errexit, so `echo` runs and supplies status 0.
Extra: Check important commands explicitly, or understand the effect of `shopt -s inherit_errexit`.

---

Q: [Ch0 / Scripts] Why should a result consumed by others be written to a temporary file and moved into place last?
A: Readers do not see a half-written result at the final name.
Extra: Keep both paths on the same filesystem so the move is an atomic rename.

---

Q: [Ch0 / Scripts] Before `rm -rf "$dir"/*`, why is quoting `$dir` not enough?
A: If `dir` is empty, the target becomes `/*`.
Extra: Guard it, for example with `"${dir:?}"/*`, and check that the path is the intended one.

---

Q: [Ch0 / Scripts] A loop over `"$dir"/*.csv` processes a literal `*.csv` when no files exist. What prevents this?
A: Enable `nullglob`.
Extra: By default, Bash leaves an unmatched pattern unchanged.

---

Q: [Ch0 / CPU] Four equal CPU-bound tasks start together on two cores. What happens to each task's elapsed time compared with running alone?
A: It roughly doubles.
Extra: Each gets about half a core, assuming equal priority and no other bottleneck.

---

Q: [Ch0 / Memory] A process has a very large VSZ but a small RSS. Why is this possible?
A: It has set up much address space but occupies little RAM now.
Extra: RAM is typically assigned as reserved pages are first used.

---

Q: [Ch0 / Memory] `free` shows little free RAM but plenty of available RAM. Why is this not necessarily a shortage?
A: Much of the used memory can be reclaimed, such as page cache.
Extra: `available` is the better estimate of memory obtainable without swapping.

---

Q: [Ch0 / OOM] A process exits with status 137. What evidence distinguishes an OOM kill from another `SIGKILL`?
A: An OOM-killer entry in the kernel log that matches the process.
Extra: Status 137 identifies the likely signal, not who sent it or why.

---

Q: [Ch0 / Sockets] A service listens on `127.0.0.1:8080`. Why is a direct connection from another machine to this host's LAN address refused?
A: The socket accepts only the loopback address, so no listener matches the LAN address.
Extra: Binding to `0.0.0.0` accepts on all IPv4 addresses, subject to firewalls.

---

Q: [Ch0 / Addresses] Contrast `0.0.0.0` in a bind address with `0.0.0.0/0` in a route.
A: In a bind, it means all local IPv4 addresses. In a route, it means every IPv4 destination.
Extra: One selects where to listen; the other is the fallback for where to send.

---

Q: [Ch0 / Addresses] Is `10.0.0.70` inside `10.0.0.0/26`?
A: No. The block runs from `10.0.0.0` to `10.0.0.63`.
Extra: A `/26` leaves 6 host bits, giving $2^6 = 64$ addresses.

---

Q: [Ch0 / Routes] Routes exist for `10.0.0.0/8` and `10.1.0.0/16`. Which one handles `10.1.2.3`?
A: `10.1.0.0/16`.
Extra: The longest matching prefix wins.

---

Q: [Ch0 / TCP] What different first clues do "connection refused" and "connection timed out" give?
A: Refused means an active rejection came back. Timed out means no answer arrived in time.
Extra: A rejection can come from a firewall, not only from a missing listener.

---

Q: [Ch0 / DNS] You change a DNS record, but a client still reaches the old address. Why can this happen?
A: It may hold a cached answer whose TTL has not expired.
Extra: An already open connection can also keep using the old address beyond the TTL.

---

Q: [Ch0 / HTTP] A health script uses `curl URL` and passes even though the server returns 500. Why?
A: By default, receiving an HTTP error response does not make `curl` exit nonzero.
Extra: Use `--fail` to make HTTP error statuses fail the command.

---

Q: [Ch0 / Proxies] Why can a proxy make a connection error misleading?
A: The error may describe the proxy's connection to the destination, not yours.
Extra: Identify which machine generated the response before debugging the network path.

---

Q: [Ch0 / Python] After `b = a; b.append(4)`, where `a` is a list, why does `a` change too?
A: Both names refer to the same list.
Extra: Assignment does not copy an object.

---

Q: [Ch0 / Python] A function computes a total, but its caller receives `None`. What is a likely omission?
A: `return total`.
Extra: Reaching the end of a function without `return` gives `None`.

---

Q: [Ch0 / Python] Why put `try` inside a record-processing loop instead of around the whole loop?
A: A bad record can be handled while later records still run.
Extra: With `try` outside, an exception leaves the loop before the handler runs.

---

Q: [Ch0 / Python] Why can a catch-all `except` around record processing hide a programming error?
A: It treats bugs, such as a misspelled variable name, like bad input.
Extra: Catch the specific exceptions that invalid records are expected to raise.

---

Q: [Ch0 / HTTP Service] Shutdown works with Ctrl+C. Why must you still test it with `kill PID`?
A: Ctrl+C sends `SIGINT`, while `kill` sends `SIGTERM` by default.
Extra: Handling one signal does not handle the other.

---

Q: [Ch0 / HTTP Service] Why is `signal.signal(signal.SIGTERM, request_stop())` wrong?
A: It calls `request_stop` during registration instead of passing the function as the handler.
Extra: Pass `request_stop` without parentheses.

---

Q: [Ch0 / HTTP Service] A `SIGTERM` handler sets a flag, but `serve_forever()` keeps serving. Why?
A: `serve_forever()` never reads your flag.
Extra: A single-threaded service can loop on `handle_request()` and check the flag between calls.

---

Q: [Ch0 / HTTP Service] A loop calls `handle_request()` while the stop flag is false. Why set a server timeout?
A: So an idle server returns periodically and can check the flag.
Extra: Otherwise it can remain waiting until another request arrives.

---

Q: [Ch0 / Service Logs] Why should a service flush log messages sent to standard output?
A: Redirected output may be buffered, delaying messages or losing them on abrupt termination.
Extra: Flushing moves buffered output to the operating system promptly.

---

Q: [Ch0 / YAML] Why should the country code `NO` be quoted in YAML?
A: Some parsers read bare `NO` as Boolean false.
Extra: Quote values whose text must be preserved.

---

Q: [Ch0 / YAML] Why can a bare version `1.10` become a different version?
A: It can be parsed as the number 1.1, losing the trailing zero.
Extra: A version is an identifier, so write it as a string.

---

Q: [Ch0 / YAML] A file loads without errors. Why should you still inspect its value types?
A: Valid syntax does not ensure that the parser guessed the intended types.
Extra: Values such as `0644` and `1:30` can be interpreted differently across parsers.

---

Q: [Ch0 / Units] Ignoring delay and overhead, how long does a 500 MB transfer take at 100 Mbit/s?
A: 40 seconds.
Extra: $500 \times 8 = 4000$ Mbit, and $4000 / 100 = 40$ s.

---

Q: [Ch0 / Units] Why can a capacity check fail if it treats 500 GB as 500 GiB?
A: 500 GiB is about 7.4% larger than 500 GB.
Extra: GB uses powers of 1,000; GiB uses powers of 1,024.

---

Q: [Ch0 / Latency] With a 200 ms start-up delay and a 10 MB/s rate, what dominates a 1 kB transfer?
A: The start-up delay.
Extra: Sending the data takes about 0.1 ms; a much larger file would be dominated by throughput.

---

Q: [Ch0 / Throughput] How can four independent workers raise throughput without reducing one item's latency?
A: They complete different items at the same time, while each item takes just as long.
Extra: The gain requires that no shared stage becomes the limit.

---

Q: [Ch0 / Partial Failure] A payment request times out. Why is immediately sending a new payment unsafe?
A: The first may have succeeded, or may still be running.
Extra: A timeout limits the client's waiting and does not show the server's outcome.

---

Q: [Ch0 / Idempotency] Which is naturally safer to retry: "set quantity to 5" or "add 5 to quantity"?
A: "Set quantity to 5".
Extra: Repeating it leaves the same intended value, assuming no intervening change that it would overwrite.

---

Q: [Ch0 / Idempotency] Why must retries of one operation reuse the same idempotency key?
A: It lets the server recognize them as the same intention.
Extra: A new key per attempt defeats duplicate detection.

---

Q: [Ch0 / Retries] Why add jitter to exponential backoff?
A: It spreads retries so clients are less likely to hit the server together.
Extra: Limit attempts too, since retries add load during overload.

---

Q: [Ch0 / systemd] A service is running after `systemctl start` but absent after reboot. What distinction was missed?
A: `start` runs it now; `enable` arranges startup at boot.
Extra: The unit needs suitable `[Install]` information for enabling.

---

Q: [Ch0 / systemd] With `Restart=on-failure`, why does `kill -TERM` on the service's main process not trigger a restart if it ends from that signal?
A: systemd treats termination by `SIGTERM` as a clean ending.
Extra: `Restart=always` covers clean endings, but not a deliberate `systemctl stop`.

---

Q: [Ch0 / systemd] A system service unit omits `User=`. What security consequence follows?
A: It runs as root by default.
Extra: Set a least-privileged service account.

---

Q: [Ch0 / systemd] You edit a unit file and restart the service, but the old definition remains. Which step was missed?
A: Run `systemctl daemon-reload` before restarting.
Extra: Reload updates systemd's definitions; restart replaces the running service.

---

Q: [Ch0 / Service Health] systemd reports `active (running)`. Why should you still test a real request?
A: A running process can fail to do its work correctly.
Extra: Check the response and result, then use `journalctl -u NAME` if they are wrong.
