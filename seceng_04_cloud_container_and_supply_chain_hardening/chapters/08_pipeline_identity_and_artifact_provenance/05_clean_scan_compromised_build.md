## Clean Scan, Compromised Build

### Advance Organizer

**Where this fits.** Chapter 7 showed how an attacker gets code to run inside a build pipeline. Chapter 8 asks what that code can do to **the thing you ship**, called the **artifact**: the output of a build, here a container image.

**The problem it solves.** A team can review its source, scan its image, pass both checks, and still ship the attacker's code. This unit shows how, and which control catches each route.

**Two refreshers.**

- **Channels between trust levels (ch07.it07):** a shared cache, a file handed between jobs, or a reused build machine can carry data from a less trusted job into a more trusted one.
- **What a vulnerability scan compares (ch08.it04):** the scanner lists the package names and versions in an image and looks them up in a database of published flaws (CVEs).

**Three new terms.**

| Term | Plain meaning |
| --- | --- |
| **Payload injected by a build step** | Some step in the pipeline writes attacker code (the **payload**) into the output, although the committed source never asked for it |
| **Source-to-artifact gap** | The difference between what you reviewed and what you shipped |
| **Dependency substitution** | The build asks for a package by name and receives different content from what you intended |

> [!question] Entry Prediction  
> A team reports all of the following:
>
> - The `main` branch is protected and every commit is reviewed.
> - The base image is pinned by digest.
> - The vulnerability scanner reports zero findings.
> - The cloud role accepts only this repository's `production` environment.
>
> Can the pushed image still contain code that no reviewer ever saw? Commit to **yes** or **no**, and name one place the code could enter.

> [!check]- Answer & Why  
> **Yes.** Each statement checks something real, but none compares the image with the reviewed files. Code can enter through a build step that edits files, a package that is swapped for another, a shared cache, or a build machine that has already been tampered with.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: one release pipeline

The service `invoice-api` is released by this workflow file.

```yaml
name: release
on:
  push:
    branches: [main]
permissions:
  contents: read
  id-token: write          # lets steps request a signed claims token
jobs:
  release:
    runs-on: ubuntu-latest
    environment: production
    steps:
      - uses: actions/checkout@<full-commit-hash>
      - uses: example-org/setup-build-helper@v2     # third party, mutable tag
      - run: docker build -t registry.example.com/invoice-api:${GITHUB_SHA} .
      - uses: example-cloud/login@<full-commit-hash> # token -> short-lived credentials
      - run: docker push registry.example.com/invoice-api:${GITHUB_SHA}
```

It builds from this containerfile.

```dockerfile
FROM python:3.12-slim@sha256:<reviewed-digest> AS build
COPY requirements.txt .
RUN pip install --prefix=/install \
      --index-url https://pypi.org/simple \
      --extra-index-url https://packages.internal.example/simple \
      -r requirements.txt

FROM python:3.12-slim@sha256:<reviewed-digest>
COPY --from=build /install /usr/local
COPY app/ /srv/app/
USER 10001
CMD ["python", "/srv/app/main.py"]
```

`requirements.txt` holds two lines: `flask==3.0.3` and `invoice-common`. The second is the company's private package.

A **package index** is a server that hands out packages by name and version. This build consults two: a public one and the company's own.

The cloud side trusts exactly one caller.

```json
{
  "Statement": [{
    "Effect": "Allow",
    "Principal": { "Federated": "token.ci.example.com" },
    "Action": "sts:AssumeRoleWithWebIdentity",
    "Condition": {
      "StringEquals": {
        "token.ci.example.com:aud": "sts.cloud.example",
        "token.ci.example.com:sub": "repo:acme/invoice-api:environment:production"
      }
    }
  }]
}
```

The containerfile already has habits from ch03.it08: multi-stage build, digest-pinned base image, non-root user. The trust policy has an exact subject match. It still has two ways in.

#### Representational: what flows into the image

