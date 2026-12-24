## Your First Dockerfile from Blank

### Advance Organizer

**Goal.** Starting from an empty file, write the recipe that turns your HTTP service into an image. Then, for any `docker run` line, say which command will start inside the container.

**What you already have**

- `docker run` takes an image, adds a writable layer over its read-only layers, sets up namespaces and cgroups, and starts one process as PID 1.
- Your HTTP service is a program that binds a host and port and answers requests with a handler.

**When this procedure applies.** Use it when you have a program's files and want an image that can start that program the same way on any compatible Docker host.

**Terms used below**

| Term | Plain meaning |
| --- | --- |
| Dockerfile | A plain text file, named `Dockerfile`, holding the recipe for an image |
| Build | Running that recipe once, with `docker build`, to produce an image |
| Instruction | One step of the recipe, starting with a keyword such as `COPY` |
| Base image | An existing image that yours starts from |
| Argument | A word after a program's name that the program receives. In `ls /app`, `/app` is an argument |
| `curl` | A command-line program that sends an HTTP request and prints the reply |

**The service used here.** Yours may differ, so this unit uses a small standard-library Python version. Work in your lab VM with Docker Engine installed. Make a folder `hello/` and save this as `hello/server.py`:

```python
import logging
import signal
import sys
from http.server import BaseHTTPRequestHandler, HTTPServer

logging.basicConfig(stream=sys.stdout, level=logging.INFO, format="%(message)s")

class Handler(BaseHTTPRequestHandler):
    def do_GET(self):
        if self.path == "/health":
            status, body = 200, b"ok\n"
        else:
            status, body = 404, b"not found\n"
        self.send_response(status)
        self.send_header("Content-Length", str(len(body)))
        self.end_headers()
        self.wfile.write(body)

def stop(signum, frame):
    logging.info("got SIGTERM, exiting")
    sys.exit(0)

# sys.argv holds the program's arguments; sys.argv[1] is the first one after the script name
port = int(sys.argv[1]) if len(sys.argv) > 1 else 8000
signal.signal(signal.SIGTERM, stop)   # PID 1 ignores SIGTERM unless it has a handler
logging.info("listening on 0.0.0.0:%d", port)
HTTPServer(("0.0.0.0", port), Handler).serve_forever()
```

It binds `0.0.0.0` (all interfaces) because traffic reaches a container through its network interface, not its loopback.

---

> [!question] Entry Prediction  
> A first attempt at `hello/Dockerfile` looks like this:
>
> 
>
```dockerfile
FROM python:3.13-slim
COPY server.py /app/server.py
RUN date -u > /app/built-at.txt
EXPOSE 8000
CMD ["python3", "/app/server.py"]
```
>
> You build it, then start a container with `docker run -d --name web hello-http` (`-d` means "run in the background").
>
> 1. What does `curl http://localhost:8000/health` on the host print?
> 2. You start a second container five minutes later. Do the two containers' `built-at.txt` files show different times?

> [!check]- Answer & Why
>
> 1. **The connection is refused** (assuming nothing else on the host uses port 8000). `EXPOSE 8000` only records a note in the image saying "this program expects to use port 8000". It creates no destination NAT rule. Publishing is done by `-p` on `docker run`.
> 2. **No, they are identical.** `RUN` executed during the build. Its result, a file, was saved into the image. Both containers read that same saved file. Starting a container does not run `RUN` again.

---

### Conceptual Why + Worked Example

#### Two different moments

An image is a stack of filesystem layers plus a **config** (settings such as which program to start). A Dockerfile produces both. The key skill is knowing *when* each line matters.

```mermaid
flowchart TD
    CTX["Build context: the hello/ folder"]
    subgraph BUILD["docker build: happens once"]
        F["FROM: start with the base image"] --> C["COPY: add a layer holding server.py"]
        C --> R["RUN: run date in a temporary container, save the file changes as a layer"]
        R --> M["EXPOSE, ENTRYPOINT, CMD: record settings in the config"]
    end
    CTX --> C
    M --> IMG["Image hello-http"]
    IMG -->|docker run| W1["Container web: server starts now"]
    IMG -->|docker run| W2["Container web2: server starts now"]
```

#### The build context

In `docker build -t hello-http .`:

