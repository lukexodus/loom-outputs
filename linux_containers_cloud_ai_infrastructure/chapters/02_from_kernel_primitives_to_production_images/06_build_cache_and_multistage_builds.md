## Build Cache and Multi-Stage Builds

### Advance Organizer

**Goal.** Given a file change, predict which Dockerfile steps run again. Then restructure the Dockerfile so rebuilds reuse more work and the shipped image is smaller.

**Refresher (ch02.it05).** A Dockerfile is a list of instructions such as `FROM`, `COPY`, `RUN` and `CMD` that `docker build` follows, using files from the build context, to produce an image.

**Revisit (ch02.it02).** overlayfs stacks read-only **lower** directories under a writable **upper** one and shows them as one **merged** view. Deleting a lower file leaves it in place and writes a **whiteout**, a marker that hides it. Image layers follow the same rule.

**When this applies.** Use it when rebuilds feel slow, or when an image contains tools that were needed only to build it.

**Terms used here**

| Term | Plain meaning |
| --- | --- |
| Builder | The part of Docker that carries out the Dockerfile (BuildKit in current Docker) |
| Cache | Saved results of earlier build steps |
| Cache hit / miss | A saved result can be reused / the step must run |
| Invalidation | A saved result no longer qualifies for reuse |
| Runtime image | The final image that you ship and run |

`WORKDIR /app` also appears below. It sets the folder that later instructions work in.

> [!question] Entry Prediction
>
> 
>
```dockerfile
FROM python:3.12-slim
WORKDIR /app
COPY . .
RUN pip install --no-cache-dir -r requirements.txt
CMD ["python", "app.py"]
```
>
> (`pip` installs Python packages. `--no-cache-dir` stops pip keeping its own downloaded copies. That is separate from the build cache.)
>
> 1. You change one character in `app.py`. Does `pip install` run again?
> 2. One `RUN` creates a 100 MiB file and the next `RUN` deletes it. Does the image shrink back?

> [!check]- Answer & Why
>
> 1. **Yes.** `COPY . .` includes `app.py`, so that step misses. Every step below it then runs again, even though your package list did not change.
> 2. **No.** The second step adds a whiteout. The bytes remain in the earlier layer.

---

### Conceptual Why + Worked Example

#### Part 1: Watch the cache miss

Work in your lab VM. Make a folder with these two files.

`requirements.txt`:

```text
requests
```

`app.py`:

```python
from http.server import BaseHTTPRequestHandler, HTTPServer
import requests

class Handler(BaseHTTPRequestHandler):
    def do_GET(self):
        self.send_response(200)
        self.end_headers()
        self.wfile.write(f"ok, requests {requests.__version__}\n".encode())

HTTPServer(("0.0.0.0", 8000), Handler).serve_forever()
```

Save the Dockerfile from the Entry Prediction as `Dockerfile.naive`. Build it, change `app.py`, and build again. The `-f` option picks which Dockerfile to use.

```bash
docker build -f Dockerfile.naive -t web:naive .
echo '# one small edit' >> app.py
docker build -f Dockerfile.naive -t web:naive .
```

The second build reports something like this (trimmed):

```text
=> CACHED [2/4] WORKDIR /app
=> [3/4] COPY . .
=> [4/4] RUN pip install --no-cache-dir -r requirements.txt
```

`CACHED` means a hit. The last two lines lack it, so they ran.

#### Part 2: The rule behind that trace

The builder goes through a stage from top to bottom and decides about each step:

```mermaid
flowchart TD
    A["Next instruction"] --> B{"Did an earlier step in this stage miss?"}
    B -- "Yes" --> R["Run it"]
    B -- "No" --> C{"Same instruction text on the same starting result?"}
    C -- "No" --> R
    C -- "Yes" --> D{"If it copies files: same contents and permissions?"}
    D -- "No" --> R
    D -- "Yes, or copies nothing" --> H["Reuse saved result: CACHED"]
```

Two details decide most predictions:

- **`COPY` looks at the files.** It compares a checksum (a short fingerprint) of contents and metadata such as permission bits. A new modification time alone does not count, so `touch app.py` still hits.
- **`RUN` looks at the command text.** The builder does not run the command to see whether its result would differ today.

#### Part 3: Reorder the instructions

**Misconception to drop: "Instruction order does not affect rebuild time."** Order decides which steps sit below a miss.

Save this as `Dockerfile.ordered`. A Dockerfile comment needs its own line.

