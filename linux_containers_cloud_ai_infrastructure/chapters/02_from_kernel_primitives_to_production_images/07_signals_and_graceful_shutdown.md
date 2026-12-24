## Signals and Graceful Shutdown

### Advance Organizer

**Where this sits.** You can write a Dockerfile that builds and starts a service. This unit covers the other end of the container's life: making it **stop** properly.

**Refreshers**

- **Your first Dockerfile (ch02.it05):** `FROM` picks a starting image, `COPY` adds your files, and `CMD` or `ENTRYPOINT` says what runs when the container starts.
- **PID 1 (ch01.it05):** the first process in a PID namespace has PID 1, and the kernel silently discards a `SIGTERM` sent to it unless that process has installed a handler for it.
- **Signals and exit status (ch00.it03):** `SIGTERM` is a request to stop that a program can catch. `SIGKILL` ends a process and cannot be caught. A process killed by signal number N is reported with exit status 128 + N.

**The problem.** Services are stopped often, for example each time you replace an old version with a new one. A badly built image makes every stop slow and can cut off users in the middle of a request.

**Two terms for this unit**

- **In-flight request:** a request the server has started but not yet answered.
- **Graceful shutdown:** the program stops taking new work, finishes in-flight work, and exits by itself.

---

> [!question] Entry Prediction  
> Your image ends with `CMD ["python", "app.py"]`. The program is a small HTTP server like the one you wrote in ch00.it10, with no signal handling. It is idle. You run `docker stop web`, which asks the engine to stop the container named `web`.
>
> Write down **(a)** roughly how long the command takes and **(b)** the exit status.

> [!check]- Answer & Why  
> **About 10 seconds, exit status 137.**
>
> Python is PID 1 and installs no `SIGTERM` handler of its own, so the kernel discards the signal. The engine waits 10 seconds, then sends `SIGKILL` (signal 9, and 128 + 9 = 137).
>
> If you guessed "instant", you expected `docker stop` to be a forced kill. If you guessed 143 (128 + 15), you applied the rule for an ordinary process, but PID 1 is not treated as ordinary.

---

### Concrete-to-Abstract Model

#### Run the case

Make a folder containing `app.py`:

```python
import time
from http.server import BaseHTTPRequestHandler, HTTPServer

class Hello(BaseHTTPRequestHandler):
    def do_GET(self):
        time.sleep(3)                      # pretend this is slow work
        self.send_response(200)
        self.end_headers()
        self.wfile.write(b"done\n")

print("listening on 8000", flush=True)     # flush: write to the log now
HTTPServer(("0.0.0.0", 8000), Hello).serve_forever()
```

Add a `Dockerfile` next to it (`WORKDIR` sets the folder the program starts in):

```dockerfile
FROM python:3.12-slim
COPY app.py /srv/
WORKDIR /srv
CMD ["python", "app.py"]
```

In your lab VM:

```sh
docker build -t web:v1 .
docker run -d --name web -p 8000:8000 web:v1     # -d: run in the background
docker exec web cat /proc/1/cmdline | tr '\0' ' '   # what is PID 1?
time docker stop web                             # time: report the duration
docker inspect -f '{{.State.ExitCode}} {{.State.OOMKilled}}' web
docker rm web                                    # delete the stopped container
```

`docker exec` runs an extra command inside a running container. `/proc/1/cmdline` holds the command line of PID 1, and `tr` turns its invisible separators into spaces. `docker inspect -f` prints chosen facts about a container.

Observed:

```text
python3 app.py          <- PID 1   (yours will say "python app.py")
real    0m10.1s         <- stop duration
137 false               <- exit status, and "was it an out-of-memory kill?"
```

The `false` matters. An out-of-memory kill from your memory limit (`memory.max`) also gives 137, so the number alone does not tell you *who* sent `SIGKILL`.

> **About the measurements in this unit.** They come from real runs on Docker Engine 29.10.2, using a stand-in base image built from Ubuntu 24.04 system files (Python 3.13, the `dash` shell 0.5.12), because the public image registry was unreachable. The commands shown use `python:3.12-slim`, which was not run here. Check PID 1 on your own image, as above.

#### Concept 1: Stop grace period

`docker stop` is a two-step procedure:

1. Send `SIGTERM` to **PID 1 of the container**.
2. Wait up to the **stop grace period**. If the container is still running, send `SIGKILL`.

The default grace period for Linux containers is **10 seconds**. It is a maximum wait, not a fixed delay: if PID 1 exits after 0.5 s, the command returns then.