- `-t hello-http` gives the image a name.
- The final `.` means "the current folder is the **build context**".

The build context is the set of files the builder is allowed to copy from. The builder is part of the Docker engine, a separate program from your shell, so you must tell it which folder to use. By default it looks for a file named `Dockerfile` at the top of that folder.

```
hello/              <- build context
├── Dockerfile
└── server.py
```

#### The complete Dockerfile

Replace the first attempt with this:

```dockerfile
# Start from an image that already contains Linux userland files and Python 3.13
FROM python:3.13-slim

# Left path: inside the build context. Right path: inside the image
COPY server.py /app/server.py

# Runs NOW, during the build. tee prints the time and also saves it
RUN date -u | tee /app/built-at.txt

# A note about the port. Publishes nothing
EXPOSE 8000

# The fixed part of the start command
ENTRYPOINT ["python3", "/app/server.py"]

# The default arguments, replaceable at docker run
CMD ["8000"]
```

| Line | Why it is needed | Adds files? |
| --- | --- | --- |
| `FROM` | Your program needs an interpreter and its libraries in the container's root filesystem. Every Dockerfile here starts with it | Brings the base layers |
| `COPY` | The container cannot see your host folder. The code must be put into the image | Yes |
| `RUN` | Prepares the filesystem ahead of time. Real projects often use it to install software | Yes, whatever the command changed |
| `EXPOSE` | Tells readers and tools the intended port | No, config only |
| `ENTRYPOINT` | Says which program this image is *for* | No, config only |
| `CMD` | Supplies a default that a user can override | No, config only |

Write `ENTRYPOINT` and `CMD` as **bracketed lists of double-quoted words**, exactly as shown. Each quoted item is the program name or one argument.

#### Build and inspect

From inside `hello/`:

```bash
docker build --progress=plain -t hello-http .
docker image inspect hello-http \
  --format '{{json .Config.Entrypoint}} {{json .Config.Cmd}}'
```

`--progress=plain` shows the full output, so you can watch `date` print **during the build**. The second command reads the image config and should print:

```
["python3","/app/server.py"] ["8000"]
```

#### Run and verify

```bash
docker run -d --name web -p 8080:8000 hello-http
curl http://localhost:8080/health        # ok
docker logs web                          # listening on 0.0.0.0:8000 ...
```

`-p 8080:8000` reads as **host port : container port**. It sets up the destination NAT you studied with bridges: traffic for host port 8080 is delivered to port 8000 in the container.

Now test when `RUN` happened. `docker exec` starts an extra program inside a running container's namespaces, much like `nsenter`.

```bash
docker run -d --name web2 hello-http
docker exec web  cat /app/built-at.txt
docker exec web2 cat /app/built-at.txt   # same time as web
docker rm -f web web2                    # force-remove both
```

#### Predicting the final command

**ENTRYPOINT** is the start of the command. **CMD** is the default tail. Any words you type **after the image name** replace the whole CMD.

```mermaid
flowchart TD
    A{"Was --entrypoint given?"}
    A -->|yes| B["Flag value + words after the image name. The image's CMD is ignored"]
    A -->|no| C{"Any words after the image name?"}
    C -->|yes| D["ENTRYPOINT + those words"]
    C -->|no| E["ENTRYPOINT + CMD"]
```

Trace each case with `ENTRYPOINT ["python3", "/app/server.py"]` and `CMD ["8000"]`. (`--rm` deletes the container after it exits.)

| You type | Final command in the container | Result |
| --- | --- | --- |
| `docker run --rm hello-http` | `python3 /app/server.py 8000` | Serves on 8000 |
| `docker run --rm hello-http 9000` | `python3 /app/server.py 9000` | Serves on 9000 |
| `docker run --rm hello-http ls /app` | `python3 /app/server.py ls /app` | `int("ls")` raises an exception; exit status 1 |
| `docker run --rm --entrypoint ls hello-http /app` | `ls /app` | Lists the files |
| `docker run --rm --entrypoint python3 hello-http` | `python3` | No input is attached, so Python exits at once |

The third row is the one to remember. With an ENTRYPOINT set, extra words do not become a new program. They become **arguments to your program**.

---

### Faded Example

A second service, `greeter.py`, takes a greeting word as its first argument and serves it on port 8000.

```
project/
├── Dockerfile
└── app/
    └── greeter.py
```

