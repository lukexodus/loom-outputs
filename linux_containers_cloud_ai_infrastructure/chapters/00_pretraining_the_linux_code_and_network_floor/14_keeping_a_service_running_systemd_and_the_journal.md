## Keeping a Service Running: systemd and the Journal

### Advance Organizer

**Goal.** Write, from a blank file, the instructions that keep your HTTP service running as a non-root user. Then predict what happens when it crashes, when it exits cleanly, and when the machine reboots.

**Refresher (ch00.it10).** You wrote a small program that binds a host and port, answers requests, logs to standard output, and handles signals.

**When this procedure applies.** A program must stay up on a Linux machine when nobody is logged in to watch it.

**Terms you need first:**

| Term | Plain meaning |
| --- | --- |
| **systemd** | The first program the kernel starts (PID 1) on most mainstream Linux distributions. It starts, watches and stops other programs. |
| **Service** | A long-running program that systemd manages. |
| **Unit file** | A text file telling systemd how to manage one thing. A *service* unit file ends in `.service`. |
| **Journal** | systemd's central log store. You read it with `journalctl`. |
| **`systemctl`** | The command you use to give systemd orders. |

---

> [!question] Entry Prediction  
> You log in to a server and run `python3 app.py &`. (`&` runs it in the background, so you get your prompt back.) `curl`, a command that sends an HTTP request, shows that it works. You log out. Overnight the program crashes, and later the machine reboots.
>
> In the morning, is the service running? What would have had to exist for it to be running?

> [!check]- Answer & Why  
> It is **not running**. `&` only tells your shell not to wait for the program. It does not create anything that:
>
> - restarts the process after a crash,
> - starts it again after a reboot (a reboot ends every process),
> - runs it as a dedicated user (it runs as *you*),
> - keeps its output somewhere reliable.
>
> It may not even survive the logout: a dropped terminal can send it SIGHUP. `nohup` protects against that one signal and fixes none of the four points above.
>
> **A program started with `&` is a running process, not a deployed service.** Something that outlives your login has to own it.

---

### Conceptual Why + Worked Example

#### The idea: write down what you want, and let PID 1 enforce it

In ch00.it03 you saw that a parent process learns how its child ended: an exit status, or the signal that killed it. systemd starts your service, so it receives that information and can act on it.

A unit file answers four questions:

1. **What** should run, and **as whom**?
2. What should happen when it **ends**?
3. Should it start **at boot**?
4. Where does its **output** go? (By default, standard output and standard error both go to the journal.)

Use your lab VM and **take a snapshot now**. The example assumes an Ubuntu or Debian style system with Python at `/usr/bin/python3`.

#### Step 1: The program

Save this as `app.py`:

```python
import os, signal, sys
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer

PORT = int(os.environ.get("PORT", "8000"))   # setting comes from outside

class Handler(BaseHTTPRequestHandler):
    def do_GET(self):
        ok = self.path == "/health"
        self.send_response(200 if ok else 404)
        self.end_headers()
        self.wfile.write(b"ok\n" if ok else b"not found\n")

def stop(signum, frame):
    print("SIGTERM received, exiting cleanly")
    sys.exit(0)                              # exit status 0

signal.signal(signal.SIGTERM, stop)
server = ThreadingHTTPServer(("127.0.0.1", PORT), Handler)
print(f"listening on 127.0.0.1:{PORT}")
server.serve_forever()
```

#### Step 2: A user with little power, and a home for the code

```bash
# A "system" account for a program: no home folder, no interactive login
sudo useradd --system --user-group --no-create-home --shell /usr/sbin/nologin hello

# install = copy, setting permissions at the same time
sudo install -d -m 755 /opt/hello
sudo install -m 644 app.py /opt/hello/app.py
```

**Why:** if someone breaks into the service, they get only what user `hello` can do. The code is owned by root, so `hello` can *read* it but cannot *rewrite* it.

#### Step 3: The unit file

Create `/etc/systemd/system/hello.service` with `sudo` and your editor:

```ini
[Unit]
Description=Hello HTTP service
# Give up if more than 5 starts are attempted within 60 seconds
StartLimitIntervalSec=60
StartLimitBurst=5

[Service]
# "started" is reported only once the program has actually been launched
Type=exec
# never root
User=hello
Group=hello
WorkingDirectory=/opt/hello
Environment=PORT=8000
# make Python write each print immediately instead of holding it in memory
Environment=PYTHONUNBUFFERED=1
# full paths; no shell reads this line, so no &, | or >
ExecStart=/usr/bin/python3 /opt/hello/app.py
# restart after failures only
Restart=on-failure
# wait 2 seconds before each restart
RestartSec=2

[Install]
# start this during a normal boot, once enabled
WantedBy=multi-user.target
```

