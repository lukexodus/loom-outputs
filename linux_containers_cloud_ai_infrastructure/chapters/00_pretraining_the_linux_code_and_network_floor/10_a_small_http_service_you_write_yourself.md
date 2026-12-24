## A Small HTTP Service You Write Yourself

### Advance Organizer

**Goal.** From a blank file, write a **service** (a program that keeps running and answers requests) that:

- answers a **work route** and a **health route**
- prints one line for each request
- finishes properly when asked to stop with `SIGTERM`

**What you are building, seen from outside:**

| You send | It answers | Meaning |
| --- | --- | --- |
| `GET /work` | `200` and a number | "Here is the result" |
| `GET /health` | `200` and `ok` | "I am running and can answer" |
| `GET /anything-else` | `404` | "I have no such thing" |

**Refreshers.**

- *Names and requests:* a client opens a TCP connection to an address and port, sends an HTTP request such as `GET /health`, and gets back a status code and usually some text.
- *Minimal Python:* you can write functions that return values, use lists, dictionaries and loops, and handle exceptions.

**When this procedure applies.** Use it for a small program that must listen for requests and be stopped by another program or person. Later chapters reuse this service.

**Setup.** Use your Linux lab VM with `python3` (the output here comes from 3.12) and `curl`, a command that sends an HTTP request and prints the reply.

---

> [!question] Entry Prediction  
> Save this as `naive.py`. `serve_forever()` means "handle requests in an endless loop". `BaseHTTPRequestHandler` is Python's ready-made request reader.
>
> 
>
```python
import os
from http.server import BaseHTTPRequestHandler, HTTPServer

server = HTTPServer(("127.0.0.1", 8000), BaseHTTPRequestHandler)
print(f"listening, pid={os.getpid()}", flush=True)
try:
    server.serve_forever()
except KeyboardInterrupt:
    print("stopped cleanly")
```
>
> Pressing **Ctrl+C** prints `stopped cleanly`. Now you start it again and, from a second terminal, run `kill <PID>`.
>
> 1. Does `stopped cleanly` print?
> 2. What does `echo $?` show in the first terminal afterward?
>
> Write down both answers, then run it.

> [!check]- Answer & Why
>
> 1. **No.** The shell prints `Terminated`.
> 2. **143**, which is 128 + 15. The shell reports "ended by signal number N" as 128 + N, and `SIGTERM` is number 15.
>
> Ctrl+C sends a **different signal**, `SIGINT`. Python turns `SIGINT` into the `KeyboardInterrupt` exception, so your `except` runs. Python does nothing of the kind for `SIGTERM`. The kernel's default action applies and the process ends on the spot. No `except` block runs, and no `finally` block either.
>
> **Handling Ctrl+C does not handle SIGTERM.**

---

### Conceptual Why + Worked Example

You need four ideas. Each one answers a practical question.

#### 1. Request handlers and routes: "which code answers this request?"

A **route** is a path the service recognizes, such as `/health`. A **request handler** is the code that runs when a request arrives. It looks at the path and picks a reply.

Python's library asks you to write the handler as a **class**, which is a named bundle of functions. You need only this much about classes:

- `class Handler(BaseHTTPRequestHandler):` means "start from the ready-made request reader, then add or replace the functions below".
- A function inside a class is called a **method**.
- The first input of each method, `self`, stands for the handler working on the current request. So `self.path` is the path that this request asked for.
- A method named `do_GET` is run for every `GET` request.

#### 2. Binding a host and port: "where do requests arrive?"

To **bind** is to claim an address and port so that the kernel delivers connections there to your program. You met listening sockets and the two kinds of address earlier:

- `127.0.0.1` (loopback) accepts connections only from the same machine.
- `0.0.0.0` accepts connections on all of the machine's IPv4 interfaces.

This unit uses `127.0.0.1`, the safer default. In the code, `("127.0.0.1", 8000)` is a **tuple**: a fixed group of values in parentheses.

#### 3. Logging to standard output: "what did it do?"

A **log** is a running record of events. **Standard output** is file descriptor 1. If the program writes there, whoever starts it can choose where the lines go: screen, file, or pipe.

Two details matter:

- The ready-made handler logs to standard **error** (descriptor 2) by default, so you replace its `log_request` method.
- When output goes to a file or pipe, Python usually holds text in memory (a **buffer**) before writing it. `flush=True` means "write it now".

#### 4. Signal handlers: "what happens when someone says stop?"

A **signal handler** is a function you register so that it runs when a particular signal arrives.