```python
import signal
import sys
from http.server import BaseHTTPRequestHandler, HTTPServer

greeting = sys.argv[1]

class Handler(BaseHTTPRequestHandler):
    def do_GET(self):
        body = (greeting + "\n").encode()
        self.send_response(200)
        self.send_header("Content-Length", str(len(body)))
        self.end_headers()
        self.wfile.write(body)

def stop(signum, frame):
    sys.exit(0)

signal.signal(signal.SIGTERM, stop)
HTTPServer(("0.0.0.0", 8000), Handler).serve_forever()
```

> [!question] Fill in the five blanks  
> Requirements: the program lives at `/srv/greeter.py` in the image. The Python version is recorded in `/srv/version.txt` at build time. The default greeting is `hello`, and a user can change it by typing only a new word after the image name.
>
> 
>
```dockerfile
FROM python:3.13-slim
COPY ______ /srv/greeter.py
______ python3 --version > /srv/version.txt
______ ["______", "/srv/greeter.py"]
CMD ______
```
>
> Then: you are in the folder **above** `project/`. Write the build command for an image named `greeter`. What final command does `docker run --rm -p 8081:8000 greeter kumusta` start?

> [!check]- Answer & Why
>
> 
>
```dockerfile
FROM python:3.13-slim
COPY app/greeter.py /srv/greeter.py
RUN python3 --version > /srv/version.txt
ENTRYPOINT ["python3", "/srv/greeter.py"]
CMD ["hello"]
```
>
> 
>
```bash
docker build -t greeter project/
```
>
> Final command: `python3 /srv/greeter.py kumusta`.
>
> - `COPY` source paths are measured from the **context** (`project/`), not from where your shell is. So it is `app/greeter.py`, not `project/app/greeter.py`.
> - `RUN` is right because the version file should be created once, at build time.
> - The program goes in ENTRYPOINT and the changeable word in CMD, so typing `kumusta` replaces only the greeting.
> - `-p` comes before the image name, so Docker reads it. `kumusta` comes after, so your program receives it.

---

### Boundary Conditions & Failure Modes

The command rule above applies to `ENTRYPOINT` and `CMD` written as double-quoted lists. Other ways of writing them behave differently, so use lists for now.

**Build-time failures**

| Situation | What happens | Why |
| --- | --- | --- |
| `COPY ../config.txt /app/` | Fails as "not found" unless the context has its own `config.txt` | The builder stays inside the context; current builders strip the `../` |
| A `RUN` command exits nonzero | The build stops | A failed step cannot produce a trustworthy layer |
| `RUN python3 /app/server.py` | The build hangs (Ctrl+C to cancel) | The build waits for the command to finish, and a server does not |
| `RUN some-server &` | No server is running in later containers | `RUN` saves file changes, never live processes |

**Run-time surprises**

| Situation | What happens |
| --- | --- |
| You edit `server.py` but do not rebuild | New containers still run the old copy in the image |
| `-p 8080:8000 hello-http 9000` | Requests fail: NAT delivers to 8000, the program listens on 9000. Use `-p 8080:9000` |
| Program binds `127.0.0.1` | `-p` does not help, because it listens only on the container's loopback |
| `hello-http -p 8080:8000` | Nothing is published. The program receives `-p` as an argument and crashes |

**Where the simple rules bend**

- **CMD only, no ENTRYPOINT:** words after the image name replace the *entire* command. `docker run that-image ls /app` really runs `ls /app`.
- **Inherited settings:** the Python base image has `CMD ["python3"]`. If you set neither line, your image inherits it. If you set an ENTRYPOINT, the inherited CMD is cleared.
- **Repeats:** if a Dockerfile has two `CMD` lines, only the last one counts. The same holds for `ENTRYPOINT`.
- **EXPOSE is not useless:** `docker run -P` (capital P) publishes every exposed port to a host port that Docker picks. `EXPOSE` alone still publishes nothing.
- **Reaching an unpublished port:** on a Linux host using the default bridge, you can still connect to the container's own IP address. What is missing without `-p` is the mapping from a host port.

---

### Exit Check (Unassisted Problem & Transfer)

Close the worked example before you start.

