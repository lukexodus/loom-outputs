## Secrets That Survive in Layers

### Advance Organizer

**Where you are.** You know that a containerfile is a list of build instructions, that those instructions produce image layers, and that the builder receives a folder of files called the build context. This unit asks what an image **remembers** after it is built.

**Two refreshers.**

- **Identity, permission, credential (ch00.it06):** an identity is who a system takes you to be, a permission is what that identity may do, and a credential is what you present to claim the identity.
- **Containerfiles and layers (ch03.it05):** each instruction that changes files saves those changes as a layer stacked on the earlier ones.

**The problem.** Builds often need a secret, such as a password for downloading private code. If the secret stays inside the image, anyone who can download the image can use it.

**Tools assumed.** Examples use the `docker` command with its current build engine, BuildKit. Other builders, such as Podman and Buildah, support similar secret options, but check their exact behavior.

---

> [!question] Entry Prediction  
> This containerfile needs a **token** (a secret string used as a bearer credential) to install packages. `npm` is the package installer for JavaScript programs, and `.npmrc` is its settings file.
>
> 
>
```dockerfile
FROM node:24-slim                         # start from an existing image
WORKDIR /app                              # later steps run in /app
ARG NPM_TOKEN                             # a value supplied at build time
COPY package.json package-lock.json ./    # list of packages to install
RUN echo "//npm.internal.example/:_authToken=${NPM_TOKEN}" > /root/.npmrc
RUN npm ci                                # install the listed packages
RUN rm /root/.npmrc                       # "clean up" the secret
COPY . .                                  # copy the application code
USER node                                 # run as a non-root user
CMD ["node", "server.js"]                 # default program to start
```
>
> A container started from this image has no `/root/.npmrc`. Can someone who has the image still get the token? Commit to yes or no, and list every route you can think of.

> [!check]- Answer & Why  
> **Yes, by at least two independent routes.**
>
> 1. **A layer.** The `echo` step saved a layer containing `.npmrc`. The later `rm` added a new layer that hides the file. It did not edit the earlier one.
> 2. **The image's build record.** The value passed in for `NPM_TOKEN` is written down next to the `RUN` commands that could see it.
>
> Looking inside a running container checks only the final combined view, so it misses both.

---

### Concrete-to-Abstract Model

#### The grounded case

Build the image with a **canary**: a fake secret with a recognizable spelling, which you can safely search for. The host `npm.internal.example` is made up, and we assume the app's packages are all public, so the fake token is never needed.

```sh
CANARY='CANARY-7f3a9-not-a-real-token'
docker build --build-arg NPM_TOKEN="$CANARY" -t app:bad .   # -t names the image
docker run --rm --user 0 app:bad cat /root/.npmrc
# cat: /root/.npmrc: No such file or directory
```

`--user 0` starts the command as root, so file permissions cannot be what hides the file. It really is absent from the container's view.

#### What the image actually contains

An image carries two things that matter here:

- **Layers:** the saved file changes, one bundle per file-changing step.
- **Metadata:** descriptive data about the image, including a written record of the build steps.

Together these give the **layer history**: what each step said, and what each step changed. All of it travels with the image.

```mermaid
flowchart TB
    subgraph IMG["Image app:bad: everything a downloader receives"]
        A["Layer A: adds root/.npmrc with the token"]
        B["Layer B: adds installed packages"]
        C["Layer C: adds a deletion marker for .npmrc"]
        H["Metadata: history of build steps, including NPM_TOKEN=value"]
        A --> B --> C
    end
    C --> V["Container view: file looks absent"]
    A -. "open this layer directly" .-> R["Token recovered"]
    H -. "read the history" .-> R
```

The deletion marker is called a **whiteout**. It is a specially named entry, `.wh..npmrc`, meaning "do not show `.npmrc` from the layers below."

#### From picture to rule

In general terms: **a later layer can hide earlier content, but it cannot remove it.** The invariant for a safe build is therefore:

> No secret used during the build appears in **any layer** or in **the image metadata**.

Notice the word *any*. Checking only the final file view does not test this invariant.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example, part 1: recover the secret

**Step 1. Read the history.**

