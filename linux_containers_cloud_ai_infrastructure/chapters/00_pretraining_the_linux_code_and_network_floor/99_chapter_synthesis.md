## Chapter 0 Synthesis: Pre-training: The Linux, Code, and Network Floor

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    subgraph MACHINE["Inside one Linux machine"]
        LINE["Typed line or script"] --> SHELL["Shell: split, expand, redirect"]
        SHELL --> KERNEL["Kernel: fork and exec"]
        PERM["UID, GIDs and rwx bits"] -->|"allow or deny"| KERNEL
        KERNEL --> PROC["Process with a PID"]
        PROC --> FD["File descriptors: files, pipes, sockets"]
        PERM -->|"allow or deny opening"| FD
        PROC --> RES["CPU turns and RAM"]
        PROC --> STATUS["Exit status or ending signal"]
        RES -->|"out of memory: SIGKILL"| STATUS
        STATUS -->|"script picks next step"| SHELL
    end

    subgraph SERVICE["A supervised service"]
        CODE["Python code"] --> APP["HTTP service: bind, route, log"]
        CONF["YAML or JSON with checked types"] --> APP
        UNIT["systemd unit"] -->|"start, SIGTERM, restart"| APP
        APP -->|"stdout and stderr"| JOURNAL["Journal"]
    end

    subgraph NETWORK["A request from a client"]
        CLIENT["Client"] --> DNS["DNS: name to address"]
        DNS --> ROUTE["Route: longest prefix wins"]
        ROUTE --> SOCK["TCP to a listening socket"]
        RATE["Size, rate and latency"] -->|"inform"| TIMEOUT["Client timeout"]
        CLIENT --> TIMEOUT
        TIMEOUT -->|"no reply: outcome unknown"| RETRY["Backoff, jitter, idempotency"]
        RETRY --> CLIENT
    end

    APP -->|"runs as"| PROC
    UNIT -->|"User= sets identity"| PERM
    STATUS -->|"Restart= policy reads it"| UNIT
    APP -->|"binds"| SOCK
    SOCK -->|"delivers request"| APP
    APP -->|"HTTP status code"| CLIENT
    SOCK -.->|"is held as"| FD
