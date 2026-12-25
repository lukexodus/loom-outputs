## Tags Move, Digests Do Not

### Advance Organizer

This unit sits where **building an image** meets **trusting what went into it**. A containerfile is a text file of build instructions whose steps add layers, and its `FROM` line names the **base image** those layers sit on.

The problem is that a containerfile can stay unchanged while the base image behind its `FROM` line changes. Anyone who can change what that name points to can change what you build.

Two words first. A **registry** is a server that stores images and hands them out. To **push** is to upload an image to it, and to **pull** is to download one.

Throughout this unit, assume each build runs on a **fresh build machine** with no images stored on it, so it must ask the registry. A machine that has built before may reuse a stored copy, depending on the builder and its settings.

> [!question] Entry Prediction  
> Your containerfile begins:
>
> 
>
```
FROM registry.example.com/base/python:3.12
```
>
> You build on Monday. On Thursday you build again on a fresh machine, without editing any file. Is Thursday's base image guaranteed to be the same as Monday's?
>
> Commit to **yes** or **no**, and give one reason.

> [!check]- Answer & Why  
> **No.** `3.12` after the colon is a label the registry looks up at the time you ask. Whoever can push to `base/python` can aim that label at a different image between Monday and Thursday. Your file records the *name* you asked for, not the *content* you got.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: fingerprint some bytes

`sha256sum` reads bytes and prints a 64-character fingerprint of them. Here `printf` produces the text, the pipe `|` passes it on, and `\n` means "end of line". The trailing `-` in the output means the bytes came through the pipe.

```console
$ printf 'port=8080\n' | sha256sum
732322f37243042be9e5af21441ccfeed748f1cc2dacce6a9cc8cf31b4207083  -
$ printf 'port=8081\n' | sha256sum
1881b5b156046293f7b500dc790cb1b0f24751dbc5442bfe711fbb20d66b5146  -
```

One character changed, and the whole output changed. Running either line again gives the same output, on any machine.

This is a **cryptographic hash**: a calculation that turns any amount of data into a short value of fixed length, such that:

| Property | Meaning |
| --- | --- |
| Repeatable | The same bytes always give the same value. |
| Sensitive | Changing any byte gives an unrelated-looking value. |
| Hard to forge | Nobody knows a practical way to make different bytes that give a chosen SHA-256 value, or two inputs that share one. |

SHA-256 is one such hash. Its 64 hexadecimal digits carry $64 \times 4 = 256$ bits. It does not hide or encrypt anything. It identifies.

#### Representational: images named by their fingerprints

A **content digest** is a hash of some content, used as that content's name, and written like `sha256:7323…`.