```mermaid
sequenceDiagram
    participant You
    participant E as Container engine
    participant P as PID 1 in container
    You->>E: docker stop web
    E->>P: SIGTERM
    Note over E,P: Stop grace period, default 10 s
    alt PID 1 exits in time
        P-->>E: exit status chosen by the program
    else still running when time is up
        E->>P: SIGKILL
        P-->>E: exit status 137
    end
```

You can change the wait with `docker stop -t 30 web`. A longer wait helps only a program that is actually using the time. For a program that never got the message, it makes the stop slower.

#### Concept 2: Exec form vs shell form

`CMD` and `ENTRYPOINT` can each be written two ways.

|  | **Exec form** | **Shell form** |
| --- | --- | --- |
| You write | `CMD ["python", "app.py"]` | `CMD python app.py` |
| Engine runs | `python app.py` | `/bin/sh -c "python app.py"` |
| PID 1 is | your program | a shell, at least at first |
| `&&`, `;`, `$NAME` work? | No, there is no shell to read them | Yes |

Exec form is a list in square brackets, and each item **must use double quotes**. With `CMD ['python', 'app.py']` the engine does not recognise a list and treats the line as shell form. In the test run the container exited at once with status 127 ("command not found").

A shell that stays as PID 1 has no `SIGTERM` handler here, so the signal is discarded. It also would not pass it on to its child. Your program never hears anything.

#### Concept 3: Minimal init process

An **init** is a program whose job is to be PID 1. A **minimal** one, such as `tini`, does very little:

- starts your program as its **child**,
- **forwards** signals such as `SIGTERM` to that child,
- reaps zombies (collects the exit status of finished processes),
- exits when the child exits, reporting the child's status.

`docker run --init` inserts one for you. Your program is then **not** PID 1, so a `SIGTERM` it does not handle kills it in the ordinary way.

```mermaid
flowchart TD
    subgraph A["Shell form, shell stays"]
        S1["SIGTERM"] --> A1["PID 1: sh, discards it"]
        A1 --- A2["child: python, never told"]
    end
    subgraph B["Exec form"]
        S2["SIGTERM"] --> B1["PID 1: python"]
    end
    subgraph C["Exec form plus init"]
        S3["SIGTERM"] --> C1["PID 1: tini"]
        C1 -->|forwards| C2["child: python"]
    end
```

#### The invariant

> A stop is **graceful** only if `SIGTERM` **reaches** your program, your program **handles** it, and it **finishes within the grace period**.

Use this to predict any case:

```mermaid
flowchart TD
    Q{"What is PID 1?"}
    Q -->|shell waiting on the app| K1["App never hears: 137 after grace"]
    Q -->|the app itself| H{"App handles SIGTERM?"}
    Q -->|an init| C{"What is the init's child?"}
    H -->|no| K2["Signal discarded: 137 after grace"]
    H -->|yes| T{"Exits within grace?"}
    C -->|app with handler| T
    C -->|app without handler| F1["Fast, 143, work cut off"]
    C -->|a shell| F2["Fast, 143, app force-killed"]
    T -->|yes| G["Graceful: app's own status, usually 0"]
    T -->|no| K3["137"]
```

The last branch is surprising. The shell is not PID 1, so `SIGTERM` kills it. The init sees its child gone and exits. When PID 1 of a namespace exits, the kernel sends `SIGKILL` to every process left in it, including your app.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example: fix the image

**Goal:** `docker stop` lets an in-flight request finish, then exits with status 0.

**Step 1. Diagnose.** PID 1 is `python`, so the signal reaches the program (exec form is already correct). The exit status is 137 with `OOMKilled` false, so it was force-killed after the grace period. The missing link is **handling**.

**Step 2. Add a handler.** Save this as `graceful.py`:

```python
import signal
import time
from http.server import BaseHTTPRequestHandler, HTTPServer

stopping = False

def on_term(signum, frame):                # runs when SIGTERM arrives
    global stopping                        # change the variable defined above
    stopping = True
    print("SIGTERM received, finishing current work", flush=True)

class Hello(BaseHTTPRequestHandler):
    def do_GET(self):
        time.sleep(3)
        self.send_response(200)
        self.end_headers()
        self.wfile.write(b"done\n")

signal.signal(signal.SIGTERM, on_term)     # install BEFORE serving
server = HTTPServer(("0.0.0.0", 8000), Hello)
server.timeout = 0.5                       # wait at most 0.5 s for a request
print("listening on 8000", flush=True)

while not stopping:
    server.handle_request()                # serve at most one request

server.server_close()                      # close the listening socket
print("stopped cleanly", flush=True)
```

**Why each choice**