```

### Side-by-Side Discrimination Table

| Confusable pair | A: meaning or use | B: meaning or use | Failure when swapped | How to check |
| --- | --- | --- | --- | --- |
| Shell vs kernel | Shell interprets the command line | Kernel starts programs and enforces access | Blaming a program for quoting or redirection the shell did | `type -a NAME` |
| Directory `r` vs `x` | `r` lists names | `x` lets you pass through and use names | Granting `r` alone and still getting "Permission denied" | `namei -l PATH` |
| fork vs exec | New child, new PID | New program, same PID | Expecting a child's `cd` or variable change to reach the parent | `ps -o pid,ppid,cmd` |
| SIGTERM vs SIGKILL | Request that can be caught for cleanup | Forced end with no cleanup | Using `-9` first and leaving half-done work | Exit status 143 vs 137 |
| SIGINT vs SIGTERM | Ctrl+C | Default `kill` and `systemctl stop` | Testing shutdown only with Ctrl+C | Test with `kill PID` |
| `>f 2>&1` vs `2>&1 >f` | Both results and errors go to `f` | Errors go where results *used to* go | Errors missing from the log | Read left to right |
| `>` vs `|` | Sends fd 1 to a file | Sends fd 1 to another program's fd 0 | Expecting errors to travel through either | `ls -l /proc/PID/fd` |
| Exit status vs HTTP status | 0 means the program reports success | 2xx means the request succeeded | `curl` exits 0 on a 500 | `curl --fail` |
| `return` vs `print` | Hands a value to the caller | Writes text to output | Caller receives `None` | Print the returned value |
| VSZ vs RSS | Address space set up | RAM occupied now | Diagnosing a shortage that does not exist | `ps -o vsz,rss,cmd` |
| Free vs available memory | Completely unused | Usable without swapping, including reclaimable cache | Treating page cache as a leak | `free -h` |
| `127.0.0.1` vs `0.0.0.0` | Accept only through loopback | Accept on all of this machine's IPv4 addresses | Works inside the VM, refused from outside | `ss -ltnp` |
| Refused vs timed out | An active rejection came back | Nothing came back in time | Debugging routes when nothing is listening, or the reverse | `curl -v` |
| Latency vs throughput | Time for one item | Work completed per unit time | Buying bandwidth to fix many tiny slow requests | Time one item, then a batch |
| Timeout vs cancellation | You stop waiting | The work is actually stopped | Retrying and creating a duplicate | Check server state |
| `enable` vs `start` | Start at boot | Start now | Service is gone after a reboot, or not running yet | `systemctl is-enabled`, `is-active` |
| `on-failure` vs `always` | Restart after an unclean ending | Restart after clean endings too | A `kill -TERM` leaves the service down | `journalctl -u NAME` |
| Bare vs quoted YAML | Parser guesses the type | Stays a string | `NO` becomes false, `1.10` becomes 1.1 | Load and print each type |

### Interleaved Practice Set

> [!question] Problem 1: The report that "saved"  
> This script printed `report saved`, but `report.txt` holds an error page. Yesterday's good report is gone.
>
> 
>
```bash
#!/usr/bin/env bash
set -euo pipefail
url="http://127.0.0.1:8000/report"
curl -s "$url" > report.txt
echo "report saved"
```
>
> 1. Why did strict mode not stop the script?
> 2. Why is yesterday's report gone?
> 3. Rewrite the script so that a failed or hung request leaves the old report in place.

> [!check]- Answer & Why
>
> 1. The server sent a reply, so `curl` exited 0 even though the HTTP status was an error. `set -e` reacts to exit status, not to HTTP status. `--fail` turns a status of 400 or higher into a nonzero exit.
> 2. The shell emptied `report.txt` while setting up `>`, before `curl` ran. Even a refused connection would have destroyed the old report.
> 3. Build the file aside and move it into place last:
>
> 
>
```bash
#!/usr/bin/env bash
set -euo pipefail
url="http://127.0.0.1:8000/report"
tmp=$(mktemp ./report.XXXXXX)
trap 'rm -f "$tmp"' EXIT
curl --fail --silent --show-error --max-time 10 "$url'' > ''$tmp"
chmod 644 "$tmp"
mv "$tmp" report.txt
echo "report saved"
```
>
> - `--max-time` limits how long you wait. It does not cancel work on the server.
> - The temporary file sits in the same directory, so `mv` is a rename and readers see either the old file or the new one.
> - `mktemp` creates an owner-only file, so `chmod` restores read access for others.

> [!question] Problem 2: Three complaints about one service  
> A Python HTTP service runs under systemd with `Restart=on-failure`. It handles SIGTERM and exits 0.
>
> 
>
```plaintext
$ ss -ltnp
LISTEN 0 5 127.0.0.1:8000 0.0.0.0:* users:(("python3",pid=1412,fd=3))
```
>
> 1. `curl` inside the VM succeeds, but `curl` from the host to the VM's address is refused.
> 2. Lines written with `print()` do not show up in the journal when expected.
> 3. You ran `kill 1412` to "bounce" the service, and it stayed down.
>
> Explain and fix each one.

> [!check]- Answer & Why
>
> 1. **Bind address.** The socket accepts only through `127.0.0.1`. A connection to the VM's other address finds no matching socket and is refused. Bind `0.0.0.0` or the specific VM address, knowing that this exposes the service to that network.
> 2. **Buffering.** Output going to the journal is not a terminal, so Python holds it in a buffer. Use `print(..., flush=True)` or set `Environment=PYTHONUNBUFFERED=1` in the unit.
> 3. **Clean ending.** The handler caught SIGTERM and exited 0, which `on-failure` does not treat as a failure. Use `sudo systemctl restart NAME`. Choose `Restart=always` only if the service must return after every ending of its own.
>
> A change to the program needs `restart`. A change to the unit file needs `daemon-reload` and then `restart`.

> [!question] Problem 3: Status 137, three claims  
> A VM has 1 GiB of RAM. This script ends with status 137, and its working directory has been removed.
>
> 
>
```bash
set -euo pipefail
work=$(mktemp -d ./work.XXXXXX)
trap 'rm -rf "$work"' EXIT
python3 crunch.py "$1'' > ''$work/out.txt"
mv "$work/out.txt" summary.txt
```
>
> `crunch.py` runs `rows = open(sys.argv[1], "rb").read().splitlines()` on a 1.5 GB file.
>
> Judge each claim:
>
> - A: "137 proves the OOM killer did it."
> - B: "The trap ran, so no process received SIGKILL."
> - C: "`ps` showed a VSZ of 2 GB, so it used 2 GB of RAM."

> [!check]- Answer & Why
>
> - **A is unproven.** $137 = 128 + 9$ says SIGKILL, not who sent it. Check `journalctl -k` for an OOM kill naming the Python process.
> - **B is false.** SIGKILL can hit the **child** (Python) while the **shell** survives. The shell sees status 137, `set -e` ends the script, and the `EXIT` trap runs. A trap is lost only when its own shell is killed.
> - **C is false.** VSZ is address range. RSS is the RAM occupied.
>
> **Why OOM is still the leading suspect:** 1.5 GB is about 1.40 GiB, so reading the whole file needs more than the VM's RAM before counting the list of rows. Swap space could change the outcome.
>
> **Fix:** process one line at a time with `for line in f:`, keeping only the totals you need. Memory then stops growing with file size, assuming lines are reasonably short.

> [!question] Problem 4: The upload that never succeeds  
> A client uses `POST` to send a 50 MiB file with this configuration. Its timeout covers the whole request.
>
> 
>
```yaml
upload:
  url: http://archive.example/upload
  region: NO
  timeout_s: 30
  retries: 3