```mermaid
flowchart LR
    C["Reviewed commit"] --> W["Runner workspace"]
    A["Third-party action<br/>mutable tag"] -->|"can edit files"| W
    K["Shared cache or<br/>leftover files"] -->|"can add files"| W
    W --> B["Image build"]
    G["Base image"] --> B
    P["Package indexes"] -->|"supply package bytes"| B
    B --> I["Image"]
    V["Code review"] -.->|"sees only"| C
    S["Vulnerability scan"] -.->|"reads names and versions"| I
```

Review looks at one input on the far left. The scan looks at the output, but only asks about published flaws. Nothing in this picture asks whether the output **matches** the input.

| Input to the build | Who can change it | In code review? | What pins it down |
| --- | --- | --- | --- |
| Your source files | Anyone who can merge | Yes | Commit hash |
| Third-party action | Its maintainer, or whoever takes their account | Only the reference line | Full commit hash |
| Package from an index | Whoever can publish that name | Only the name and version written | Lockfile with hashes |
| Base image | Its publisher | Only the reference line | Content digest |
| Cache or leftover files | Any job that can write them | No | Do not share across trust levels |

#### Abstract: the invariant rule

Write $A$ for the artifact, $S$ for the files at the reviewed commit, $D$ for every downloaded input, and $M$ for the state of the build machine.

$$
A = \text{build}(S, D, M)
$$

Review examines $S$. To account for $A$, you must also control $D$ and $M$.

> **Invariant:** every item in $D$ is fixed by a content hash written in $S$, and $M$ starts clean and cannot be written by a less trusted job.

### First-Principles Mechanism & Misconceptions

#### Why the gap exists

All steps in one job share one machine and one working folder. Checkout puts your reviewed files there. Every later step can **read and rewrite** them. `docker build` then copies whatever is in the folder at that moment, not what was in the commit.

The commit hash in the image tag does not help. `${GITHUB_SHA}` is a label the workflow chose to attach. It is not computed from the image's contents.

#### Worked Example 1: a payload injected by a build step

**Scenario.** The attacker takes over the account that maintains `setup-build-helper` and moves tag `v2` to a new commit. That commit runs the line below, a harmless stand-in for real attacker code:

```bash
echo 'print("UNREVIEWED-MARKER")' >> "$GITHUB_WORKSPACE/app/main.py"
```

**Trace it.**

| Step | Precondition | Action | Gain | Evidence |
| --- | --- | --- | --- | --- |
| 1 | Workflow names `@v2`; attacker controls that repository | Move the tag | Attacker code runs as a step in the release job | `uses:` line; the run log shows which commit the tag resolved to |
| 2 | Step shares the workspace and runs before the build | Append to `app/main.py` | Payload is copied into an image layer | Image file differs from the committed file |
| 3 | Job has `id-token: write` | Request the token and exchange it | The cloud role's permissions | Cloud audit log of the role session |

**Why each step works.**

1. A tag is a movable pointer, so your file stays unchanged while the code behind it changes.
2. The workspace has no boundary between steps.
3. The trust policy checks *which job* is asking. The attacker's code **is inside that job**, so the exact match succeeds.

Step 3 is a second path. Even a role with no wildcard, allowed only to push to this one repository, lets the attacker push an image there.

**A probe that can fail.** Compare the image's application files with the commit. `docker create` makes a container without running it, so no code from the suspect image executes.

```bash
mkdir from-commit
git archive "$COMMIT" app | tar -x -C from-commit
cid=$(docker create "$IMAGE")
docker cp "$cid":/srv/app ./from-image
docker rm "$cid"
diff -r from-commit/app from-image
```

A match prints nothing and exits `0`. The tampered image exits `1` and shows:

```text
> print("UNREVIEWED-MARKER")
```

This probe covers **only** the application files. It says nothing about installed packages.

#### Worked Example 2: dependency substitution

**Scenario.** The attacker learns the private name `invoice-common` and publishes a package with that name on the public index, version `99.0.0`. The company's own latest version is `1.4.2`. The build log reads (abridged, illustrative):