- **The handler only sets a flag.** A signal can arrive in the middle of a request. Exiting inside the handler would cut that request off.
- **The loop checks the flag between requests**, so the current one always completes first.
- **`server.timeout = 0.5`** stops an idle server from waiting indefinitely without rechecking the flag.
- **Reaching the end of the file** exits with status 0.

**Step 3. Point the image at it.**

```dockerfile
FROM python:3.12-slim
COPY graceful.py /srv/
WORKDIR /srv
CMD ["python", "graceful.py"]
```

**Step 4. Verify with work in flight.** An idle test is too easy.

```sh
docker build -t web:v2 .
docker run -d --name web -p 8000:8000 web:v2
curl http://localhost:8000/ &       # & : send the request, keep the prompt
sleep 1                             # let the request get started
time docker stop web
docker inspect -f '{{.State.ExitCode}}' web
docker logs web                     # show what the program printed
docker rm web
```

Observed: `curl` printed `done`, the stop took about 2.4 s (the rest of the 3 s request), the exit status was `0`, and the log ended with `stopped cleanly`.

#### Faded example: you supply the fix

A teammate starts the same `graceful.py` through a script, `start.sh`:

```sh
#!/bin/sh
echo "preparing"
python graceful.py
```

```dockerfile
FROM python:3.12-slim
COPY graceful.py start.sh /srv/
WORKDIR /srv
CMD ["sh", "start.sh"]
```

> [!question] Predict, then repair
>
> 1. The `CMD` is in exec form. What is PID 1?
> 2. How long does `docker stop` take, and what is the exit status?
> 3. Change **one line** so the stop is graceful. Fill in the blank: `______ python graceful.py`

> [!check]- Answer & Why
>
> 1. **`sh start.sh`.** Exec form means the engine adds no shell *of its own*. You asked for a shell by name, so you got one.
> 2. **About 10 s, exit 137** (measured). The handler exists, but the signal stops at the shell, and the log never shows `SIGTERM received`.
> 3. **`exec python graceful.py`.** The shell built-in `exec` replaces the shell's program with Python **in the same process**, without a fork. The PID stays 1, so Python is now PID 1. Measured result: about 0.6 s, exit 0.
>
> Adding `--init` alone would **not** fix this: the init's child would be the shell, not Python.

#### Misconception repair

**Misconception 1: "`docker stop` kills the process immediately."**

It *asks* first. The evidence is your 10.1 s measurement: an immediate kill would not take 10 s. The command that sends `SIGKILL` straight away by default is `docker kill`. Using it habitually to "speed up stops" removes every chance of finishing in-flight work.

**Misconception 2: "Shell form reliably passes `SIGTERM` to my app."**

The shell forwards nothing by default. Shell form works only when the shell **replaces itself** with your program, and whether it does that depends on which shell it is and what the command looks like.

| What was run | PID 1 observed | Consequence |
| --- | --- | --- |
| `CMD python3 app.py` (`dash`) | `/bin/sh -c python3 app.py` | shell stayed: 10.1 s, 137 |
| `CMD python3 graceful.py; echo "server exited"` | `/bin/sh -c ...` | handler never ran: 10.1 s, 137 |
| `bash -c 'python3 app.py'` | `python3 app.py` | shell replaced itself |

Do not rely on this optimisation. Use exec form. If you need shell features first, hand over explicitly:

```dockerfile
CMD echo "starting" && exec python graceful.py
```

Measured with `python3` in place of `python`: PID 1 was Python, the stop took 0.6 s, and the exit status was 0.

`docker build --check .` flags shell-form `CMD` with the warning `JSONArgsRecommended`. A `RUN` line in shell form is fine, because it runs while the image is being built and is not the container's main process.

#### When to use an init

Add one when your program **starts other processes** that may need forwarding or reaping, or when you cannot change a program that has no handler and a fast, abrupt exit is acceptable. To build it into the image:

```dockerfile
FROM python:3.12-slim
RUN apt-get update && apt-get install -y tini
COPY graceful.py /srv/
WORKDIR /srv
ENTRYPOINT ["/usr/bin/tini", "--"]
CMD ["python", "graceful.py"]
```

`CMD` is appended to `ENTRYPOINT`, so PID 1 runs `tini -- python graceful.py`. An init **delivers** the signal. It does not finish your requests for you.

| Measured with a request in flight | Stop time | Exit | Request answered? |
| --- | --- | --- | --- |
| no handler, no init | 10.2 s | 137 | Yes, only because it finished before the kill |
| no handler, with init | 0.2 s | 143 | **No** |
| handler, no init | 2.5 s | 0 | Yes |
| handler, with init | 2.4 s | 0 | Yes |

---

### Exit Check (Production & Transfer)