The three sections have different jobs: `[Unit]` describes the unit and its limits, `[Service]` says how to run the process, and `[Install]` says what `enable` should hook it to. `multi-user.target` is a named boot milestone meaning "the system is up for normal service".

#### Step 4: Load, start, enable, verify

```bash
systemd-analyze verify /etc/systemd/system/hello.service  # check for mistakes
sudo systemctl daemon-reload        # make systemd re-read unit files
sudo systemctl enable --now hello   # enable = start at boot; --now = also start
systemctl status hello              # is it "active (running)"?
curl -i http://127.0.0.1:8000/health
ps -o user,pid,cmd -C python3       # the USER column should say hello
```

**Start** and **enable** are separate switches. Start means "run it now". Enable means "run it at every boot".

#### Step 5: Read the journal

```bash
sudo journalctl -u hello -n 20
```

The output looks roughly like this (wording varies between versions):

```text
Dec 24 10:02:11 lab systemd[1]: Started hello.service - Hello HTTP service.
Dec 24 10:02:11 lab python3[1432]: listening on 127.0.0.1:8000
```

Read each line as **time, machine, who is speaking[PID], message**. `systemd[1]` lines say what the manager did. `python3[...]` lines are what your program printed.

| You want | Command |
| --- | --- |
| This service's lines only | `journalctl -u hello` |
| The last 50 | `journalctl -u hello -n 50` |
| Live, as they arrive (Ctrl+C to leave) | `journalctl -u hello -f` |
| This boot only | `journalctl -u hello -b` |
| The previous boot (if logs are kept on disk) | `journalctl -u hello -b -1` |
| A recent window | `journalctl -u hello --since "10 min ago"` |

Put `sudo` in front if you see nothing or get a permission notice.

**Trap:** `journalctl -p err` filters by severity label. By default your program's lines are labelled *info*, even those on standard error, so this filter can hide your traceback. Start with `-u`.

#### Step 6: What happens when it ends