```text
Looking in indexes: https://pypi.org/simple, https://packages.internal.example/simple
Collecting invoice-common
  Downloading https://files.pythonhosted.org/.../invoice_common-99.0.0.tar.gz
Successfully installed ... invoice-common-99.0.0
```

**Why it works, step by step.**

1. `--extra-index-url` adds a second place to search. It does not make your index preferred: pip ranks none of the locations above another. [sources.debian.org](https://sources.debian.org/src/python-pip/25.2%2Bdfsg-1/docs/html/cli/pip_install.rst)
2. The requirement gives no version, so the higher number, `99.0.0`, is chosen.
3. The file is a `.tar.gz` **source distribution**, a package that must be built at install time. Building it runs code from the package, so the attacker acts during your build and again when the app imports it.
4. The scanner sees `invoice-common 99.0.0`, finds no published flaw under that name and version, and reports nothing.

This route is often called **dependency confusion**. A look-alike misspelled name is another form of substitution.

**The evidence** is the download address and version in the log: a private package arrived from a public host.

#### Misconception 1: "Our image scans clean, so the supply chain is secured"

> [!question] Predict  
> The image from Worked Example 1 is rescanned a week later with a newer vulnerability database. Will the scanner now find the appended line?

> [!check]- Answer & Why  
> **No.** The line is not a package with a name and version, so there is nothing to look up. A newer database adds knowledge about published flaws; it gains no knowledge of what *your* `main.py` should contain.

**Refute.** Scanning the base image is narrower still: it never looks at the layers you add on top. Scanning the final image also misses tools that ran only in a discarded build stage, even though they could have altered what that stage produced. A newly published malicious package may have no database entry at scan time; one can appear after someone discovers it.

**Repair.** A scan answers "does this contain packages with **known** flaws?" It does not answer "did these bytes come from what we reviewed?"

#### Misconception 2: "Our repository is clean, so our artifact is clean"

> [!question] Predict  
> A reviewer reads every file at commit `c`, finds nothing harmful, and is right. Does that show the image built from `c` is harmless?

> [!check]- Answer & Why  
> **No.** The reviewer examined $S$. The image also depends on $D$ and $M$, which the reviewer never saw.

**Refute with two real cases.**

- **SolarWinds (disclosed 2020).** Malware on a build server swapped one source file for a malicious version while the product was compiling, and put the original back once the build finished. [crowdstrike](https://www.crowdstrike.com/fr-fr/blog/sunspot-malware-technical-analysis/)[theregister](https://www.theregister.com/security/2021/01/12/solarwinds-malware-was-sneaked-out-of-the-firms-orion-build-environment-6-months-before-anyone-realised-it-was-there-report/296596)
- **XZ Utils (2024).** The backdoored versions reached users as release archives (packaged downloads of the source). The piece that switched the backdoor on was absent from the project's Git repository. Disguised data that it used did sit there, posing as test files. [tukaani](https://tukaani.org/xz-backdoor/)

**Repair.** "Clean repository" is a claim about one input. "Clean artifact" is a claim about the output, and needs its own evidence.

#### Closing the gap

**Workflow: remove the unneeded helper, pin what remains, and separate building from releasing.**

```yaml
name: release
on:
  push:
    branches: [main]
permissions: {}
jobs:
  build:
    runs-on: ubuntu-latest
    permissions:
      contents: read
    steps:
      - uses: actions/checkout@<full-commit-hash>
        with:
          persist-credentials: false
      - run: docker build -t invoice-api:candidate .
      - run: docker save invoice-api:candidate -o image.tar
      - uses: actions/upload-artifact@<full-commit-hash>
        with: { name: image, path: image.tar }
  release:
    needs: build
    runs-on: ubuntu-latest
    environment: production
    permissions:
      id-token: write
    steps:
      - uses: actions/download-artifact@<full-commit-hash>
        with: { name: image }
      - uses: example-cloud/login@<full-commit-hash>   # inputs omitted
      - run: |
          docker load -i image.tar
          docker tag invoice-api:candidate registry.example.com/invoice-api:${GITHUB_SHA}
          docker push registry.example.com/invoice-api:${GITHUB_SHA}
```

> **Boundary:** the split keeps the **credential** away from build code. It does not keep the **image** honest. If the build job is tampered with, the release job faithfully pushes the tampered image.

**Containerfile: replace the `pip install` line.**

```dockerfile
COPY requirements.lock .
RUN pip install --prefix=/install \
      --index-url https://packages.internal.example/simple \
      --require-hashes --only-binary :all: \
      -r requirements.lock
```

Each lockfile entry names an exact version and hash:

```text
invoice-common==1.4.2 \
    --hash=sha256:<hash-of-the-reviewed-file>
```

- **One index.** Your internal index supplies public packages too, and must never fetch your private names from outside.
- **Hashes.** Left at its defaults, pip does not check for remote tampering. With hash checking on, every dependency, including indirect ones, needs an exact version and a hash, or the install stops. [pip.pypa.io](https://pip.pypa.io/en/latest/topics/secure-installs/)[sources.debian.org](https://sources.debian.org/src/python-pip/23.0.1%2Bdfsg-1/docs/html/topics/secure-installs.md)
- **`--only-binary :all:`** accepts only prebuilt packages (**wheels**), so no package has to be built by running its code during install.

**Invariants and probes.**

| Invariant | Probe | Pass condition |
| --- | --- | --- |
| Every `uses:` names a 40-character commit hash | `grep -nE '^[[:space:]]*(- )?uses:' .github/workflows/*.yml | grep -vE '@[0-9a-f]{40}([[:space:]]|$)'` | No output (the placeholders above are flagged until replaced) |
| Only listed package bytes install | On a test branch, change one character of a lockfile hash | Build fails |
| Application files equal the commit | The `diff -r` probe | Exit `0` |

**Where these controls stop.**

- A hash fixes **which** bytes you get, not whether they are good. A package that was malicious when you locked it stays malicious.
- A pinned action may still download unpinned code while it runs.
- A tampered build machine, as in the SolarWinds case, can defeat every pin. Use a fresh machine for each build. For high-value releases, also build on a second, separately managed machine and compare the file contents, allowing for harmless differences such as timestamps.
- Running the build inside a container does not close the gap, because the tampering step is inside with your files.

### Contrasting Cases

| Case | What happened | Source clean? | Scan result | Diagnosis | Control that catches or blocks it |
| --- | --- | --- | --- | --- | --- |
| A | Moved tag runs a step that edits `main.py` | Yes | Clean | Injected payload | Full commit-hash pin; file comparison |
| B | Public package takes a private name with a higher version | Yes | Clean | Dependency substitution | Single index; hash lockfile |
| C | Implant on a reused build machine swaps a file during compile | Yes | Clean | Injected payload | Fresh runner; independent rebuild and compare |
| D (non-example) | The lockfile asks for an old library with a published CVE | Flawed request, honestly recorded | **Flagged** | Known-vulnerable dependency | Upgrade; this is what scanning is for |
| E (non-example) | A reviewer approves a commit containing hostile code | **No** | May be clean | Review failure, **no** source-to-artifact gap | Better review; the artifact faithfully matches the source |

The deciding question: **does the artifact differ from what the reviewed source asked for?** A, B, and C: yes. D and E: no.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Explain in two or three sentences why an exact subject match in a role trust policy does not stop a tampered build step from using the role.

> [!check]- Answer & Why  
> The signed claims token describes the **job** (repository, environment), not the individual steps inside it. A tampered step runs within that job, and the job has permission to request the token, so the claims are genuine and the exact match succeeds. The fix is to keep unreviewed code out of jobs that can request the token.

> [!question] 2. Discrimination  
> A lockfile pins `report-lib==2.0.0` with a hash. Three months later it emerges that the publisher had hidden a data-stealing function in that exact file before you locked it. Is this dependency substitution? Would `--require-hashes` have stopped it?

> [!check]- Answer & Why  
> **No, and no.** You asked for this file and received this file, so nothing was substituted. The hash confirms sameness, not safety. This is malicious third-party code that you chose to trust. The responses are removing it, replacing exposed secrets, and reviewing new dependencies before locking them.

> [!question] 3. Faded trace  
> Two workflows use the same cache key, and in this CI system both can write it.
>
> - `pr-check` runs with base-repository authority, checks out a contributor's code, runs its tests, and saves the folder `.build-cache/`.
> - `release` restores `.build-cache/` and then builds, reusing any compiled files it finds there.
>
> Precondition 1 is given: an attacker can open a pull request. Complete the trace, then state the scan result and the cut point.

> [!check]- Answer & Why
>
> 1. **Action:** the pull request's test code writes a tampered compiled file into `.build-cache/`. **Gain:** the file is saved to the shared cache.
> 2. **Precondition:** `release` restores that key. **Action:** the build reuses the file instead of compiling the reviewed source. **Gain:** payload in the artifact.
>
> **Scan:** likely clean, since a tampered compiled file is not a listed package with a published flaw. **Cut point:** `release` must not restore anything a less trusted job can write. Also stop running contributor code with base-repository authority. Pinning actions would not cut this path.

> [!question] 4. Novel transfer  
> The scanner reports zero findings for the image built below. Name the failure, explain whether the second stage protects you, and write the fix.
>
> 
>
```dockerfile
FROM golang:1.23@sha256:<digest> AS build
RUN curl -sSf https://tools.example.com/latest/install.sh | sh
WORKDIR /src
COPY . .
RUN go build -o /out/server ./cmd/server

FROM scratch
COPY --from=build /out/server /server
USER 10001
ENTRYPOINT ["/server"]
```

> [!check]- Answer & Why  
> **Failure:** a route for a payload injected by a build step. The script's content can change at any time and runs as root in the build stage.
>
> **Second stage:** it does not protect you. The script is discarded, but its effects remain. It can replace the compiler, so source copied **afterwards** is still compiled into a tampered binary.
>
> **Fix:** download a fixed version and check it against a hash committed in the repository before using it.
>
> 
>
```dockerfile
RUN curl -sSfLo tool.tar.gz https://tools.example.com/v2.4.1/tool.tar.gz \
 && echo "<reviewed-sha256>  tool.tar.gz" | sha256sum -c - \
 && tar -xzf tool.tar.gz -C /usr/local/bin
```
>
> A source-to-binary file comparison cannot work here, so use an independent rebuild if you need to check the output.

> [!question] 5. Spiral link (ch03.it08 and ch07.it06)  
> A tampered image runs with non-root user, read-only root filesystem, all capabilities dropped, the default seccomp profile, and default-deny network policy. What do these achieve? Which ch07.it06 habits act earlier?

> [!check]- Answer & Why  
> The runtime restrictions **limit** what the payload can do; they do not remove it. It still runs as the application, can use whatever data and network access the application is allowed, and shares the host's kernel. The earlier controls are **full commit-hash pinning** for actions and a **dependency lockfile with hashes**, which stop certain substitutions from entering the build at all.

### Retention Anchors

**Primitives**

- Artifact = build(reviewed source, downloaded inputs, build machine state).
- Review checks the source. A CVE scan checks for known flaws. A subject match checks which job is asking. **None compares artifact with source.**
- A hash fixes which bytes arrive, not whether they are trustworthy.

**Causal edges**

- Moved tag → attacker step → edited workspace → payload in image.
- Two indexes plus no exact version and hash → higher public version wins → substituted package.
- Shared cache or reused machine → less trusted write → trusted build reuses it.
- Token permission in a tampered job → genuine claims → role obtained.

**Refuted**

- "A clean base-image scan secures the build." It inspects neither your added layers nor where their bytes came from.
- "A clean repository means a clean artifact." The repository is only one input.
- "Splitting build and release protects the image." It protects the release credential.