```dockerfile
FROM python:3.12-slim
WORKDIR /app
# Copy ONLY the package list. It changes rarely.
COPY requirements.txt .
# The slow step depends only on the lines above it.
RUN pip install --no-cache-dir -r requirements.txt
# Code changes often, so it goes after the slow step.
COPY . .
CMD ["python", "app.py"]
```

Build it once, edit `app.py`, and build again:

```text
=> CACHED [2/5] WORKDIR /app
=> CACHED [3/5] COPY requirements.txt .
=> CACHED [4/5] RUN pip install --no-cache-dir -r requirements.txt
=> [5/5] COPY . .
```

Suppose a long package list makes `pip install` take 40 s (an illustrative figure). Over 20 code edits, the naive order spends $20 \times 40 = 800$ s, about 13 minutes, reinstalling unchanged packages. The new order spends none of that time.

**The ordering principle:** put a step that changes rarely above a step that changes often, as long as each step still has the files it needs.

#### Part 4: Why deleting does not shrink an image

Each instruction that changes files saves those changes as a **layer**. Later layers cannot edit earlier ones. Test it with a new file, `Dockerfile.delete`. `dd` copies bytes, and here it writes 100 blocks of 1 MiB of random data.

```dockerfile
FROM python:3.12-slim
RUN dd if=/dev/urandom of=/big bs=1M count=100
RUN rm /big
```

```bash
docker build -f Dockerfile.delete -t demo:delete .
docker history demo:delete
```

`docker history` lists the size added by each instruction. The `dd` line shows about 105 MB ($100 \times 1{,}048{,}576$ bytes), and the `rm` line shows almost nothing. It does not show a negative size.

**Deleting in a later layer (svg_diagram)**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 680 250" width="100%" role="img">  
<title>A later delete hides a file but the earlier layer keeps its bytes (svg_diagram)</title>  
<rect x="0" y="0" width="680" height="250" fill="`#ffffff`" />  
<g font-family="sans-serif" font-size="14" fill="`#111111`">  
<text x="20" y="24" font-weight="bold">Stored layers (all shipped)</text>  
<rect x="20" y="38" width="380" height="56" fill="`#fde8e8`" stroke="`#b42318`" />  
<text x="34" y="61">Layer: RUN rm /big</text>  
<text x="34" y="82">whiteout that hides /big (almost 0 MB)</text>  
<rect x="20" y="104" width="380" height="56" fill="`#fff4d6`" stroke="`#a15c00`" />  
<text x="34" y="127">Layer: RUN dd ... of=/big</text>  
<text x="34" y="148">/big: about 105 MB, still stored</text>  
<rect x="20" y="170" width="380" height="56" fill="`#e8eefc`" stroke="`#1d4ed8`" />  
<text x="34" y="193">Base image layers</text>  
<text x="34" y="214">python:3.12-slim</text>  
<line x1="400" y1="132" x2="452" y2="132" stroke="`#111111`" stroke-width="2" />  
<polygon points="462,132 450,126 450,138" fill="`#111111`" />  
<rect x="466" y="90" width="196" height="84" fill="`#ecfdf3`" stroke="`#067647`" />  
<text x="480" y="116" font-weight="bold">Merged view</text>  
<text x="480" y="140">base files: visible</text>  
<text x="480" y="162">/big: not visible</text>  
</g>  
</svg>

**Misconception to drop: "Removing a file in a later instruction shrinks the image."** It only changes what the container sees.

If nothing else needs the file, create and delete it **inside one instruction**:

```dockerfile
RUN dd if=/dev/urandom of=/big bs=1M count=100 && rm /big
```

A layer records what is left when its instruction finishes, so `/big` never enters it.

#### Part 5: Multi-stage builds

Some Python packages contain C code that must be compiled while installing. That needs a **compiler** (here `gcc`), which the running service does not need. Removing it in a later `RUN` would not shrink the image, for the reason in Part 4.

A **multi-stage build** has more than one `FROM`. Each `FROM` starts a new **stage** with its own filesystem. The last stage becomes the image (by default), and it receives only what you copy into it.

We install into a **virtual environment** (venv), a self-contained folder holding Python packages and a `python` launcher. That gives us one folder to carry across. `apt-get` is the software installer in this base image. `requests` needs no compiler, so here `gcc` stands in for the build tools that other packages need.

Save this as `Dockerfile`:

