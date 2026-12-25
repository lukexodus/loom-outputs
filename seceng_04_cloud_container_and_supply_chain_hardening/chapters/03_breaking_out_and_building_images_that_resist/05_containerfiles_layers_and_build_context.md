## Containerfiles, Layers, and Build Context

### Advance Organizer

**Goal.** Write a containerfile from a blank file, then predict two things before building it: **which files land in which layer**, and **which numeric user ID (UID) the process starts as**.

**Refreshers**

- **Users and permissions:** every process has a UID and group ID (GID), and every file has an owner, a group, and read, write and execute bits for owner, group and other.
- **JSON and YAML:** JSON writes a list as `["a", "b"]`, and YAML shows structure through indentation.
- **Two views:** a container is an ordinary host process, so the same process can show one PID inside the container and another on the host.

**When this applies.** Use it whenever you write or review the file that says how an image gets built.

**Two plain terms first**

- A **containerfile** (often named `Dockerfile`) is a text file of build steps.
- A **builder** is the program that carries out those steps, such as the one in Docker or Podman.

---

> [!question] Entry Prediction  
> This is your project folder:
>
> 
>
```text
notes-svc/
├── Containerfile
├── app/run.sh             the program
├── config/settings.conf   its settings
├── .env                   holds a real API token
├── .git/                  version-control folder (can keep old file versions)
└── scratch.log            leftover debugging output
```
>
> And this is the containerfile:
>
> 
>
```dockerfile
FROM docker.io/library/alpine:3.22
WORKDIR /app
COPY . .
CMD ["/bin/sh", "/app/app/run.sh"]
```
>
> `FROM` picks a small Linux image to start from. **(1)** Which of your files end up in the image? **(2)** Which UID does the program run as?

> [!check]- Answer & Why  
> **(1) All of them**, including `.env`, `.git/` and `scratch.log`, and the containerfile itself. `COPY . .` means "copy everything in the folder I was given". The builder cannot tell source code from a password file.
>
> **(2) UID 0 (root).** Nothing here chose a user, and this starting image does not choose one either. Under a default Docker Engine setup, the process status typically reads:
>
> 
>
```text
Uid:    0    0    0    0
Gid:    0    0    0    0
CapEff: 00000000a80425fb
```
>
> The four numbers are the real, effective, saved and filesystem IDs. The non-zero `CapEff` means the process also holds a set of Linux capabilities. Being in a container did not make it unprivileged.

---

### Conceptual Why + Worked Example

#### Four ideas

**1. Build instruction.** One step in a containerfile. The first word says what kind of step it is.

| Instruction | What it does | Adds files to the image? |
| --- | --- | --- |
| `FROM` | Starts from an existing image (the **base image**) | Brings the base's layers |
| `WORKDIR` | Sets the current folder, creating it if needed | Only the folder |
| `RUN` | Runs a command **during the build** | Records what the command changed |
| `COPY` | Copies from your folder into the image | Yes |
| `USER` | Sets the user for later steps and for the started process | No, it is a setting |
| `CMD` | Sets the default command **at container start** | No, it is a setting |

**2. Image layer.** The set of file changes made by a build step: files added, changed or marked as removed. Layers stack in order, and the container sees the combined result, with upper layers winning. A later layer can hide a file, but it does not rewrite an earlier layer.

**3. Build context.** The folder you hand to the builder. It is the `.` at the end of `docker build .`. `COPY` takes its source files from there. An **ignore file** named `.dockerignore`, at the top of that folder, removes paths before `COPY` can see them.

**4. Runtime user instruction (`USER`).** `USER 10001:10001` means "UID 10001, GID 10001". It applies to later `RUN` steps and becomes the default for the started process. If neither you nor the base image sets it, the user is UID 0.

```mermaid
flowchart TD
    F["Your folder: the build context"] --> I{"Listed in the ignore file?"}
    I -->|yes| X["COPY cannot see it"]
    I -->|no| C["Available to COPY"]
    B["FROM: base layers"] --> R["RUN: layer of changes"]
    R --> P["COPY: layer of copied files"]
    C --> P
    U["USER and CMD: image settings, no files"] --> S["Started process: UID, GID, command"]
    P --> S
```

