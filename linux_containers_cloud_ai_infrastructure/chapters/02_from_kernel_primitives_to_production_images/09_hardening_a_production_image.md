## Hardening a Production Image

### Advance Organizer

**Where you are.** You can already build an image, order its instructions for caching, use multi-stage builds, and stop a container cleanly. This unit asks a different question: **if this image leaks, or the program inside it is taken over, how bad is it?**

**Hardening** means reducing what can go wrong and limiting the damage when something does.

**Three refreshers:**

- **Capabilities and system call filters:** Linux splits root's powers into named pieces called capabilities, and seccomp blocks chosen system calls.
- **Multi-stage builds:** one stage does the building, and the final image receives only the files you copy out of it.
- **Graceful shutdown:** stopping sends SIGTERM to PID 1, then SIGKILL after the grace period.

**The problem.** A Dockerfile can work perfectly in testing and still ship a password, run as root, and change its contents from one build to the next. You will learn to spot these risks and rewrite the file.

| New idea | Question it answers |
| --- | --- |
| Non-root user | Who is the process? |
| Minimal base image | What else is in there? |
| Pinned base image | Which exact bytes did I build on? |
| Secrets kept out of layers | What did the build leave behind? |

---

> [!question] Entry Prediction
>
> 
>
```dockerfile
FROM python:3.13-slim
COPY . /app          # the folder includes a .env file with a database password
RUN rm /app/.env
CMD ["python", "/app/app.py"]
```
>
> Commit to an answer for each:
>
> 1. Can someone who downloads this image recover the password?
> 2. Which user ID (UID) runs `app.py`?

> [!check]- Answer & Why
>
> 1. **Yes.** `COPY` stored `.env` in one layer. `RUN rm` added a *later* layer containing a whiteout, a marker that hides the file. The earlier layer still holds the bytes.
> 2. **UID 0 (root),** assuming the base image and the run command set no other user. This base sets none.
>
> If you said "no" to the first, you were picturing an image as one folder. It is a stack of saved changes.

---

### Concrete-to-Abstract Model

#### Concrete: watch a deleted secret come back

Run this in your lab VM. The token is fake.

```bash
mkdir leak && cd leak
printf 'TOKEN=abc123-not-real\n' > secret.txt
cat > Dockerfile <<'EOF'
FROM alpine:3.22
COPY secret.txt /secret.txt
RUN rm /secret.txt
EOF
docker build -t leak:1 .
docker run --rm leak:1 ls /secret.txt      # No such file or directory
```

The running container cannot see the file. Now export the image and look inside every layer:

```bash
docker save leak:1 -o leak.tar             # write the whole image to one archive
mkdir out && tar -xf leak.tar -C out
find out -type f | while read -r f; do
  if tar -tf "$f" 2>/dev/null | grep -qx 'secret.txt'; then
    tar -xOf "$f" secret.txt               # print the file from that layer
  fi
done
```

Output:

```text
TOKEN=abc123-not-real
```

No exploit was needed, only `tar`.

#### Structure: what you see versus what you ship

```mermaid
flowchart TB
    L1["Layer 1: base files"] --> L2["Layer 2: adds secret.txt"]
    L2 --> L3["Layer 3: whiteout hides secret.txt"]
    L3 --> M["Merged view in the container: no secret.txt"]
    L2 --> R["Anyone who pulls the image: gets layer 2, including secret.txt"]
```

#### The four ideas

**1. Non-root user.** The `USER` instruction sets the UID that later build steps and the container's process use. Without user-namespace remapping, UID 0 in a container *is* UID 0 to the host kernel. Namespaces, capabilities, and seccomp still restrain it, but if one of those fails or is switched off, the attacker is root. A non-zero UID is one more independent barrier.

**2. Minimal base image.** The **base image** is what `FROM` starts with. A minimal one contains little beyond what your program needs to run. Every extra tool is something an intruder can use and something you must keep patched.

| Base style | Contains | Trade-off |
| --- | --- | --- |
| `python:3.13` | Python plus many build tools | Convenient, large |
| `python:3.13-slim` | Python on a trimmed Debian Linux | Good default |
| `python:3.13-alpine` | Python on Alpine, a very small Linux | Uses a different C library (musl), so some packages need extra build work |
| "Distroless" images | The language runtime, with no shell or package installer | Smallest set of tools, harder to debug |