```dockerfile
# Stage 1, named "build": a workshop that will not be shipped.
FROM python:3.12-slim AS build
# Tools change rarely, so they come first.
RUN apt-get update && apt-get install -y gcc libc6-dev
# Create the folder that will receive the packages.
RUN python -m venv /venv
WORKDIR /app
# Package list before install, so code edits do not affect this stage.
COPY requirements.txt .
RUN /venv/bin/pip install --no-cache-dir -r requirements.txt

# Stage 2: a fresh start with no gcc.
FROM python:3.12-slim
WORKDIR /app
# Carry over only the finished packages.
COPY --from=build /venv /venv
# Code changes most often, so it is last.
COPY app.py .
# Use the venv's Python, which can see the packages.
CMD ["/venv/bin/python", "app.py"]
```

```mermaid
flowchart LR
    subgraph B["Stage build: not shipped"]
        b1["Python base"] --> b2["gcc and headers"] --> b3["/venv with packages"]
    end
    subgraph F["Final stage: shipped"]
        f1["Python base"] --> f2["/venv"] --> f3["app.py"]
    end
    b3 -- "COPY --from=build" --> f2
```

Run it, then request it from a second terminal:

```bash
docker build -t web:multi .
docker run --rm -p 8000:8000 web:multi
curl localhost:8000
```

**Size, with illustrative figures:** base 130 MB, build tools 200 MB, venv 20 MB.

- One stage: $130 + 200 + 20 = 350$ MB.
- Two stages: $130 + 20 = 150$ MB, which is $200/350 \approx 57\%$ smaller.

Check your own figures with `docker image ls` and `docker history`. Column names vary between Docker versions.

**Rebuild prediction for this file:**

| You change | Stage `build` runs | Final stage runs |
| --- | --- | --- |
| `app.py` | nothing | `COPY app.py` |
| `requirements.txt` | `COPY requirements.txt`, `pip install` | `COPY --from=build`, `COPY app.py` |

In the second row, `app.py` is unchanged but is copied again because it sits below a miss. `COPY --from` is judged by the files it copies, so a rebuilt earlier stage matters only if those files differ.

---

### Faded Example

A report worker has `main.py`, a `src/` folder and `requirements.txt`. Its Dockerfile is slow and large:

```dockerfile
FROM python:3.12-slim
WORKDIR /app
COPY . .
RUN apt-get update && apt-get install -y gcc libc6-dev
RUN python -m venv /venv
RUN /venv/bin/pip install --no-cache-dir -r requirements.txt
RUN apt-get purge -y gcc libc6-dev
CMD ["/venv/bin/python", "main.py"]
```

(`apt-get purge` uninstalls software.)

> [!question] Faded Step  
> Name the cause of the slowness and the cause of the size. Then fill the four blanks and predict what runs after an edit to `main.py`.
>
> 
>
```dockerfile
FROM python:3.12-slim AS build
RUN apt-get update && apt-get install -y gcc libc6-dev
RUN python -m venv /venv
WORKDIR /app
COPY ________ .
RUN /venv/bin/pip install --no-cache-dir -r requirements.txt

FROM ________
WORKDIR /app
COPY ________ /venv /venv
COPY ________ .
CMD ["/venv/bin/python", "main.py"]
```

> [!check]- Answer & Why  
> **Slow:** `COPY . .` sits above every expensive step, so any code edit reruns all of them.
>
> **Large:** `purge` runs in a later layer, so the compiler's bytes stay in the earlier one. The image gets no smaller.
>
> **Blanks, in order:**
>
> 1. `requirements.txt`, so only a package-list change reinstalls.
> 2. `python:3.12-slim`, because the venv relies on the same Python at the same path.
> 3. `--from=build`, which takes files from the first stage instead of the build context.
> 4. `.`, which brings in `main.py` and `src/`.
>
> **After editing `main.py`:** every step in `build` is cached. In the final stage, only the last `COPY` runs.

---

### Boundary Conditions & Failure Modes

| Situation | What happens | What to do |
| --- | --- | --- |
| `RUN apt-get update` is cached from weeks ago | A later install can use an old package list and fail | Keep `update` and `install` in the same `RUN` |
| You need fresh downloads though nothing changed | Cached `RUN` results are reused | `docker build --no-cache`; add `--pull` to also check for a newer base image |
| The build machine starts with an empty cache each time | Every step runs; good ordering alone saves nothing | Keep the cache between builds, or expect full build time |
| Logs or other unused files change in the context | `COPY . .` misses | List them in `.dockerignore`, a file naming paths to leave out of the context |
| One package is added to `requirements.txt` | The whole `pip install` step runs again | Expected: a step is reused entirely or not at all |
| A package needs a system **shared library** (code loaded when the program runs) that exists only in `build` | The build succeeds but the program fails when it loads the library | Install the runtime library in the final stage |
| The two stages have different Python versions or paths | The copied venv can break | Use matching bases and the same venv path |
| Nothing is needed only at build time | A second stage saves little or nothing | Keep one stage |