#### The procedure

1. List **everything** in the folder, including names that start with a dot (`ls -A`).
2. Pick the base image (`FROM`).
3. Do setup that needs root (`RUN`).
4. Copy **by name** only what the program needs (`COPY`).
5. Set a numeric `USER` with both UID and GID.
6. Set the start command (`CMD`).
7. Predict the layers and UID, then check the prediction.

#### Worked example: hardening `notes-svc`

The program in `app/run.sh` reports its own identity, then waits so you can look at it:

```sh
#!/bin/sh
grep -E '^(Uid|Gid|CapEff):' /proc/1/status
sleep 300
```

The containerfile:

```dockerfile
# Why: every build needs a starting set of files.
FROM docker.io/library/alpine:3.22

# Why: one predictable home for the program.
WORKDIR /srv/notes

# Why here: USER is not set yet, so this runs as root and may change ownership.
# Why at all: the program gets one folder of its own to write in.
RUN mkdir data && chown 10001:10001 data

# Why by name: files you did not name cannot slip in.
COPY app/ ./app/
COPY config/settings.conf ./config/

# Why numbers: works without an account entry, and fixes the GID too.
USER 10001:10001

# Why a JSON list: the shell running the script becomes PID 1 directly.
CMD ["/bin/sh", "/srv/notes/app/run.sh"]
```

**Predict the layers** before building:

| Layer | Written by | Files | Owner (UID:GID) |
| --- | --- | --- | --- |
| Base | `FROM` | Alpine's files | as shipped |
| +1 | `WORKDIR`, `RUN` | `srv/notes/`, `srv/notes/data/` | `data` is 10001:10001 |
| +2 | first `COPY` | `srv/notes/app/run.sh` | 0:0 |
| +3 | second `COPY` | `srv/notes/config/settings.conf` | 0:0 |
| (settings) | `USER`, `CMD` | none | none |

Depending on the builder, the folder made by `WORKDIR` gets its own small layer or is folded into the next one.

Copied files belong to 0:0 **even though** `USER` is 10001. Their permission bits come from your folder. With the usual `0644` (`rw-r--r--`), UID 10001 counts as "other": it can read the script and settings but cannot change them.

**Build, run and look from both sides.** These commands assume Docker Engine on a Linux machine.

```sh
docker build -f Containerfile -t notes:1 .   # -f: which file, -t: image name
docker run -d --name notes notes:1           # -d: run in the background
docker logs notes                            # the view from inside
```

Expected output:

```text
Uid:    10001    10001    10001    10001
Gid:    10001    10001    10001    10001
CapEff: 0000000000000000
```

Now the host's view of the same process:

```sh
pid=$(docker inspect --format '{{.State.Pid}}' notes)
grep '^Uid:' /proc/$pid/status    # also 10001, if no user namespace remaps it
docker rm -f notes                # clean up
```

The PID differs between the two views (1 inside, something else outside).

**Probe the layers.** The invariant is: *under `srv/notes/`, the image holds only the data folder, the script and the settings file.* `docker save` writes the image to a `tar` archive (many files bundled into one). Inside, an index file called `manifest.json` lists the layer archives, bottom first. `jq` is a small command-line JSON reader.

```sh
docker save -o notes.tar notes:1
mkdir out && tar -xf notes.tar -C out
files=$(jq -r '.[0].Layers[]' out/manifest.json |
  while read -r layer; do tar -tf "out/$layer"; done)

extra=$(echo "$files" | grep '^srv/notes/.' |
  grep -vxE 'srv/notes/(data/|app/|app/run\.sh|config/|config/settings\.conf)')

# Require a known file too, so an empty listing cannot pass by accident.
echo "$files" | grep -qx 'srv/notes/app/run.sh' && [ -z "$extra" ] \
  && echo PASS || echo "FAIL: $extra"
```

*How much was checked:* the file-selection, ownership and user-setting behaviour in this unit was spot-checked with Buildah 1.33 on a small stand-in base image. The Docker commands and process-status outputs shown are expected behaviour and were not run.

---

### Faded Example

A second service, `thumb`:

```text
thumb/
├── Containerfile
├── .dockerignore
├── src/main.sh          (more scripts will be added here later)
├── src/.env             a local token
├── cache-seed/index.txt
├── .git/
└── notes.txt
```

> [!question] Fill blanks A to D  
> **Requirements:** from your folder, the image gets the scripts in `src/` and `cache-seed/index.txt`, and no `.env`. The process runs as UID 20002, GID 20002. Under `/opt/thumb`, it can write only in `cache`.
>
> 
>
```dockerfile
FROM docker.io/library/alpine:3.22
WORKDIR /opt/thumb
RUN mkdir cache && chown __A__ cache
COPY __B__ ./src/
COPY cache-seed/index.txt ./seed/
USER __C__
CMD ["/bin/sh", "/opt/thumb/src/main.sh"]
```
>
> `.dockerignore`:
>
> 
>
```text
__D__
```
>
> Then list what each new layer holds.

> [!check]- Answer & Why
>
> - **A = `20002:20002`.** The process needs to own its writable folder.
> - **B = `src/`.** Later scripts must be included, so you copy the folder. Using `.` would also bring `.git/` and `notes.txt`.
> - **C = `20002:20002`.** Naming both numbers prevents the group from defaulting to 0.
> - **D = `**/.env`.** Copying `src/` would otherwise take `src/.env` with it. Ignore patterns are matched from the top of the context, so plain `.env` only matches a top-level file. `**/` means "at any depth".
>
| New layer | Holds |
| --- | --- |
| +1 | `opt/thumb/`, `opt/thumb/cache/` (20002:20002) |
| +2 | `opt/thumb/src/main.sh` (0:0) |
| +3 | `opt/thumb/seed/index.txt` (0:0) |
>
> `USER` and `CMD` add no files.

---

### Boundary Conditions & Failure Modes

**Identity**

- **`USER 10001` with no group.** If the image has no account entry giving that UID a primary group, the GID is 0 (the root group). Write `10001:10001`.
- **The last `USER` wins.** A later `USER root` undoes an earlier one.
- **Order matters.** A `RUN` after `USER 10001` runs as 10001, so installing system packages there fails with a permission error.
- **It is only a default.** Whoever starts the container can override it, for example with `docker run --user 0:0`. Check the running process, not only the file.
- **User namespaces change the host view.** Under rootless Podman, the host shows a different, mapped UID.

**Files**

- **`*.log` is not "all logs".** It matches only the top of the context. Use `**/*.log`.
- **Two ignore files.** Podman also reads `.containerignore`, and uses it instead of `.dockerignore` when both exist.
- **Private source permissions survive.** A `0600` file copied as 0:0 is unreadable to UID 10001. To allow reading without writing, set the source to `0640` and use `COPY --chown=0:10001`.
- **Ownership changes after copying cost a layer.** `RUN chown` on copied files records them again in a new layer. Prefer `COPY --chown`.
- **Removing later is not the same as never copying.** The next unit examines what remains in earlier layers.

**Limits of what you gained**

- A non-root process still **shares the host kernel**. This is not virtual-machine-grade isolation.
- A set-user-ID root binary in the image can still raise privilege unless `no_new_privs` is set.
- A scan of the base image for CVEs (publicly numbered software flaws) does not establish that your build is safe. It does not tell you whether your `COPY` picked up a token or which user your image starts as.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem: start from a blank file
>
> 
>
```text
greet/
├── bin/greet.sh
├── lang/en.txt
├── lang/drafts/old.txt
├── id_deploy            a private key
└── README.md
```
>
> From this folder, the image must hold `greet.sh` and everything in `lang/` except `drafts/`. It runs `greet.sh` with `/bin/sh` as UID 3000, GID 3000. Under `/opt/greet`, it can write only in `out/`.
>
> Write the containerfile and ignore file. Then predict each new layer and the `Uid:` and `Gid:` lines.