**3. Pinned base image.** A **tag** such as `python:3.13-slim` is a movable name. A **digest** (`sha256:...`) identifies exact content. **Pinning** means writing the digest in `FROM`, so that today's build and next month's build start from the same bytes.

**4. Secrets kept out of layers.** A **secret** is any value that grants access, such as a password, token, or private key. It must not enter a layer or the image's configuration. A *build secret mount* lends it to one `RUN` step only. By default the secret is mounted as a file under `/run/secrets/`, and it can instead be exposed as an environment variable. [docs.docker.com](https://docs.docker.com/build/building/secrets.md)

> **Invariant:** Anyone who can pull an image can read everything in **every layer** and in its **configuration**. Anyone who takes over the process gets **its identity** and **whatever is within its reach**.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example, part 1: audit

This service installs packages from a private package server that needs a token. (`pip` is Python's package installer.)

```dockerfile
FROM python:latest                                            # 1
WORKDIR /app                                                  # sets the working folder
COPY . .                                                      # 2
ENV PIP_INDEX_URL=https://build:s3cr3t@pypi.example.internal/simple   # 3
RUN pip install -r requirements.txt
RUN rm -f .env                                                # 4
CMD python app.py                                             # 5
                                                              # 6: something is missing
```

Read each line and ask the four questions, then check that it can stop cleanly.

| # | Risk | Consequence |
| --- | --- | --- |
| 1 | Moving tag on a large image | Builds change without any edit of yours, and unneeded tools ship |
| 2 | Copies the whole build context | `.env`, `.git`, or keys can enter a layer; any file edit also reruns the install |
| 3 | Token set with `ENV` | Stored in the image configuration and present in every running container |
| 4 | Deleting in a later layer | The file is hidden but still shipped |
| 5 | Shell form | A shell may stay as PID 1 and not pass SIGTERM to Python |
| 6 | No `USER` | The service runs as root |

`ARG` is not a safe substitute for line 3. Build arguments used by a `RUN` step can show up in `docker history`.

#### Worked example, part 2: rewrite

A **virtual environment** (venv) is a self-contained folder of Python packages, which makes it easy to copy between stages.

```dockerfile
# syntax=docker/dockerfile:1

# Build stage
FROM python:3.13-slim@sha256:<digest> AS build
WORKDIR /app
RUN python -m venv /opt/venv
COPY requirements.txt .
RUN --mount=type=secret,id=pip_index_url,env=PIP_INDEX_URL \
    /opt/venv/bin/pip install --no-cache-dir -r requirements.txt

# Runtime stage
FROM python:3.13-slim@sha256:<digest>
RUN groupadd --gid 10001 app \
 && useradd --uid 10001 --gid app --no-create-home app
WORKDIR /app
COPY --from=build /opt/venv /opt/venv
COPY app.py .
ENV PATH=/opt/venv/bin:$PATH
USER 10001:10001
CMD ["python", "app.py"]
```

| Choice | Causal reason |
| --- | --- |
| `@sha256:<digest>` | Fixes the starting bytes. Replace `<digest>` with the real value (command below) |
| Secret mount | The token exists for that one step and is not saved by the mount |
| Two stages | Only the venv crosses over; build-time leftovers stay behind |
| `COPY app.py .` | You list what enters, so a stray file cannot slip in |
| Code left owned by root | The app user can read it but, with normal file permissions, cannot rewrite it |
| Numeric `USER` | It is visibly non-zero without looking up a name |
| Exec-form `CMD` | Python is PID 1 and receives SIGTERM directly |

#### The supporting files

`app.py` must handle SIGTERM (because it is PID 1) and listen on all interfaces:

```python
import signal, sys
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer

class Handler(BaseHTTPRequestHandler):
    def do_GET(self):
        self.send_response(200)
        self.end_headers()
        self.wfile.write(b"ok\n")

# Exits at once. A real service should finish in-flight requests first.
signal.signal(signal.SIGTERM, lambda *_: sys.exit(0))
ThreadingHTTPServer(("0.0.0.0", 8000), Handler).serve_forever()
```

`requirements.txt` pins an exact package version (a small stand-in here):

```text
six==1.17.0
```

`.dockerignore` keeps files out of the build context, as a second line of defense (`**/` means "in any folder"):

```text
**/.env
**/.git
**/*.pem
**/__pycache__
```

#### Build and verify

```bash
docker buildx imagetools inspect python:3.13-slim   # copy the "Digest:" value
docker build -t orders:1 .                          # lab: uses the public package server
```

With a real private server, export `PIP_INDEX_URL` in your shell and add `--secret id=pip_index_url,env=PIP_INDEX_URL` to the build command.

```bash
docker run --rm orders:1 id
# uid=10001(app) gid=10001(app) groups=10001(app)

docker run --rm orders:1 grep CapEff /proc/self/status
# CapEff: 0000000000000000      (no effective capabilities)

docker run -d --name o orders:1
docker stop o                                        # should return quickly
docker inspect o --format '{{.State.ExitCode}}'      # 0
```

A non-root service should listen on a high port such as 8000. Traditionally, ports below 1024 need a capability. Some engine settings relax this, so do not rely on it.

#### Faded example: you fill the gaps

> [!question] Complete the four blanks  
> `fetch.py` reads the environment variable `API_TOKEN` and downloads `data.bin` into `/app`. `report.py` reads that file and writes temporary files into `/app/cache`.
>
> 
>
```dockerfile
# syntax=docker/dockerfile:1
FROM python:3.13-slim@sha256:<digest>
RUN groupadd --gid 10001 app && useradd --uid 10001 --gid app --no-create-home app
WORKDIR /app
COPY fetch.py report.py ./
RUN --mount=______(A)______ python fetch.py
RUN mkdir cache && ___(B)___ app:app cache
___(C)___ 10001:10001
CMD ______(D)______
```
>
> Also explain: why change ownership of `cache` only, and not all of `/app`?

> [!check]- Answer & Why
>
> - **A:** `type=secret,id=api_token,env=API_TOKEN`. The token is lent to this step only. Supply it with `--secret id=api_token,env=API_TOKEN`.
> - **B:** `chown`. A new folder made during the build belongs to root, so the app user could not write into it.
> - **C:** `USER`. It comes after the steps that need root.
> - **D:** `["python", "report.py"]`. Exec form delivers SIGTERM to Python, which must handle it.
>
> **Why only `cache`:** least privilege. The program needs to *write* there and only *read* everything else. If an attacker controls the process, they should not be able to replace `report.py`.
>
> There is also a storage reason. In overlayfs, changing the ownership of a file from a lower layer triggers copy-up, so a later `chown -R /app` can store second copies of those files. When the app really must own copied files, use `COPY --chown=app:app`.

#### Misconception 1: "Deleting a secret in a later layer removes it"

You disproved this with `tar`. A later layer can only **hide** an earlier file.

- **Fix for the next build:** never let the secret enter a layer. Use a secret mount.
- **Limit of the mount:** if your command *writes* the token into a file or prints it into the build log, it has leaked anyway.
- **Fix for an image already shared:** **revoke and replace the secret first.** Rebuilding does not recall copies that others have downloaded.

#### Misconception 2: "A smaller base image is automatically secure"

Compare two images:

|  | Image A | Image B |
| --- | --- | --- |
| Base | Tiny, pinned two years ago | Larger slim image, updated last week |
| User | root | UID 10001 |
| Token | In `ENV` | Not in the image |

Image A is smaller and clearly worse. Size says nothing about **identity**, **leaked secrets**, **patch age**, or **flaws in your own code and packages**. Minimal images reduce one kind of risk: the amount of software present.

Pinning has a matching trap. A digest makes content **repeatable**, not **safe**. It also freezes known flaws until you deliberately move to a newer digest, rebuild, and test. Make that update a regular task.

#### Boundary conditions

- `USER` is a **default**. `docker run --user 0` overrides it.
- Non-root does not protect data the app user is allowed to read. A taken-over service can still use its own database password.
- User-namespace remapping maps container root to an unprivileged host UID. It helps the host, but root *inside* can still alter the container's files. `USER` still adds protection.
- At run time you can tighten further, for example with `--cap-drop=ALL`, if the service still works without those capabilities.
- Pinning the base does **not** pin what later steps download. Pin package versions too.

---

### Exit Check (Production & Transfer)

Answer without scrolling up.

> [!question] 1. Audit and rewrite an unfamiliar Dockerfile  
> `worker.py` uses only Python's standard library. It needs `rates.json`, which is downloaded with a key.
>
> 
>
```dockerfile
FROM ubuntu:latest
ARG API_KEY
RUN apt-get update && apt-get install -y python3 curl git vim
COPY . /srv
RUN curl -H "Authorization: Bearer $API_KEY" -o /srv/rates.json \
    https://config.example.internal/rates && rm -rf /srv/.git
RUN chmod -R 777 /srv
ENTRYPOINT python3 /srv/worker.py
```
>
> (`apt-get` installs system software. `777` lets every user read, write, and execute.)
>
> Name each risk and its consequence, then write your replacement before opening the answer.

> [!check]- Answer & Why
>
| Risk | Consequence |
| --- | --- |
| `ubuntu:latest` | The base changes without an edit |
| Key passed with `ARG` | Can be read from the image history |
| `git`, `vim`, `curl` shipped | Extra tools to patch and for an intruder to use |
| `COPY . /srv` | Unintended files and secrets enter a layer |
| `rm -rf .git` in a later step | `.git` is still in the `COPY` layer |
| `chmod -R 777` | Any process user can rewrite the code; copy-up can duplicate files |
| No `USER` | The worker runs as root |
| Shell-form `ENTRYPOINT` | SIGTERM may not reach Python; `CMD` and run-command arguments are not passed to the worker |
>
> One good rewrite:
>
> 
>
```dockerfile
# syntax=docker/dockerfile:1
FROM ubuntu:24.04@sha256:<digest> AS fetch
RUN apt-get update \
 && apt-get install -y --no-install-recommends curl ca-certificates
RUN --mount=type=secret,id=api_key,env=API_KEY \
    curl --fail -H "Authorization: Bearer $API_KEY" \
    -o /rates.json https://config.example.internal/rates

FROM python:3.13-slim@sha256:<digest>
RUN groupadd --gid 10001 app && useradd --uid 10001 --gid app --no-create-home app
WORKDIR /srv
COPY --from=fetch /rates.json .
COPY worker.py .
USER 10001:10001
ENTRYPOINT ["python", "worker.py"]
```
>
> `--fail` makes `curl` return a failing exit status on an HTTP error, so the build stops instead of saving an error page. `worker.py` needs a SIGTERM handler. The Python version may differ from Ubuntu's, so test it. If the old image was ever shared, revoke the key.

> [!question] 2. A new failure after hardening  
> Your service now runs as UID 10001. You start it with  
> `-v /srv/secrets/db_password:/run/secrets/db_password:ro`  
> and it crashes with `Permission denied`. On the host, the file is owned by root with mode `0400`. User namespaces are not remapped. Explain the cause, then fix it without running the service as root.

> [!check]- Answer & Why  
> **Cause:** a bind mount keeps the host file's numeric owner and permission bits. Mode `0400` lets only the owner read it, and the owner is UID 0. The process is UID 10001. Mounting it `:ro` (read-only) grants no read permission.
>
> **Fix:** on the host, run `sudo chown 10001 /srv/secrets/db_password` and keep mode `0400`. Making it world-readable would expose it more widely than needed, if other users can reach that path.
>
> This password arrives **at run time**, so it is never part of the image. With user-namespace remapping, you would give the file to the *mapped host UID* instead.

> [!question] 3. Explain the causes  
> A teammate says: "Containers are already isolated, our image is only tiny Alpine, and we delete the key in the last step. We're fine." Rebut all three claims in your own words.

> [!check]- Answer & Why
>
> - **Isolation:** containers share the host kernel. Isolation is a set of restrictions that can be misconfigured or contain flaws. A non-root UID limits what the process can do if one of them fails.
> - **Tiny:** it means less software is present. It does not change who the process is, how old the packages are, or whether your code has flaws.
> - **Deleting:** the last step adds a whiteout. The layer that received the key is still downloadable. Revoke the key and rebuild with a secret mount.

---

### Retention Anchors

**Audit questions:** Who does it run as? What is inside? Which exact bytes did it start from? What did the build leave behind? Can it stop cleanly?

**Core causal edges**

- No `USER` (and none inherited) → process is UID 0 → more damage if isolation fails
- File enters a layer → ships with the image → later deletion only hides it
- Tag can move → build can change → pin a digest → **you** must now update it
- More software → more to patch and more tools for an intruder
- Shell form → shell may hold PID 1 → SIGTERM may be lost → SIGKILL after the grace period

**Rewrite pattern:** pinned base → build stage with secret mounts → minimal runtime stage → copy only what is needed → non-root `USER` → exec-form start command.

**Boundaries:** minimal is not the same as secure, pinned is not the same as patched, `USER` can be overridden, and a leaked secret must be revoked.