An image is stored as layers plus a short **contents list** that names each layer by its digest. (Real lists also name the image's settings and carry more fields.) The digest of the whole image is the hash of that list.

The toy version below uses one line of text to stand in for each layer's files.

| Toy layer | Its text | Digest (shortened) |
| --- | --- | --- |
| OS files | `os files` | `8a517f24…` |
| Python, first build | `python 3.12, build 1` | `e8e1cbde…` |
| Python, rebuilt | `python 3.12, build 2` | `087414e5…` |

| Toy contents list | Layers named | Digest of the list |
| --- | --- | --- |
| Monday | `8a517f24…`, `e8e1cbde…` | `21633d3e…` |
| Thursday | `8a517f24…`, `087414e5…` | `d1e9386d…` |

A changed layer gets a new digest. The list naming it therefore has different text, so the list gets a new digest too. A change anywhere inside shows up at the top.

A **tag** is the label after the colon, such as `3.12`. The registry keeps a record of which digest each tag points to, and that record can be changed. This is a **mutable tag** (*mutable* means "can be changed").

```mermaid
flowchart LR
    F1["FROM name:3.12"] --> T["Tag 3.12<br/>a record that can be re-aimed"]
    T -. "Monday: points here" .-> M["Contents list<br/>sha256:21633d3e..."]
    T == "Thursday: re-aimed by a push" ==> N["Contents list<br/>sha256:d1e9386d..."]
    F2["FROM name@sha256:21633d3e..."] --> M
    M --> L1["Layer 8a517f24<br/>OS files"]
    M --> L2["Layer e8e1cbde<br/>Python build 1"]
    N --> L1
    N --> L3["Layer 087414e5<br/>Python build 2"]
```

#### Abstract: the rule

> **A tag answers "what does the registry call this *now*?" A digest answers "which exact bytes?"**

Writing `name@sha256:…` instead of `name:tag` is called **pinning**.

#### Worked example: pin a base image

**Step 1. Find what the tag points to now.** Pull it and read the `Digest:` line. This output is illustrative and trimmed, and uses the toy digest:

```console
$ docker pull registry.example.com/base/python:3.12
3.12: Pulling from base/python
Digest: sha256:21633d3edba155b345cc5488cbb024c8bf4676ffb880405968caaab65b377d5b
Status: Downloaded newer image for registry.example.com/base/python:3.12
```

*Why:* you cannot pin content you have not identified. Use this registry digest, not a local "image ID", which may be a different number.

**Step 2. Decide whether you trust that image.** Check who publishes it and inspect what it contains.  
*Why:* pinning freezes whatever was there when you looked, good or bad.

**Step 3. Write the pinned line**, with all 64 characters.

```
FROM registry.example.com/base/python:3.12@sha256:21633d3edba155b345cc5488cbb024c8bf4676ffb880405968caaab65b377d5b
```

*Why:* when both are written, common builders follow the digest. The `3.12` is only a note for human readers, and is not checked against the digest.

**Step 4. Add a check that can fail.** The invariant is: *every `FROM` line names a full digest.*

```bash
grep -iE '^[[:space:]]*FROM[[:space:]]' Containerfile \
| grep -vE '@sha256:[0-9a-f]{64}([[:space:]]|$)'
```

*Why:* the first `grep` picks out `FROM` lines in upper or lower case. The second removes (`-v`) those carrying 64 hexadecimal characters after `@sha256:`. Anything printed is a violation. No output is a pass.

On the unpinned line from the Entry Prediction, this prints the line. On the pinned line, it prints nothing.

#### Faded example: your turn

> [!question] Complete the steps  
> A containerfile says `FROM registry.example.com/base/nginx`. Pulling that name prints:
>
> 
>
```
Digest: sha256:b92807a9c92a6c8de47beedf4a1a5486e804a533c5ad59e9833cd074105ecfa4
```
>
> 1. Which tag was being used?
> 2. Write the pinned `FROM` line.
> 3. The publisher pushes a new image tomorrow. What does your next fresh build start from?

> [!check]- Answer & Why
>
> 1. **`latest`.** It is the tag assumed when you write none. It is an ordinary movable tag and does not promise "newest".
> 2. `FROM registry.example.com/base/nginx@sha256:b92807a9c92a6c8de47beedf4a1a5486e804a533c5ad59e9833cd074105ecfa4`
> 3. **The old image, `b928…`.** Your line asks for particular content, so re-aiming a tag has no effect on it. You get the new image only after you change the line.

### First-Principles Mechanism & Misconceptions

#### Why a digest cannot move

A tag is a **stored record**: someone wrote "`3.12` means this", and someone with permission can write something else. A digest is a **calculation**: the content determines it. The builder can hash what it receives and reject it if the result differs from what you asked for. So even a registry that has been broken into cannot pass off other bytes under your digest.

That protection assumes the digest in your file came from a trustworthy moment and that nobody unauthorized can edit the file.

#### The attack path this cuts

|  | Tag-based build |
| --- | --- |
| **Preconditions** | Attacker holds a credential that can push to `base/python`; your `FROM` uses a tag; your build machine fetches fresh. |
| **Action** | Attacker pushes an altered image under the same tag. |
| **Gain** | Your next build starts from the attacker's files. Later `RUN` steps execute programs from them, and can reach any secret mounted into those steps. |
| **Cut point** | Pin the digest. The push still succeeds, but your build does not select it. |

#### Boundary conditions

- **A registry may refuse to move tags.** That is a setting on the server, which you must trust and verify. The text of your `FROM` line cannot show it.
- **One name can cover several processor types.** The digest may name a list of per-processor images. Different processors then receive different files, all from one fixed set.
- **Pinned content can be deleted.** The build then fails rather than substituting something else.
- **Pins go stale.** A pinned base never receives fixes by itself. Updating means finding the new digest, reviewing it, and changing the line.
- **Only the base is fixed.** A `RUN` step that downloads packages can fetch different ones on Thursday.

#### Misconception 1: "The same tag always names the same image"

**Predict:** `FROM …/python:3.12.2` is very specific. Can two fresh builds of it get different images?

**Refute:** Yes. The registry looks up `3.12.2` the same way it looks up `latest`. A publisher may *habitually* leave such a tag alone, or rebuild it to include a fix. Someone with a stolen credential need not follow any habit.

**Repair:** Precision in a tag's spelling is a naming convention. Only `@sha256:` ties the request to content.

#### Misconception 2: "Pinning a digest shows that the image is safe"

**Predict:** A base image is pinned and the builder confirms the digest matches. What has been established about its behavior?

**Refute:** Nothing. Suppose the attacker re-aims the tag *before* you do Step 1. You copy the attacker's digest, and every later check passes perfectly. An honest image pinned by digest also keeps all its flaws.

**Repair:** A matching digest means "these are the bytes I named". It does not mean "these bytes are good".

Checking the image against published lists of known flaws does not close the gap. It says nothing reliable about deliberately planted code, and a check of the base alone misses what later `RUN` steps download.

A pin also adds no isolation. The running container is still an ordinary host process sharing the host's kernel, unlike a virtual machine with its own guest kernel.

### Contrasting Cases

Between Monday and Thursday, the publisher re-aims the tags `latest`, `3.12` and `3.12.2`. (`2163…` is shortened for the table. A real line needs all 64 characters.)

| `FROM registry.example.com/base/python` followed by | Thursday's fresh build starts from | Base fixed by your file? |
| --- | --- | --- |
| nothing | whatever `latest` points to | No |
| `:3.12` | whatever `3.12` points to | No |
| `:3.12.2` | whatever `3.12.2` points to | No, although it looks fixed |
| `:3.12@sha256:2163…` | Monday's `2163…` | **Yes** |

**Non-example 1: pinned base, changing build.**

```
FROM registry.example.com/base/python@sha256:21633d3edba155b345cc5488cbb024c8bf4676ffb880405968caaab65b377d5b
RUN apt-get update && apt-get install -y curl
```

`apt-get` is a package installer. This step asks a package server what is current, so the *starting point* is fixed but the *result* may differ.

**Non-example 2: pinned, yet not least-privilege.** Suppose the pinned base sets no `USER`, you add none, and the runtime's settings are typical defaults. Inspecting the container's first process might show:

```console
$ grep -E 'NSpid|^Uid|CapEff' /proc/4812/status
Uid:    0       0       0       0
CapEff: 00000000a80425fb
NSpid:  4812    1
```

It runs as root with a set of effective capabilities. The digest fixed which files the image holds. It did not remove root, drop a capability, or change what the runtime grants.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> A colleague proposes: "Let's re-aim `sha256:2163…` at the patched image, so nobody has to edit files." Explain why this cannot work.

> [!check]- Answer & Why  
> A digest is computed from the content; it is not a record anyone assigns. The patched image has different bytes, so it has a different digest. Serving it under `2163…` would fail the builder's check. Users of the pin must change their line. A tag can be re-aimed precisely because it is only a stored record.

> [!question] 2. Discrimination  
> Which lines are correctly pinned? `<64>` stands for the full 64 hexadecimal characters.
>
> - A. `FROM registry.example.com/base/python:3.12.2`
> - B. `FROM registry.example.com/base/python:sha256-<64>`
> - C. `FROM registry.example.com/base/python@sha256:21633d3e`
> - D. `FROM registry.example.com/base/python:latest@sha256:<64>`

> [!check]- Answer & Why  
> **Only D.**
>
> - A is a tag, however precise it looks.
> - B is also a tag. It follows a colon and uses a hyphen, so it is merely a label *shaped like* a digest, and can be moved.
> - C is a shortened digest, which is not a valid reference. The build fails.
> - D has a full digest after `@`. The word `latest` does not affect what is selected.

> [!question] 3. Novel transfer  
> A deployment bundle contains a containerfile:
>
> 
>
```
FROM registry.example.com/base/python
RUN apt-get update && apt-get install -y curl
COPY app.py /app.py
USER 10001
```
>
> and a workflow file, which lists commands for a build machine that starts empty each night:
>
> 
>
```yaml
steps:
  - run: docker build -t registry.example.com/shop/api:prod .
  - run: docker push registry.example.com/shop/api:prod
```
>
> A server fetches and starts `registry.example.com/shop/api:prod` each morning.
>
> 1. With no file edits, what can differ from one day to the next?
> 2. Trace an attack from a stolen push credential for `base/python` to the server.
> 3. You have reviewed the base image at digest `d1e9386dec61f732532cfe87cba03f25e540aedf471f614983c95f1e8fa6d964`. Harden the `FROM` line.
> 4. Name two things that fix leaves open.

> [!check]- Answer & Why  
> **1.** The base (no tag means `latest`), the installed `curl` package, therefore the content of your image, and therefore what `:prod` points to and what the server runs.
>
> **2.**
>
| Precondition | Action | Gain |
| --- | --- | --- |
| Credential can push to `base/python` | Push altered image as `latest` | Controls what the tag selects |
| Nightly fresh build uses that tag | Build runs | Attacker's files enter your build |
| Workflow pushes the result as `:prod` | Push runs | `:prod` now carries them |
| Server fetches `:prod` | Server starts it | Attacker's files run on the server |
>
> `USER 10001` does not stop this. It comes after the `RUN` step, and attacker-supplied files are already in the image.
>
> **3.** `FROM registry.example.com/base/python@sha256:d1e9386dec61f732532cfe87cba03f25e540aedf471f614983c95f1e8fa6d964`
>
> This cuts the path at the second row. The Step 4 check verifies that the line stays pinned.
>
> **4.** Any two of:
>
> - `apt-get` still downloads whatever is current.
> - `:prod` is itself a movable tag, so anyone who can push to `shop/api` controls the server. Have the server use `shop/api@sha256:…`, with the digest reported when your build was pushed.
> - The pin does not show that the base is safe. Your review is separate evidence, with its own limits.
> - The pin will miss later fixes until someone updates it.

> [!question] 4. Spiral link: one thing, two names  
> In *One Process, Two Views*, the line `NSpid: 4812 1` showed one process with two numbers. You restart the container from the same pinned image and see `NSpid: 5330 1`. What does `PID 1` share with a tag, how is a digest different, and what did the digest keep the same?

> [!check]- Answer & Why  
> Like a tag, `PID 1` is a name that only has meaning relative to where you look it up, and it can come to refer to something else: a new process now holds it. A digest is computed from content, so it means the same thing from every machine and view. The pin kept the image's files the same. It did not keep the same process or host PID, and it says nothing about the namespaces, capabilities or other restrictions the runtime applies.

### Retention Anchors

**Primitives**

- **Cryptographic hash:** same bytes, same value; changed bytes, unrelated value.
- **Content digest:** a hash used as the name of content.
- **Mutable tag:** a registry record that can be re-aimed.

**Causal edges**

- Changed layer → new layer digest → new contents list → new image digest.
- Tag + push permission + fresh build → someone else can change your base.
- Full digest in `FROM` → same base content, or the build fails.
- Same base ≠ same build result.

**Refuted**

- ~~A precise tag is fixed.~~ Any tag can move unless something outside your file prevents it.
- ~~Pinned means safe.~~ Pinned means *identified*. Safety, privilege and isolation need their own evidence.