```sh
docker history --no-trunc --format '{{.CreatedBy}}' app:bad | grep NPM_TOKEN
```

`--no-trunc` prevents long lines from being cut off, and `--format` prints only the step text. Trimmed, illustrative output (newest first):

```text
RUN |1 NPM_TOKEN=CANARY-7f3a9-not-a-real-token /bin/sh -c rm /root/.npmrc
RUN |1 NPM_TOKEN=CANARY-7f3a9-not-a-real-token /bin/sh -c npm ci
RUN |1 NPM_TOKEN=CANARY-7f3a9-not-a-real-token /bin/sh -c echo "//npm..."
ARG NPM_TOKEN
```

*Why this works:* `|1` says one build argument was in effect, followed by its name and value. The builder records it because the argument can change what a command does.

This is **build-argument exposure**. A build argument is a setting for the build, and it is recorded like one.

**Step 2. Export the image and find the file in its layers.**

```sh
docker save app:bad -o bad.tar          # write the whole image to one archive
mkdir img && tar -xf bad.tar -C img     # unpack it (tar bundles files into one)
find img -type f | while read -r f; do  # for every unpacked file...
  tar -tf "$f" 2>/dev/null | grep -F '.npmrc' | sed "s|^|$f: |"
done
```

`tar -tf` lists the names inside a bundle. Files that are not bundles produce errors, which `2>/dev/null` discards. `sed` puts the bundle's name in front of each match. Real file names are long and opaque, so they are shortened here:

```text
img/.../<file-A>: root/.npmrc
img/.../<file-B>: root/.wh..npmrc
```

**Step 3. Read the "deleted" file.**

```sh
tar -xOf 'img/.../<file-A>' root/.npmrc   # -O prints the content to the screen
# //npm.internal.example/:_authToken=CANARY-7f3a9-not-a-real-token
```

*Why this works:* file A was saved before the `rm` step ran. File B holds only the whiteout.

#### Why the recovered string matters

A token is a bearer credential: whoever presents it is treated as its identity. Suppose the token belongs to this identity:

```json
{
  "identity": "ci-package-reader",
  "statements": [
    { "effect": "Allow",
      "actions": ["packages:Read", "packages:Publish"],
      "resources": ["packages/internal-utils"] }
  ]
}
```

| Precondition | Action | Gain |
| --- | --- | --- |
| Can download the image | Read history or a layer | The token |
| Holds the token, can reach the package server | Present the token | Acts as `ci-package-reader` |
| Identity has `packages:Publish` | Upload an altered package | Attacker code enters later builds that install it |

There are two cut points. Keep the token out of the image, **and** remove `packages:Publish`. The name says "reader" and the policy has no wildcard (`*`, meaning "anything"), yet it still grants enough to tamper with software.

#### Worked example, part 2: rewrite the build

A **build-time secret mount** makes a secret appear as a file for **one `RUN` step only**. It works like the mounts you already know: the file is visible at a mount point while that step's processes run, and the mounted file is not saved into the step's layer.

```mermaid
flowchart LR
    S["Secret file on build machine, outside the build context"] -. "mounted for one step" .-> P["npm ci sees /root/.npmrc"]
    P --> W["Files the step writes: installed packages"]
    W --> L["Saved layer"]
    P -. "step ends" .-> G["Mount disappears"]
```

```dockerfile
# syntax=docker/dockerfile:1
FROM node:24-slim
WORKDIR /app
COPY package.json package-lock.json ./
RUN --mount=type=secret,id=npmrc,target=/root/.npmrc,required=true \
    npm ci
COPY . .
USER node
CMD ["node", "server.js"]
```

| Change | Reason |
| --- | --- |
| Removed `ARG NPM_TOKEN` | Nothing secret enters the history. |
| Removed `echo` and `rm` | No step creates the file, so nothing needs hiding. |
| `id=npmrc` | A label that connects this line to the build command. |
| `target=/root/.npmrc` | The file appears where `npm` already looks. |
| `required=true` | The build fails clearly if the secret was not supplied. |

#### The pipeline must change too

**CI** (continuous integration) is a service that runs your build steps automatically. A fragment of a GitHub-style workflow, before:

```yaml
steps:
  - name: Build image
    run: docker build --build-arg NPM_TOKEN="${{ secrets.NPM_TOKEN }}" -t app:ci .
```

After:

```yaml
steps:
  - name: Build image
    env:
      NPM_TOKEN: ${{ secrets.NPM_TOKEN }}
    run: |
      printf '//npm.internal.example/:_authToken=%s\n' "$NPM_TOKEN" > "$RUNNER_TEMP/npmrc"
      docker build --secret id=npmrc,src="$RUNNER_TEMP/npmrc" -t app:ci .
```

`$RUNNER_TEMP` is a temporary folder on the CI machine, **outside** the build context. Hiding secrets in CI logs, which many services do automatically, does nothing to what the image records.

#### Verify with a probe that can fail

This searches every exported file, including the contents of bundles, so it covers both layers and metadata.

```sh
probe() {                      # usage: probe IMAGE CANARY
  [ -n "$2" ] || return 2      # refuse an empty search string
  d=$(mktemp -d)               # fresh scratch folder
  docker save "$1" -o "$d.tar" && tar -xf "$d.tar" -C "$d" || return 2
  hits=$(find "$d" -type f | while read -r f; do
    { cat "$f"; tar -xOf "$f" 2>/dev/null; } | grep -aqF -- "$2" && echo "$f"
  done)
  if [ -n "$hits" ]; then echo "FAIL"; echo "$hits"; return 1; fi
  echo "PASS"
}

printf '//npm.internal.example/:_authToken=%s\n' "$CANARY" > /tmp/canary-npmrc
docker build --secret id=npmrc,src=/tmp/canary-npmrc -t app:good .

probe app:bad  "$CANARY"   # expected: FAIL (proves the probe can detect a leak)
probe app:good "$CANARY"   # expected: PASS
```

A `PASS` means this exact string was not found in the image. It does not cover a re-encoded copy, a copy inside a second layer of compression, or anything printed to build logs.

#### Faded step: you complete the rewrite

> [!question] Faded Practice  
> This build downloads a private data file using a token.
>
> 
>
```dockerfile
# syntax=docker/dockerfile:1
FROM debian:stable-slim
RUN apt-get update && apt-get install -y curl ca-certificates
COPY api_token /tmp/api_token
RUN curl -fsS -H "Authorization: Bearer $(cat /tmp/api_token)" \
    -o /opt/rules.db https://files.example.internal/rules.db
RUN rm /tmp/api_token
```
>
> 1. Which instruction puts the token into a layer?
> 2. Replace the last three instructions with one. Start with `RUN --mount=type=secret,...`. Without a `target`, the file appears at `/run/secrets/<id>`.
> 3. Write the build command. Your token is stored at `$HOME/.secrets/api_token`.

> [!check]- Answer & Why
>
> 1. **`COPY`.** It saves the file in its own layer. The later `rm` only adds a whiteout.
> 2. 
>
   ```dockerfile
   RUN --mount=type=secret,id=api_token,required=true \
       curl -fsS -H "Authorization: Bearer $(cat /run/secrets/api_token)" \
       -o /opt/rules.db https://files.example.internal/rules.db
   ```
> 3. 
>
   ```sh
   docker build --secret id=api_token,src="$HOME/.secrets/api_token" -t rules:good .
   ```
>
> **Why the history is safe:** it records the instruction as written, `$(cat ...)`, and not the value the shell substitutes while running. **Also** delete `api_token` from the build context folder, so that no future `COPY . .` can pick it up.

#### Misconception repair

| Tempting belief | What is true | How to expose it |
| --- | --- | --- |
| "I deleted the file in a later step, so it is gone." | The earlier layer still holds it. The later layer only hides it. | Export the image and list each layer. |
| "Build arguments are private to the build." | Values used by build steps can be read from the image history. | `docker history --no-trunc` |
| "Our base image passed a CVE scan, so the image is safe." | A CVE scan looks for publicly catalogued software flaws. A clean base image says nothing about secrets your own steps added. | Probe the finished image. |

**One precise boundary.** If a single `RUN` creates a file and deletes it before finishing, that file is not saved in the layer, because a layer records the step's end result. This does not rescue a file added by an earlier `COPY`, and it does not remove a build argument from the history.