| How you stop it | Signal | If a Python program does nothing special |
| --- | --- | --- |
| Ctrl+C | `SIGINT` (2) | Raises `KeyboardInterrupt` |
| `kill PID` | `SIGTERM` (15) | Ends immediately |
| `kill -9 PID` | `SIGKILL` (9) | Ends immediately, and this cannot be changed |

The safe design is to have the handler **only leave a note** (set a **flag**, a True/False value). The main loop reads the note between requests. The request being served is allowed to finish. This is the same idea as the shell's cleanup `trap`: register now, run when the event happens.

#### The complete worked example

Save as `service.py`:

```python
import os
import signal
from http.server import BaseHTTPRequestHandler, HTTPServer

HOST = "127.0.0.1"
PORT = 8000
state = {"stop": False}                    # the note the signal handler leaves

def do_work():
    total = 0
    for n in range(1000):                  # n = 0, 1, ... 999
        total = total + n * n
    return total

class Handler(BaseHTTPRequestHandler):
    timeout = 5                            # drop a connection silent for 5 s

    def do_GET(self):                      # routing
        if self.path == "/health":
            self.reply(200, "ok\n")
        elif self.path == "/work":
            self.reply(200, f"{do_work()}\n")
        else:
            self.reply(404, "no such route\n")

    def reply(self, status, text):
        body = text.encode()               # the network carries bytes, not text
        self.send_response(status)         # status line (also calls log_request)
        self.send_header("Content-Type", "text/plain")
        self.send_header("Content-Length", str(len(body)))
        self.end_headers()                 # blank line: headers are over
        self.wfile.write(body)             # the body

    def log_request(self, code="-", size="-"):
        print(f'"{self.requestline}" -> {code}', flush=True)

def request_stop(signum, frame):           # Python supplies these two inputs
    state["stop"] = True

signal.signal(signal.SIGTERM, request_stop)    # kill PID
signal.signal(signal.SIGINT, request_stop)     # Ctrl+C

server = HTTPServer((HOST, PORT), Handler)     # bind and listen
server.timeout = 0.5                           # handle_request waits at most 0.5 s
print(f"listening on {HOST}:{PORT} pid={os.getpid()}", flush=True)

while not state["stop"]:
    server.handle_request()                    # serve at most one request

server.server_close()                          # give the port back
print("stopped cleanly", flush=True)
```

An **f-string** (`f"..."`) replaces each `{...}` with the value inside it.

#### Why each step is there

| Step | Reason |
| --- | --- |
| `reply` is one shared method | Every route then sends a complete response the same way |
| `Content-Length` | Tells the client how many bytes of body to expect |
| `request_stop` has no parentheses in `signal.signal(...)` | You hand over the function for later. Parentheses would call it now |
| Signals are registered **before** "listening" is printed | Once the service announces itself, a stop request is already handled |
| `while` with `handle_request()` | Gives your code a place to check the flag between requests |
| `server.timeout = 0.5` | With no traffic, the loop still comes around to check the flag |
| Falling off the end of the file | Gives exit status 0, meaning success |

#### Trace it

Terminal 1:

```bash
python3 service.py
```

Terminal 2:

```bash
curl -i http://127.0.0.1:8000/health    # -i also shows status and headers
curl http://127.0.0.1:8000/work
curl -i http://127.0.0.1:8000/nope
kill <PID printed in terminal 1>
```

Replies in terminal 2 (first one shown with some headers left out):

```text
HTTP/1.0 200 OK
Content-Type: text/plain
Content-Length: 3

ok
```

`/work` returns `332833500`, and `/nope` begins with `HTTP/1.0 404 Not Found`.

Terminal 1 shows (your PID will differ):

```text
listening on 127.0.0.1:8000 pid=4312
"GET /health HTTP/1.1" -> 200
"GET /work HTTP/1.1" -> 200
"GET /nope HTTP/1.1" -> 404
stopped cleanly
```

Then `echo $?` prints `0`.

#### The stop path as a picture

```mermaid
flowchart TD
    A{"Stop flag set?"} -->|no| B["handle_request: wait up to 0.5 s"]
    B -->|request arrived| C["do_GET: pick route, log, reply"]
    B -->|nothing arrived| A
    C --> A
    K["kill PID sends SIGTERM"] -.-> H["request_stop sets the flag"]
    H -.->|read at the next check| A
    A -->|yes| D["server_close, print, exit status 0"]
```

**The general rule:** *bind, route, log, and on a stop signal finish the current job before leaving.*

---

### Faded Example