> [!check]- Answer & Why
>
> 
>
```dockerfile
FROM docker.io/library/alpine:3.22
WORKDIR /opt/greet
RUN mkdir out && chown 3000:3000 out
COPY bin/greet.sh ./bin/
COPY lang/ ./lang/
USER 3000:3000
CMD ["/bin/sh", "/opt/greet/bin/greet.sh"]
```
>
> `.dockerignore`:
>
> 
>
```text
lang/drafts
```
>
| New layer | Holds |
| --- | --- |
| +1 | `opt/greet/out/` (3000:3000) |
| +2 | `opt/greet/bin/greet.sh` (0:0) |
| +3 | `opt/greet/lang/en.txt` (0:0) |
>
> Both `Uid:` and `Gid:` show `3000` four times.
>
> **Why:** the key and README stay out because no `COPY` names them. The drafts need an ignore rule because they sit *inside* a folder you do copy. The `RUN` comes before `USER` so that it can change ownership. This assumes the source files are readable by "other" (for example `0644`).

> [!question] Transfer: a build pipeline  
> A **CI workflow** is a file telling an automation server which commands to run when code changes. Each step below runs in the same starting folder. `secrets.DEPLOY_TOKEN` is a stored credential that the server hands to a step.
>
> 
>
```yaml
name: build-image
on: push
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - run: git clone https://git.example/team/report.git .
      - run: echo "$DEPLOY_TOKEN" > deploy.token
        env:
          DEPLOY_TOKEN: ${{ secrets.DEPLOY_TOKEN }}
      - run: sh tools/selftest.sh > tools/debug.log
      - run: docker build -f Containerfile -t report:1 .
```
>
> The cloned repository holds `Containerfile`, `.dockerignore`, `start.sh` and `tools/selftest.sh`. The ignore file contains one line, `*.log`. The containerfile is:
>
> 
>
```dockerfile
FROM docker.io/library/alpine:3.22
RUN adduser -D -u 1500 report
USER report
WORKDIR /srv/report
COPY . .
USER root
RUN apk add --no-cache curl
CMD ["/bin/sh", "/srv/report/start.sh"]
```
>
> **(1)** Which files does `COPY` place in the image? **(2)** Which UID starts? **(3)** The service needs only `start.sh` and `curl` (a download tool). Harden the build and state a check that can fail.

> [!check]- Answer & Why  
> **(1)** `Containerfile`, `.dockerignore`, `start.sh`, `tools/selftest.sh`, `tools/debug.log`, `deploy.token` and the whole `.git/` folder. The token was created inside the build context before the build. `*.log` does not reach into `tools/`.
>
> **(2) UID 0.** `USER report` was followed by `USER root`, and the last one wins.
>
> **(3)** Containerfile:
>
> 
>
```dockerfile
FROM docker.io/library/alpine:3.22
RUN apk add --no-cache curl
WORKDIR /srv/report
COPY start.sh ./
USER 1500:1500
CMD ["/bin/sh", "/srv/report/start.sh"]
```
>
> `.dockerignore`, as a second safeguard that excludes everything except one file:
>
> 
>
```text
**
!start.sh
```
>
> Here `!` means "keep this after all".
>
> In the workflow, delete the token step if nothing needs it. If a later step does, write it outside the build folder, for example to `"$RUNNER_TEMP/deploy.token"`.
>
> **Checks:** list every layer as in the worked example. Require that `srv/report/start.sh` is present and that nothing else appears under `srv/report/`. Then start the service (with a `start.sh` that keeps running) and require the `Uid:` and `Gid:` lines of PID 1 to read 1500. Restoring `COPY . .` **and** removing the ignore rules should fail the first check. Restoring `USER root` as the last `USER` should fail the second.

---

### Retention Anchors

**Decision triggers**

- See `COPY . .`: list the folder with `ls -A`, including files that earlier pipeline steps create.
- See no `USER`: check what the base sets. If it sets nothing, expect UID 0.
- See `USER` with one value: check which GID results.
- See an ignore pattern without `**/`: check nested folders.

**Invariants to probe**

- The layers contain only the files you intended.
- PID 1 has the non-zero UID and GID you chose.
- The process cannot modify its own program files.

**Common traps**

| Belief | Reality |
| --- | --- |
| "Copying the folder picks up the source code" | It picks up everything not ignored |
| "Containers run unprivileged by default" | The default is the base image's user, often root |
| "`USER` makes copied files belong to that user" | Copied files are 0:0 unless you use `--chown` |
| "Non-root means isolated" | The kernel is still shared |