**What a secret mount does not do.** Every process in that step can read the secret, including any install script that a downloaded package runs. The command can also copy it into a saved file or print it to the log. The mount controls **delivery**, not what the code does with the value.

**If a real secret already leaked.** Revoke it and issue a new one. Rebuilding fixes new images only, and copies of the old image may already exist elsewhere.

---

### Exit Check (Production & Transfer)

> [!question] Part A: Explain the cause  
> In two or three sentences, explain to a teammate why `COPY key /k` followed by `RUN rm /k` still ships the key, although `ls` in the container does not show it.

> [!check]- Answer & Why  
> `COPY` saves a layer containing the key. `RUN rm` saves a second layer containing a deletion marker, which hides the key in the combined view but leaves the first layer unchanged. `ls` shows only the combined view, while anyone holding the image can open the first layer directly.
>
> A complete answer names **both layers** and separates the **view** from the **stored content**.

> [!question] Part B: Review an unseen bundle  
> The author says: "We use a secret mount and delete the copy in the same step, so it is safe." The key file does not exist in the source code repository.
>
> Workflow:
>
> 
>
```yaml
steps:
  - name: Write credential
    env:
      CLOUD_KEY: ${{ secrets.CLOUD_KEY }}
    run: printf '%s' "$CLOUD_KEY" > ./cloud.key
  - name: Build
    run: docker build --secret id=cloudkey,src=./cloud.key -t report:ci .
```
>
> Containerfile (the build context is `.`, and nothing is excluded from it):
>
> 
>
```dockerfile
# syntax=docker/dockerfile:1
FROM python:3.13-slim
WORKDIR /app
COPY . .
RUN --mount=type=secret,id=cloudkey,required=true \
    cp /run/secrets/cloudkey /app/.cloudkey && \
    python fetch_templates.py && \
    rm /app/.cloudkey
```
>
> Is the key in the image? Name the exact instruction responsible, give a fix for both files, and state the invariant and probe you would use.

> [!check]- Answer & Why  
> **Yes, the key is in the image, because of `COPY . .`.** The workflow wrote `cloud.key` into the build context, so `COPY` saved it as `/app/cloud.key` in a layer. The secret mount does not protect a second copy that arrives through the context.
>
> The `cp` and `rm` pair is **not** what leaks here, since both happen within one step. It is still needless and fragile: `fetch_templates.py` should read `/run/secrets/cloudkey` directly. If the script itself writes the key to another file, that would be a further leak.
>
> **Workflow fix:** pass the value without creating a file.
>
> 
>
```yaml
steps:
  - name: Build
    env:
      CLOUD_KEY: ${{ secrets.CLOUD_KEY }}
    run: docker build --secret id=cloudkey,env=CLOUD_KEY -t report:ci .
```
>
> **Containerfile fix** (assuming the script is changed to read the mounted path):
>
> 
>
```dockerfile
RUN --mount=type=secret,id=cloudkey,required=true \
    python fetch_templates.py
```
>
> As a second safeguard, list `cloud.key` in `.dockerignore`, the file that names what to leave out of the build context.
>
> **Invariant:** the key appears in no layer and no metadata. **Probe:** build with a canary and run `probe report:ci "$CANARY"`. It should fail on the old design and pass on the new one. The canary build needs a test substitute for the download, because a fake key cannot fetch real templates.
>
> **Response:** if the old image was ever shared, replace the real key.

---

### Retention Anchors

**Core primitives**

- **Layer history:** the image keeps each step's recorded text and saved file changes.
- **Build-argument exposure:** build argument values used by steps can be read from that history.
- **Build-time secret mount:** a secret is visible to one `RUN` step without the mounted file being saved.

**Causal edges**

- File saved by one step → deleted by a later step → hidden from view, **still recoverable**.
- Secret passed as a build argument → recorded in metadata → readable by anyone with the image.
- Readable token → attacker acts as its identity → damage limited only by that identity's permissions.

**Boundary conditions**

- A secret mount does not stop the step's own code from copying, printing or sending the secret.
- A secret file inside the build context can still enter through `COPY`.
- A canary probe tests for one exact string in one image.
- A leaked real secret must be revoked. Rebuilding is not enough.