systemd sorts every ending into a category. A clean ending is exit status 0, or death by SIGHUP, SIGINT, SIGTERM or SIGPIPE. (This applies to ordinary long-running services like yours.) [sarianderson](https://sarianderson.com/notes/systemd/2026/muvegul)

| How the process ended | `Restart=no` (default) | `Restart=on-failure` | `Restart=always` |
| --- | --- | --- | --- |
| Exit status 0 | stays down | stays down | restarts |
| SIGTERM from `kill` | stays down | stays down | restarts |
| Non-zero exit status | stays down | **restarts** | restarts |
| SIGKILL, or a memory-fault crash (SIGSEGV) | stays down | **restarts** | restarts |
| You ran `systemctl stop` | stays down | stays down | stays down |

The last row matters: an order to stop is not a failure. On `systemctl stop`, systemd sends SIGTERM, waits, and sends SIGKILL if the program is still alive.

```mermaid
flowchart TD
    B["Machine boots"] --> E{"Unit enabled?"}
    E -- "no" --> D["Stays down"]
    E -- "yes" --> R["Process running"]
    R --> X["Process ends"]
    X --> S{"Did you order systemctl stop?"}
    S -- "yes" --> D
    S -- "no" --> P{"Does Restart= cover this ending?"}
    P -- "no" --> D
    P -- "yes" --> L{"Start limit used up?"}
    L -- "no, wait RestartSec" --> R
    L -- "yes" --> F["failed: systemd stops trying"]
```

Test two rows yourself. Predict each result before running the `status` command.

```bash
# MainPID is the PID of the service's main process
sudo kill -KILL "$(systemctl show -p MainPID --value hello)"
sleep 3; systemctl status hello     # running again, with a NEW PID

sudo kill -TERM "$(systemctl show -p MainPID --value hello)"
sleep 3; systemctl status hello     # inactive: a clean exit, so no restart
sudo systemctl start hello
```

Now run `sudo reboot`, log back in, and run `systemctl status hello`. It is running because it is **enabled**. `Restart=` played no part.

#### Step 7: A crash that restarting cannot fix

Recreate the `&` habit next to your real service:

```bash
sudo systemctl stop hello
sudo systemctl reset-failed hello          # clear the start-limit counter
PORT=8000 python3 /opt/hello/app.py &      # stray copy takes port 8000
sudo systemctl start hello                 # appears to succeed
sleep 15
systemctl status hello                     # failed
curl http://127.0.0.1:8000/health          # still says ok!
sudo journalctl -u hello -n 30
```

The journal shows the cause, then the consequence:

```text
python3[2101]: OSError: [Errno 98] Address already in use
systemd[1]: hello.service: Main process exited, code=exited, status=1/FAILURE
systemd[1]: hello.service: Failed with result 'exit-code'.
systemd[1]: hello.service: Scheduled restart job, restart counter is at 5.
systemd[1]: hello.service: Start request repeated too quickly.
```

Three lessons:

- **A restart policy retries; it does not repair.** Five attempts hit the same occupied port. Retries help with passing faults, not lasting ones.
- **The start limit turns an endless loop into a visible `failed` state.** Starts happen at about 0, 2, 4, 6 and 8 seconds. The sixth is refused.
- **A passing health request does not prove your service is the one answering.** Here the stray copy replied.

Fix the cause, then clear the counter:

```bash
sudo ss -ltnp | grep :8000     # which process is listening on the port?
kill %1                        # end the background job from this same shell
sudo systemctl reset-failed hello
sudo systemctl start hello
```

**How to diagnose, in order:** run `systemctl status`, then `journalctl -u`, find the **first** error before the restart messages, fix that, then reset and start.

---

### Faded Example

A second program, `/opt/notes/server.py`, needs a unit. The requirements are:

- Run as user `notes` on port 9000.
- Come back after **any** ending, including exit 0, unless an operator stops it.
- Wait 5 seconds between attempts.
- Give up if more than 3 starts are attempted within 30 seconds.
- Start at boot.

> [!question] Fill blanks ① to ⑥, then answer ⑦ and ⑧
>
> 
>
```ini
[Unit]
Description=Notes service
StartLimitIntervalSec=30
StartLimitBurst=①

[Service]
Type=exec
User=②
Environment=PORT=9000
Environment=PYTHONUNBUFFERED=1
ExecStart=③
Restart=④
RestartSec=5

[Install]
WantedBy=⑤
```
>
> ⑥ The two commands that make systemd read the new file, then start it now and at every boot.
>
> ⑦ If it crashes immediately every time, about when does it end up `failed`?
>
> ⑧ The command that shows only this boot's log lines for this service.

> [!check]- Answer & Why  
> ① `3`: the limit counts start attempts, including the first one.
>
> ② `notes`: without `User=`, a system service runs as **root**. The account must be created first.
>
> ③ `/usr/bin/python3 /opt/notes/server.py`: full paths, because you cannot rely on your shell's search path or current folder.
>
> ④ `always`: `on-failure` would leave it down after exit 0.
>
> ⑤ `multi-user.target`: this is what `enable` hooks into.
>
> ⑥ `sudo systemctl daemon-reload`, then `sudo systemctl enable --now notes`.
>
> ⑦ About 15 seconds. Starts occur at about 0, 5 and 10 s. The attempt at 15 s would be the fourth within 30 s, so it is refused.
>
> ⑧ `sudo journalctl -u notes -b`

---

### Boundary Conditions & Failure Modes

**The policy only reacts to a process ending.** A service that is frozen, or returns errors to every request, is still "running". `Restart=` will not touch it. Detecting that needs a health check from outside, or systemd's watchdog feature (the program must report in regularly), which this unit does not cover.

**A slow crash loop can run forever.** The default delay between restarts is only 100 milliseconds, and the usual default limit is 5 starts in 10 seconds. If you set `RestartSec=5` and leave the limit at its default, at most about three starts fit in any 10 seconds, so the limit never triggers. Choose the two together: the interval must be long enough to hold more than `Burst` attempts. [flaviocopes](https://flaviocopes.com/courses/systemd/design-restart-policy/)

**Giving up is a trade-off.** A strict limit exposes lasting faults, but it can also leave a service down after an outage that would have cleared by itself. Some teams retry forever with a longer delay and rely on alerts to notice.

**`failed` does not carry across a reboot.** An enabled unit gets a fresh attempt at boot, even if it had given up or you had stopped it. To keep it off, use `sudo systemctl disable --now hello`.

**Common start-up errors:**

| Journal clue | Likely cause |
| --- | --- |
| `status=217/USER` | The account named in `User=` does not exist |
| `status=200/CHDIR` | `WorkingDirectory=` is missing or not accessible to that user |
| `status=203/EXEC` | The `ExecStart=` program is missing or not executable |
| `Permission denied` in a traceback | The service user lacks a read, write or execute bit on a file or a folder above it |
| Edits seem ignored | You skipped `daemon-reload`, or did not `restart` the service afterwards |

**Where this does not apply.** Some environments do not run systemd. Check with `ps -p 1 -o comm=`, which should print `systemd`.

---

### Exit Check (Unassisted Problem & Transfer)

Close everything above before you begin.

> [!question] Problem 1: Write from blank  
> A program at `/opt/quotes/quotes.py` reads `PORT` from its environment and logs with `print`. On SIGTERM it exits with status 0. The account `quotes` already exists. Write the whole unit file so that:
>
> - it listens on 8080 and does not run as root,
> - it restarts after a crash, waiting 5 seconds,
> - it stays down after a clean exit,
> - it gives up if more than 4 starts are attempted within 2 minutes,
> - it starts after a reboot, and logs appear in the journal without delay.
>
> Then predict the outcome of each case, assuming the unit is enabled:
>
> - (a) `kill -KILL` on the main process
> - (b) `kill -TERM` on the main process
> - (c) `systemctl stop quotes`, then a reboot
> - (d) a typo makes the program exit with status 1 immediately on every start

> [!check]- Answer & Why
>
> 
>
```ini
[Unit]
Description=Quotes service
StartLimitIntervalSec=120
StartLimitBurst=4

[Service]
Type=exec
User=quotes
Group=quotes
WorkingDirectory=/opt/quotes
Environment=PORT=8080
Environment=PYTHONUNBUFFERED=1
ExecStart=/usr/bin/python3 /opt/quotes/quotes.py
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
```
>
> Activate it with `daemon-reload`, then `enable --now`. Writing the `[Install]` section alone does not enable anything. (`Group=`, `WorkingDirectory=` and `Type=exec` are good practice; leaving them out would not break these requirements.)
>
> - (a) **Restarts** after 5 s with a new PID, because SIGKILL is an unclean ending.
> - (b) **Stays down**, because exit status 0 is clean. It starts again at the next boot or a manual start.
> - (c) **Running after the reboot.** `stop` affects now; `enable` governs boot.
> - (d) Starts at about 0, 5, 10 and 15 s. The fifth attempt, near 20 s, is refused and the unit is `failed`. The typo is still there.

> [!question] Problem 2: Read the journal  
> A teammate's unit has `Restart=on-failure`, `RestartSec=5` and no start-limit lines. You see:
>
> 
>
```text
python3[811]: PermissionError: [Errno 13] Permission denied: '/opt/quotes/quotes.txt'
systemd[1]: quotes.service: Main process exited, code=exited, status=1/FAILURE
systemd[1]: quotes.service: Scheduled restart job, restart counter is at 37.
```
>
> What is the cause? Why has systemd not given up? Your teammate suggests `User=root`. What do you do instead?

> [!check]- Answer & Why  
> **Cause:** user `quotes` cannot read `quotes.txt`. The restarts are a symptom.
>
> **Why it is still looping:** with 5 s between starts, the default limit of 5 starts in 10 s is never reached.
>
> **Fix:** grant only the access needed, for example `sudo chown root:quotes /opt/quotes/quotes.txt` and `sudo chmod 640 /opt/quotes/quotes.txt`. Check that the folders above it can be entered by that user. Then restart the service and add `StartLimitIntervalSec=` and `StartLimitBurst=` values that can trigger.
>
> `User=root` would hide the permission mistake by giving the whole service unlimited power.

> [!question] Problem 3: Transfer to a new case  
> Someone writes this because "it worked with `&` in my terminal":
>
> 
>
```ini
[Service]
User=job
ExecStart=/bin/sh -c '/usr/bin/python3 /opt/job/app.py &'
Restart=always
```
>
> `sh -c` runs the quoted text in a shell. Predict what happens, step by step.

> [!check]- Answer & Why
>
> 1. systemd starts the shell. The **shell** is the main process it watches.
> 2. The shell launches Python in the background and immediately exits with status 0.
> 3. systemd sees the service's main process end, and by default terminates the leftover processes belonging to the unit, including Python.
> 4. `Restart=always` restarts even after a clean exit, after the default 100 ms.
> 5. The cycle repeats quickly, hits the default start limit, and the unit ends up `failed`.
>
> **Fix:** `ExecStart=/usr/bin/python3 /opt/job/app.py`. Keep the program in the **foreground**. systemd already provides the "background", and it needs to watch the real process.

---

### Retention Anchors

**Decision triggers**

| When you think... | Reach for... |
| --- | --- |
| "It must survive my logout" | A service unit |
| "It must come back after a crash" | `Restart=on-failure` |
| "It must come back even after exit 0" | `Restart=always` |
| "It must come back after reboot" | `[Install]` plus `systemctl enable` |
| "Why did it die?" | `journalctl -u NAME`, first error first |

**Invariants**

- `start` is about now. `enable` is about boot. `Restart=` is about a process ending.
- `systemctl stop` is never treated as a crash.
- No `User=` in a system unit means root.
- After editing: `daemon-reload`, then `restart`.

**Error traps**

- `&` gives you a background process, not a deployed service.
- A restart policy does not fix the cause of a crash.
- "active (running)" does not mean the service is healthy.
- A `kill -TERM` is a clean ending, so `on-failure` will not bring the service back.

**Next:** in ch01.it01 you will see how the Linux kernel can limit what a process sees and how much it can use. Those are the building blocks of containers, and the thing being confined is still a process like the one you supervised here.