> [!question] Problem 1: from a blank file  
> You are in `~/work/inventory`, which contains `src/api.py`. The program takes two arguments, a port and then a mode: `api.py 8000 live`. Its code reads the first as a number.
>
> Write the Dockerfile so that:
>
> - it starts from `python:3.13-slim`;
> - the program is at `/opt/api/api.py` in the image;
> - the output of `uname -s` is saved to `/opt/api/build-info.txt` during the build;
> - port 8000 is documented;
> - it always runs `api.py` with `python3`, defaulting to port `8000` and mode `live`.
>
> Write the build command (image name `inventory-api`) and a background run command serving on host port 9090. Then give the final command for each:
>
> a. `docker run inventory-api`  
> b. `docker run inventory-api 8000 test`  
> c. `docker run inventory-api test`  
> d. `docker run --entrypoint cat inventory-api /opt/api/build-info.txt`  
> e. `docker run inventory-api -p 9090:8000`

> [!check]- Answer & Why
>
> 
>
```dockerfile
FROM python:3.13-slim
COPY src/api.py /opt/api/api.py
RUN uname -s > /opt/api/build-info.txt
EXPOSE 8000
ENTRYPOINT ["python3", "/opt/api/api.py"]
CMD ["8000", "live"]
```
>
> 
>
```bash
docker build -t inventory-api .
docker run -d -p 9090:8000 inventory-api
```
>
| Case | Final command | Why |
| --- | --- | --- |
| a | `python3 /opt/api/api.py 8000 live` | No extra words, so CMD is used |
| b | `python3 /opt/api/api.py 8000 test` | Extra words replace CMD |
| c | `python3 /opt/api/api.py test` | CMD is replaced **as a whole**, not item by item. `test` lands where the port belongs, so reading it as a number fails |
| d | `cat /opt/api/build-info.txt` | The flag replaces ENTRYPOINT and drops the image's CMD |
| e | `python3 /opt/api/api.py -p 9090:8000` | Words after the image name go to the program. Nothing is published |

> [!question] Problem 2: diagnose a colleague's image
>
> 
>
```dockerfile
FROM python:3.13-slim
COPY server.py /app/server.py
RUN python3 /app/server.py
EXPOSE 8000
```
>
> They say: "The build never finishes. I wanted `RUN` to start my server in each container, and `EXPOSE` to make it reachable on my machine."
>
> 1. Why does the build hang?
> 2. If they only delete the `RUN` line and rebuild, what does `docker run -d` on that image start, and what happens?
> 3. Give the corrected lines and the run command.

> [!check]- Answer & Why
>
> 1. `RUN` executes during the build. The server calls `serve_forever()`, so the step never finishes and the build cannot move on.
> 2. It starts `python3`, inherited from the base image's CMD. With no input attached, Python exits immediately, so the container stops. Your server is in the image, but nothing asked for it to start.
> 3. Replace the `RUN` line with a start setting:
>
> 
>
```dockerfile
FROM python:3.13-slim
COPY server.py /app/server.py
EXPOSE 8000
ENTRYPOINT ["python3", "/app/server.py"]
CMD ["8000"]
```
>
> 
>
```bash
docker build -t server .
docker run -d -p 8000:8000 server
```
>
> `ENTRYPOINT` and `CMD` record what to start later. `-p` is what publishes the port; `EXPOSE` only documents it.

---

### Retention Anchors

**Decision triggers**

| When you think... | Use |
| --- | --- |
| "I need an interpreter or base files" | `FROM` |
| "This file from my project must be in the image" | `COPY` |
| "Do this once while preparing the image" | `RUN` |
| "This is the program the image exists to run" | `ENTRYPOINT` |
| "This is a default the user may change" | `CMD` |
| "The host must reach this port" | `-p` at `docker run` |

**Invariants**

- `RUN` happens at **build** time. `ENTRYPOINT` and `CMD` take effect at **run** time.
- Final command = ENTRYPOINT + (words after the image name, or CMD if there are none).
- `COPY` sources come from the build context.
- In `docker run [options] IMAGE [arguments]`, the image name is the dividing line: options are for Docker, arguments are for the container.

**Error traps**

- Treating `EXPOSE` as publishing.
- Starting a server with `RUN`.
- Expecting one extra word to replace just one item of CMD.
- Putting `-p` after the image name.
- Using single quotes inside the brackets. The list needs double quotes.