```
>
> 1. The uplink is 10 Mbit/s. Can any attempt succeed? How much data can be sent in total?
> 2. The link is upgraded to 20 Mbit/s, and the server needs 12 s to store the file after receiving it. What new hazard appears?
> 3. What is wrong with the file itself?

> [!check]- Answer & Why  
> **1. No attempt can succeed.**
>
> $$
> \frac{50 \times 1{,}048{,}576 \times 8\ \text{bits}}{10{,}000{,}000\ \text{bits/s}} \approx 41.9\ \text{s} > 30\ \text{s}
> $$
>
> Three retries means four attempts. Each sends at most $10 \times 30 / 8 = 37.5$ MB, for up to **150 MB** in total with no completed upload.
>
> **2. Duplicates.** Transfer now takes about 21.0 s, plus 12 s of storing, for about 33.0 s. The client gives up at 30 s after the server already has the whole file, so the server may finish each time and keep **four copies**.
>
> Fix all of these together:
>
> - Set the timeout well above transfer time plus processing time.
> - Wait between attempts with backoff and jitter.
> - Send one idempotency key for the whole intention. The server must record it, including while the first request is still in progress.
>
> **3. `region: NO`** is read as boolean false by YAML 1.1 parsers such as PyYAML. Write `region: "NO"`.

### Novel Transfer Challenge

> [!question] The greenhouse that forgot its morning  
> A small Linux box collects readings from greenhouse sensors.
>
> - A Python HTTP service runs as user `greenhouse` under systemd with `Restart=on-failure`.
> - At startup it opens `/var/lib/greenhouse/readings.csv` for appending and **keeps it open**. It writes, flushes, then replies.
> - A sensor that gets no reply within 2 s sends the same reading again.
> - A nightly root script runs in that directory:
>
> 
>
```bash
cp readings.csv /mnt/backup/today.csv
rm readings.csv
```
>
> In the morning, `ls` shows no `readings.csv`, sensors still receive `200`, disk use keeps growing, and last night's archive contains some duplicate rows.
>
> 1. Where are the new readings?
> 2. How do you rescue them, and in what order?
> 3. Why are there duplicates, and how do you stop them?
> 4. Redesign the nightly rotation.
> 5. With 200 sensors each sending a 100-byte row every 10 s, how long would 10 GB of free space last?

> [!check]- Answer & Why  
> **1. In a file that has no name.** `rm` removed the name, but the service still holds an open descriptor, so the data stays on disk and new rows keep going into it. A `200` shows that the service replied, not that the row is where you expect.
>
> **2. Copy before restarting.** Closing the last descriptor releases the data for good.
>
> 
>
```bash
pid=$(systemctl show -p MainPID --value greenhouse)
sudo ls -l "/proc/$pid/fd"            # find the entry marked (deleted)
sudo cp "/proc/$pid/fd/3" /mnt/backup/rescued.csv   # use the number you found
sudo systemctl restart greenhouse
```
>
> Pause the sensors first. Otherwise, rows accepted between the copy and the restart are lost. Confirm that the destination has room and that the copy is readable before restarting.
>
> **3. A lost or late reply does not mean a lost write.** The service wrote the row, the sensor waited more than 2 s, and it sent the row again. Give each reading an ID that stays the same across retries, such as sensor ID plus sequence number. The service records seen IDs and replies success to a repeat without writing it again. It must rebuild that record from recent files after a restart.
>
> **4. Rename, do not copy and delete.**
>
> - Change the service to open, append, and close for each reading.
> - Rotate with `mv readings.csv readings-YYYY-MM-DD.csv`. The next request creates a fresh file.
> - Copy the renamed file to backup under `set -euo pipefail`, and delete the original only after the copy is verified. The old script would run `rm` even if `cp` had failed.
> - Make the service handle SIGTERM between requests, so that a restart does not cut one in half.
>
> **5. About 58 days.**
>
> $$
> \frac{200}{10\ \text{s}} \times 100\ \text{B} = 2{,}000\ \text{B/s} = 172.8\ \text{MB/day}
> $$
>
>
>
> $$
> \frac{10{,}000\ \text{MB}}{172.8\ \text{MB/day}} \approx 57.9\ \text{days}
> $$
>
> Duplicate rows shorten this.