> [!question] Fill the five gaps  
> This service listens on port **8001**. `/letters` must return the total number of letters in `WORDS`, `/health` must return `ok`, and other paths must return 404. Replace each `...` (a placeholder that does nothing), then run it and stop it with `kill`.
>
> 
>
```python
import os
import signal
from http.server import BaseHTTPRequestHandler, HTTPServer

WORDS = ["pid", "port", "signal"]
state = {"stop": False}

def total_letters():
    total = 0
    for word in WORDS:
        total = total + len(word)
    return total

class Handler(BaseHTTPRequestHandler):
    timeout = 5

    def do_GET(self):
        ...   # GAP 1: the three routing cases

    def reply(self, status, text):
        body = text.encode()
        self.send_response(status)
        self.send_header("Content-Type", "text/plain")
        self.send_header("Content-Length", str(len(body)))
        self.end_headers()
        self.wfile.write(body)

    def log_request(self, code="-", size="-"):
        ...   # GAP 2: log the request so it is visible at once

def request_stop(signum, frame):
    ...       # GAP 3

...           # GAP 4: connect both stop signals to the handler

server = HTTPServer(("127.0.0.1", 8001), Handler)
server.timeout = 0.5
print(f"listening on 8001 pid={os.getpid()}", flush=True)

...           # GAP 5: serve until asked to stop

server.server_close()
print("stopped cleanly", flush=True)
```

> [!check]- Answer & Why  
> **Gap 1**
>
> 
>
```python
if self.path == "/health":
    self.reply(200, "ok\n")
elif self.path == "/letters":
    self.reply(200, f"{total_letters()}\n")
else:
    self.reply(404, "no such route\n")
```
>
> `/letters` returns 3 + 4 + 6 = **13**. Without the `else`, an unknown path gets no reply at all.
>
> **Gap 2**
>
> 
>
```python
print(f'"{self.requestline}" -> {code}', flush=True)
```
>
> `print` writes to standard output, and `flush=True` stops the line from waiting in the buffer.
>
> **Gap 3**
>
> 
>
```python
state["stop"] = True
```
>
> The handler only leaves the note. It does not end the program in the middle of a reply.
>
> **Gap 4**
>
> 
>
```python
signal.signal(signal.SIGTERM, request_stop)
signal.signal(signal.SIGINT, request_stop)
```
>
> These are two separate signals, so each needs its own registration.
>
> **Gap 5**
>
> 
>
```python
while not state["stop"]:
    server.handle_request()
```
>
> The loop must *read* the flag. A handler that sets a flag nobody checks leaves a program that ignores `SIGTERM`.

---

### Boundary Conditions & Failure Modes

#### Where "clean exit" stops being true

- **`SIGKILL` cannot be handled.** Trying to register a handler for it raises an error. The kernel OOM killer uses `SIGKILL`, so your cleanup code will not run then.
- **The signal must reach your process.** `kill` sends to the PID you name. If a wrapper script started the service and you signal only the wrapper, the service may keep running.
- **Only the request in hand finishes.** Connections still waiting their turn are dropped when the port closes.
- **A long request delays exit.** The flag is checked only after the current request ends.
- **A silent client can hold the service.** Without the handler's `timeout = 5`, a client that connects and sends nothing would block other requests and the exit for as long as it stays connected.

#### Other ways it breaks

| Symptom | Cause | What to do |
| --- | --- | --- |
| `OSError: [Errno 98] Address already in use` | Another process is listening on that port, often an old copy of yours | Stop that process or choose another port |
| Another machine cannot connect | Bound to `127.0.0.1` | Bind `0.0.0.0` only when outside access is intended |
| `/health?x=1` returns 404 | `self.path` includes the part after `?` | Compare `self.path.split("?")[0]`, the text before the first `?` |
| Log file stays empty while requests succeed | Output is waiting in the buffer | Use `flush=True` |
| Program hangs after you add `server.shutdown()` to the signal handler | With `serve_forever()` in the same single line of execution, each waits for the other | Use the flag and `handle_request()` loop |
| `/health` does not answer during slow work | This server handles one request at a time | Accept it here. This design does not serve requests simultaneously |

#### What this does not give you

A `200` from `/health` shows that the process can answer. It does **not** show that `/work` gives correct results. Also, Python's documentation advises against using `http.server` in production because it has only basic security checks. Treat this service as a learning and lab tool.

---

### Exit Check (Unassisted Problem & Transfer)

Close the examples above. Work from a blank file.