> [!question] 1. Causal explanation: "I fixed it, stops are instant now"  
> An image uses `CMD python graceful.py; echo "server exited"`. Stops took 10 s. A teammate adds `--init`, sees stops drop to 0.1 s with exit 143, and calls it fixed. Is it? Trace what happens to each process.

> [!check]- Answer & Why  
> **No. It now fails faster.**
>
> `tini` is PID 1 and forwards `SIGTERM` to its direct child, the shell. The shell is not PID 1 and has no handler, so it dies (128 + 15 = 143). `tini` sees its child gone and exits. The kernel then sends `SIGKILL` to the remaining processes, including Python. The handler never runs and in-flight requests are lost.
>
> The evidence is that the log contains neither `SIGTERM received` nor `stopped cleanly`. **A fast stop is not proof of a graceful stop.**
>
> Fix: `CMD ["python", "graceful.py"]`. The init then becomes optional for this program.

> [!question] 2. Transfer: a slow job worker  
> A worker runs jobs back to back, each taking exactly 25 s. It is PID 1 (exec form). Its `SIGTERM` handler sets a flag that is checked **between jobs**. You run a plain `docker stop` at a random moment.
>
> (a) What fraction of stops are graceful? (b) What would you change? (c) Why is that change still not a full guarantee?

> [!check]- Answer & Why  
> **(a) 40%.** The time left in the current job is equally likely to be anything from 0 to 25 s. The stop is graceful only if at most 10 s remain: $10/25 = 40\%$. The other 60% end with 137 partway through a job. (This ignores the small time needed to exit.)
>
> **(b)** Give it more than one job's duration, for example `docker stop -t 30`. Or split jobs into shorter steps that can each be finished or safely resumed.
>
> **(c)** `SIGKILL` can still happen: a job may run long, the memory limit may be exceeded, or the machine may lose power. Jobs should therefore be **idempotent**, meaning that running one again does no extra harm. Graceful shutdown reduces interrupted work. It does not eliminate it.

> [!question] 3. Production: build it from a blank folder  
> Without scrolling up, write `tick.py` and a `Dockerfile`. The program prints `tick` once a second until stopped.
>
> **Pass criteria:** `docker stop` returns in under 2 s, the exit status is 0, the last log line is `bye`, and PID 1 is Python. Run all four checks before opening the answer.

> [!check]- Answer & Why
>
> 
>
```python
import signal
import time

stopping = False

def on_term(signum, frame):
    global stopping
    stopping = True

signal.signal(signal.SIGTERM, on_term)

while not stopping:
    print("tick", flush=True)
    time.sleep(1)

print("bye", flush=True)
```
>
> 
>
```dockerfile
FROM python:3.12-slim
COPY tick.py /srv/
WORKDIR /srv
CMD ["python", "tick.py"]
```
>
> **Why it passes:** exec form makes Python PID 1, so the signal reaches it. The handler means the kernel delivers the signal. The flag is checked at least about once a second, well inside 10 s. Falling off the end of the file gives status 0.
>
> **If you got 137:** check PID 1 first (did the signal reach Python?), then check that `signal.signal(...)` runs **before** the loop.

---

### Retention Anchors

**Core primitives**

- **Stop grace period:** `SIGTERM`, wait (10 s by default), then `SIGKILL`.
- **Exec form:** `["prog", "arg"]` runs your program directly. **Shell form** puts `/bin/sh -c` in front.
- **Minimal init:** a small PID 1 that forwards signals and reaps zombies.

**Causal edges**

- Shell stays as PID 1 → app never gets `SIGTERM` → 137 after the grace period.
- App is PID 1 with no handler → signal discarded → 137 after the grace period.
- Init with an unhandled app → 143 quickly, work cut off.
- Signal reaches a handler that finishes in time → graceful, exit 0.

**Three checks, in order:** Who is PID 1? Is there a handler? Does it finish in time?

**Boundary conditions**

- An image can choose a different stop signal with the `STOPSIGNAL` instruction. Your program must handle whichever signal is actually sent.
- A shell script can be written to catch and forward signals. It takes more code than `exec` and is easier to get wrong.
- Exit 137 means `SIGKILL`, not specifically "stop timed out". Check `OOMKilled` and how long the stop took.
- Pressing Ctrl+C sends `SIGINT`, not `SIGTERM`. It is not a test of `docker stop`.
- The loop in `graceful.py` handles one request at a time. Connections still waiting when it closes are not served, and a client that connects and sends nothing can hold the loop past the grace period. Setting `timeout = 5` inside `Hello` limits that wait.
- If you use `serve_forever()`, do not call `server.shutdown()` directly from the signal handler. Each ends up waiting for the other, and the program hangs until it is killed.