Multi-stage builds shrink the **shipped image**. They do not necessarily save disk space on the build machine, which can still hold the earlier stage in its cache.

---

### Exit Check (Unassisted Problem & Transfer)

Answer all three before opening any key.

> [!question] 1. Predict the rebuild
>
> 
>
```dockerfile
FROM python:3.12-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY static/ static/
COPY app.py .
CMD ["python", "app.py"]
```
>
> Starting each time from a completed build, which steps run after each change?
>
> - (a) You edit `app.py`.
> - (b) You edit a file in `static/`.
> - (c) You run `touch requirements.txt`.
> - (d) You add only a comment to `requirements.txt`.

> [!check]- Answer & Why
>
> - (a) `COPY app.py` only. Everything above it has unchanged inputs.
> - (b) `COPY static/` and `COPY app.py`. The second is below the miss.
> - (c) Nothing. A new modification time alone does not change the checksum.
> - (d) `COPY requirements.txt` and everything below it, including `pip install`. The builder compares file contents, not the meaning of the package list.
>
> `CMD` only records a setting, so it costs essentially nothing.

> [!question] 2. Fix the size  
> The base is 130 MB. One `RUN` downloads a 400 MB archive. The next unpacks a 50 MB tool from it. A third deletes the archive. How large is the image? Give two ways to fix it, and one advantage of each.

> [!check]- Answer & Why  
> Size now: $130 + 400 + 50 = 580$ MB. The delete only hides the archive.
>
> **One `RUN`** that downloads, unpacks and deletes gives $130 + 50 = 180$ MB, about 69% smaller. It is simple, but any change to that line downloads the archive again.
>
> **Two stages** that download and unpack in the first, then `COPY --from` only the tool, also give 180 MB. The download can stay cached when you change only the unpack step.

> [!question] 3. Transfer: a compiled C program  
> `fetch.c` uses `libcurl`, a shared library for making HTTP requests. The image builds, but the container exits at once with `error while loading shared libraries: libcurl.so.4`.
>
> 
>
```dockerfile
FROM debian:bookworm-slim AS build
WORKDIR /src
COPY . .
RUN apt-get update && apt-get install -y gcc libc6-dev libcurl4-openssl-dev
RUN gcc -o fetch fetch.c -lcurl

FROM debian:bookworm-slim
COPY --from=build /src/fetch /usr/local/bin/fetch
CMD ["fetch"]
```
>
> The runtime package is named `libcurl4`. Fix the failure, and make a source edit avoid reinstalling any packages.

> [!check]- Answer & Why
>
> 
>
```dockerfile
FROM debian:bookworm-slim AS build
RUN apt-get update && apt-get install -y gcc libc6-dev libcurl4-openssl-dev
WORKDIR /src
COPY fetch.c .
RUN gcc -o fetch fetch.c -lcurl

FROM debian:bookworm-slim
RUN apt-get update && apt-get install -y libcurl4
COPY --from=build /src/fetch /usr/local/bin/fetch
CMD ["fetch"]
```
>
> **Why it failed:** the compiled program does not contain libcurl's code. It loads the library at run time, and the final stage did not have it.
>
> **Why the order helps:** both package installs are above anything that depends on your source. After an edit, only `COPY fetch.c`, the compile and `COPY --from` run.
>
> **What stays behind:** the compiler and the development files (`libcurl4-openssl-dev`). Only the program and its runtime needs are shipped.

If you missed question 1, redo Parts 1 to 3. For question 2, redo Part 4. For question 3, redo Part 5 and the shared-library boundary.

---

### Retention Anchors

**Decision triggers**

- A code edit reinstalls packages: copy the package list and install **before** copying the code.
- A compiler or build tool appears in the shipped image: use a build stage.
- A large temporary file appears in `docker history`: remove it in the same `RUN`, or leave it behind in an earlier stage.

**Invariants**

- Within a stage, the first miss makes every step below it run.
- `COPY` is judged by the files; `RUN` is judged by its command text.
- A later layer can hide earlier bytes but cannot remove them.
- The final stage gets what its base provides plus what you put there.

**Error traps**

- "I deleted it, so it is gone."
- "The same instructions in any order cost the same."
- "`CACHED` means up to date." It means the inputs the builder checks have not changed.
- "It built, so it will run." A missing shared library shows up only at run time.