> [!question] Problem 1: build it unaided  
> Write `shop.py`:
>
> - listens on `127.0.0.1`, port **9000**
> - `/total` returns the sum of the values in `PRICES = {"disk": 40, "cable": 5, "fan": 15}`, computed with a loop
> - `/health` returns `ok`
> - other paths return 404
> - logs every request to standard output
> - on `SIGTERM`, prints `stopped cleanly` and exits with status 0
>
> **Acceptance test.** Here `&` runs a program in the background, `$!` is its PID, and `wait` collects its exit status.
>
> 
>
```bash
python3 shop.py > shop.log &
PID=$!
sleep 1
curl -i http://127.0.0.1:9000/health
curl http://127.0.0.1:9000/total
curl -i http://127.0.0.1:9000/nope
cat shop.log     # all three requests must already be listed
kill $PID
wait $PID
echo $?          # must print 0
cat shop.log     # must now end with: stopped cleanly
```

> [!check]- Answer & Why
>
> 
>
```python
import signal
from http.server import BaseHTTPRequestHandler, HTTPServer

PRICES = {"disk": 40, "cable": 5, "fan": 15}
state = {"stop": False}

class Handler(BaseHTTPRequestHandler):
    timeout = 5

    def do_GET(self):
        if self.path == "/health":
            self.reply(200, "ok\n")
        elif self.path == "/total":
            total = 0
            for name in PRICES:
                total = total + PRICES[name]
            self.reply(200, f"{total}\n")
        else:
            self.reply(404, "no such route\n")

    def reply(self, status, text):
        body = text.encode()
        self.send_response(status)
        self.send_header("Content-Type", "text/plain")
        self.send_header("Content-Length", str(len(body)))
        self.end_headers()
        self.wfile.write(body)

    def log_request(self, code="-", size="-"):
        print(f'"{self.requestline}" -> {code}', flush=True)

def request_stop(signum, frame):
    state["stop"] = True

signal.signal(signal.SIGTERM, request_stop)
server = HTTPServer(("127.0.0.1", 9000), Handler)
server.timeout = 0.5

while not state["stop"]:
    server.handle_request()

server.server_close()
print("stopped cleanly", flush=True)
```
>
> `/total` returns **60**.
>
> **Check your own version against the reasons:**
>
> - Status **143** means `SIGTERM` was not handled.
> - A log that is empty at the first `cat` means the output was not flushed.
> - `kill` that appears to do nothing means the loop never reads the flag, or never gets a turn to.
> - Registering `SIGINT` too is good practice, though this test does not require it.

> [!question] Problem 2: a new situation with no HTTP  
> This program processes jobs. `time.sleep(2)` pauses for two seconds to stand in for real work.
>
> 
>
```python
import time

done = 0
for job in ["a", "b", "c", "d", "e"]:
    print("start", job, flush=True)
    time.sleep(2)
    print("done", job, flush=True)
    done = done + 1
print(f"finished {done} jobs", flush=True)
```
>
> Change it so that on `SIGTERM` it finishes the current job, starts no new one, prints the summary, and exits with status 0. Then explain what would happen with `kill -9`.

> [!check]- Answer & Why
>
> 
>
```python
import signal
import time

state = {"stop": False}

def request_stop(signum, frame):
    state["stop"] = True

signal.signal(signal.SIGTERM, request_stop)

done = 0
for job in ["a", "b", "c", "d", "e"]:
    if state["stop"]:
        break                      # leave the loop
    print("start", job, flush=True)
    time.sleep(2)
    print("done", job, flush=True)
    done = done + 1
print(f"finished {done} jobs", flush=True)
```
>
> The pattern carries over unchanged: **the handler leaves a note, and the work loop reads it at a safe point.** For the service, the safe point is between requests. Here it is between jobs. After the handler returns, the interrupted pause continues for its remaining time, so the current job completes.
>
> With `kill -9`, the process ends at once. The current job is left half done and the summary never prints. No code change can prevent that.

---

### Retention Anchors

**Decision triggers**

- "It must answer requests" → bind a host and port, then route by path.
- "Something else will stop it" → handle `SIGTERM`.
- "I need to see what it did" → print to standard output and flush.
- "Stopping halfway would leave work broken" → set a flag, and check it between units of work.

**Invariants**

- Ctrl+C is `SIGINT`. `kill PID` is `SIGTERM`. Handling one does not handle the other.
- `SIGKILL` can never be handled.
- Every request gets a reply, including unknown paths.
- A clean exit ends with status **0**.

**Common error traps**

- Testing shutdown only with Ctrl+C. **Test with `kill`.**
- Writing `request_stop()` when registering, where you need `request_stop`.
- Setting the flag but looping with `serve_forever()`, which never reads it.
- Assuming that a healthy `/health` means the work is correct.

**One-line recall:** *Bind, route, log, and leave when asked, but finish what is in your hands first.*
