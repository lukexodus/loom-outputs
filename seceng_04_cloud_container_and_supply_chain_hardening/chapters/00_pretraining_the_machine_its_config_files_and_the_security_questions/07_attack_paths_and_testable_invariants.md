## Attack Paths and Testable Invariants

### Advance Organizer

**Where you are.** This is the last kind of tool you need before studying real isolation: a way to say precisely what "safe" means and to find out when it is false. Later chapters apply it to *deployment bundles*, the sets of text files that tell machines what to run, as which identity, and with what access.

**What you bring.**

- *Filesystem tree and mounts:* every file is reached by walking down from `/`, and a read-only mount refuses writes to the files under it.
- *Identity, permission, and credentials:* the kernel decides file access from a process's user and group IDs, while a remote service decides requests from the credential presented.

**The problem.** "The app is isolated" sounds like a fact, but nobody can test it. It does not say *who* cannot do *what* to *which thing*, or what you would observe if it were wrong.

**Scope.** Kernel isolation features, build-job identity, and tracing where a released file came from are later units. This unit supplies the reasoning they all use.

> [!question] Entry Prediction  
> An app runs as UID 10001 and also belongs to group 2000. Every night, a scheduled job runs `sh /opt/jobs/nightly.sh` as root.
>
> 
>
```text
drwxrwx--- 2 root 2000 4096 /opt/jobs
-rw-r----- 1 root 2000  212 /opt/jobs/nightly.sh
```
>
> An engineer, acting as the app, tries to append a line to the script and gets `Permission denied`. She concludes, "The app cannot get root through this job."
>
> Is her conclusion true, false, or undecidable from these facts? Commit to an answer and one reason.

> [!check]- Answer & Why  
> **False.** The *file* refuses group writes, but the *directory* `/opt/jobs` gives group 2000 `rwx`. A process with write and search permission on a directory can rename or delete the entries inside it and create new ones.
>
> So the app can move `nightly.sh` aside and create its own `nightly.sh`. The root job looks up the path when it runs, finds the new file, and executes it. Her attempt tested one way of changing what root runs, and there was a second.

---

### Concrete-to-Abstract Model

#### 1. Start with observed facts

These describe the system *before* anyone changed it. Suppose the app is process 4120.

```text
$ grep -E '^(Name|Uid|Gid|Groups)' /proc/4120/status
Name:   reportd
Uid:    10001  10001  10001  10001
Gid:    10001  10001  10001  10001
Groups: 2000

$ ls -ld / /opt /opt/jobs /opt/jobs/nightly.sh
drwxr-xr-x root root  /
drwxr-xr-x root root  /opt
drwxrwx--- root 2000  /opt/jobs
-rw-rw---- root 2000  /opt/jobs/nightly.sh

$ grep jobs /proc/4120/mounts
/dev/sdb1 /opt/jobs ext4 rw,relatime 0 0
```

(The listing is trimmed to the relevant columns. The four numbers on the `Uid` and `Gid` lines are variants of the ID that the kernel tracks, and here they agree.)

The scheduler's configuration file says:

```yaml
jobs:
  - name: nightly-report
    run_as_uid: 0
    command: ["sh", "/opt/jobs/nightly.sh"]
```

#### 2. Foothold and trust boundary

A **foothold** is what you assume the attacker *already* controls. Here it is "can run any command as UID 10001, with groups 10001 and 2000." You do not need to know how they got it. You assume the app has a bug and ask what that bug would be worth.

A **trust boundary** is a line between a less trusted side and a more trusted side, where something from the first can affect the second. The kernel's permission check is how this line is enforced between UID 10001 and root.

Look for places where the trusted side *consumes something the less trusted side can change*. Here, root runs a file.

```mermaid
flowchart LR
    F["Foothold<br/>UID 10001, group 2000"] --> A["Path A<br/>edit nightly.sh"]
    F --> B["Path B<br/>rename it, create a new one"]
    A --> J["Trust boundary crossed<br/>root job reads nightly.sh"]
    B --> J
    J --> G["Attacker's commands<br/>run as UID 0"]
```

#### 3. An attack path is a chain of preconditions

A **precondition** is a fact that must be true for a step to work. An **attack path** is a sequence of steps from the foothold to a harmful result, where each step's preconditions are met by the configuration or by an earlier step.

| Step in path A | Must be true | Evidence |
| --- | --- | --- |
| Reach the file | Every directory on the way allows lookup by this identity | `ls -ld` |
| Change the file | Group 2000 has write on it **and** the identity is in group 2000 | `ls -ld`, `status` |
| Write is not blocked by the mount | The mount is `rw` | mount table |
| Gain root | A UID 0 job later runs the file | job configuration |

Within one path, the preconditions join with **and**, so removing any one cuts that path. Separate paths join with **or**, so the attacker needs only one of them.

#### 4. An invariant paired with a probe that can fail

An **invariant** is a statement that must stay true throughout a stated scope. It names who, what action, and which object:

> No process with UID 10001 and groups 10001 and 2000 can change what `sh /opt/jobs/nightly.sh` reads when root runs it.

A **probe** is a command or request whose result would show the invariant to be false. A useful probe:

- acts with the **same identity** as the foothold,
- aims at the **real target**, and
- has a possible output that means **"violated"**, which you have confirmed it can produce.

A passing probe means "this particular violation was not observed." It does not prove that no other path exists.

**What "isolated" does not mean.** Two processes on one machine send system calls to the same kernel. File permissions and read-only mounts are decisions that kernel makes. They do not make the processes as separate as two computers, and a flaw in the kernel is a possible path that no permission probe examines.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: close the root job path

**Step 1. Fix the foothold and the harm.**  
Foothold: any command as UID 10001 with group 2000. Harm: attacker-chosen commands run as UID 0.  
*Why first:* without both ends, you cannot tell which configuration lines matter.

**Step 2. List every way to reach the harm through this file.**  
Edit the file, replace it in `/opt/jobs`, or replace a directory higher up (through write access to `/opt` or `/`).  
*Why:* the job trusts a **path**, so everything that decides what the path leads to is part of the target.

**Step 3. State the invariant.** Use the one from section 4.  
*Why this wording:* "cannot change what root reads" covers editing and replacing. "Cannot edit the file" would miss replacement.

**Step 4. Write the probe and run it before fixing anything.**

```bash
# Run as root. setpriv starts a shell with exactly the app's IDs.
setpriv --reuid=10001 --regid=10001 --groups=2000 sh -c '
for p in / /opt /opt/jobs /opt/jobs/nightly.sh; do
  if   [ ! -e "$p" ]; then echo "PROBE BROKEN $p"
  elif [ -w "$p" ];   then echo "VIOLATED     $p"
  else                     echo "not-writable $p"
  fi
done'
```

`-e` asks "does this exist?" and `-w` asks "may I write this?" The probe changes no files.

```text
not-writable /
not-writable /opt
VIOLATED     /opt/jobs
VIOLATED     /opt/jobs/nightly.sh
```

*Why run it first:* you have now seen the probe report a violation, so a later clean result carries information.

**Step 5. Remove the preconditions.**

```bash
chown root:root /opt/jobs /opt/jobs/nightly.sh
chmod 0755 /opt/jobs
chmod 0644 /opt/jobs/nightly.sh
```

*Why both objects:* fixing only the file leaves path B. Read access stays open here because we assume the script holds no secret. Root can still run it.

Mounting `/opt/jobs` read-only as well would add a second, independent block, provided nothing legitimate needs to write there.

**Step 6. Run the same probe again.** All four lines should now read `not-writable`.

**Step 7. State what remains unchecked.**

- Other files that `nightly.sh` runs or reads as instructions
- Other root jobs
- Whether the script was **already** altered (compare it with a trusted copy, because fixing permissions does not undo an earlier edit)

#### Misconception: "It is in the config file, so the control is verified"

```yaml
mounts:
  - path: /opt/jobs
    readonly: true      # this tool only recognizes read_only
```

In this teaching format, the tool silently ignores keys it does not recognize. A reviewer sees "read only," but the mount table still says `rw`.

A configuration file records **intent**. The mount table, the process status, and the service's response to a request show **effect**. Even a correctly spelled file may not have been applied to the process that is running now.

#### Misconception: "My attack failed, so there is no path"

| Why the attempt failed | What it actually shows |
| --- | --- |
| Probe ran without group 2000 | A *different identity* cannot write |
| Path was typed as `nigthly.sh` | `[ -w ]` is false for a missing file |
| Only appending was tried | Path A is blocked, and path B is untested |

"No path" means *not path A* **and** *not path B* **and** every other path. To support that claim, enumerate the routes from the configuration, then probe to check that the running system matches your analysis.

#### Faded example: the same shape in cloud permissions

**IAM** (identity and access management) is the service that decides which identity may perform which action on which resource. A **function** here is a small program the cloud runs on a schedule, using an identity assigned to it.

This is simplified teaching syntax:

```json
{
  "identities": {
    "report-app": {
      "allow": [
        {"action": "storage:ReadObject",   "resource": "bucket/reports"},
        {"action": "functions:UpdateCode", "resource": "function/nightly-cleanup"}
      ]
    },
    "cleanup-admin": {
      "allow": [
        {"action": "storage:DeleteObject", "resource": "bucket/temp"},
        {"action": "secrets:Read",         "resource": "secret/db-password"}
      ]
    }
  },
  "functions": {
    "nightly-cleanup": {"runs_as": "cleanup-admin"}
  }
}
```

The app's only job is reading reports. The function's only job is deleting temporary files. The function can also open network connections to outside addresses.

There is no **wildcard** (`*`, meaning "any action" or "any resource") anywhere.

```mermaid
flowchart LR
    R["report-app credential"] -->|"may update code of"| F["function/nightly-cleanup"]
    F -->|"runs as"| C["cleanup-admin"]
    C -->|"may read"| S["secret/db-password"]
```

> [!question] Faded step: finish the path  
> **Given step 1:** the attacker holds `report-app`'s bearer credential, so they can replace the function's code.
>
> 1. Write the remaining steps and preconditions that let the attacker obtain the database password.
> 2. Which permissions should be removed?
> 3. State an invariant.
> 4. Give a probe, the result that would falsify the invariant, and how you would know the probe is not broken.

> [!check]- Answer & Why  
> **1. Path.** The schedule runs the replaced code, **and** that code runs as `cleanup-admin`, **and** `cleanup-admin` may read the secret, **and** the code can send what it reads to the attacker.
>
> **2. Cuts.** Remove `functions:UpdateCode` from `report-app`, because reading reports does not need it. Also remove `secrets:Read` from `cleanup-admin`, because deleting temporary files does not need it. Either removal cuts *this* route to the password. The first stops the takeover, and the second limits the damage if someone else changes the code.
>
> **3. Invariant.** "The holder of `report-app`'s credential cannot cause code of their choosing to run as another identity."
>
> **4. Probe.** In a test copy of the environment, use `report-app`'s credential to:
>
> - read a report, which should **succeed** and shows that the credential works;
> - update the function's code with harmless content, which should be **denied** (for example, `403 Forbidden`).
>
> A successful update falsifies the invariant. A response such as `401 Unauthorized` means authentication failed, so the probe tells you nothing about authorization. This probe covers one route, so you still need to check every other permission `report-app` has.
>
> **Why wildcards did not matter:** escalation came from *combining* narrow permissions. `report-app` cannot read the secret directly, but it can control something that can.

---

### Exit Check (Production & Transfer)

> [!question] A. Explain the cause  
> A teammate says, "The config says read-only, and my overwrite attempt failed. Verified." In three or four sentences, explain why this does not establish an invariant and what you would do instead.

> [!check]- Answer & Why  
> The config shows what someone intended, which may differ from what the running system enforces. One failed attempt covers one identity, one target, and one method, and it might have failed because of a typo or a missing group. State who must not be able to change what, list the routes to that change, and check each with a probe using the right identity. Confirm that the probe can report a violation, because a test that prints "safe" in every situation gives no evidence.

> [!question] B. Transfer to a build pipeline  
> A **CI/CD pipeline** is automation that builds and publishes software when code changes. This GitHub-style workflow file describes one. Assume its steps run in order, on one machine, as one user who owns the project files.
>
> 
>
```yaml
name: release
on:
  push:
    branches: [main]
jobs:
  publish:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4       # copies the project files here
      - name: scan
        run: ./scan-components.sh       # stops if a component has a known flaw
      - name: format
        run: curl -s https://tools.example.net/format.sh | sh
      - name: upload
        run: ./upload.sh
        env:
          RELEASE_KEY: ${{ secrets.RELEASE_KEY }}
```
>
> `curl ... | sh` downloads text and runs it as shell commands. `RELEASE_KEY` is a bearer credential that permits publishing releases, and only the `upload` step receives it. The scan passes. The team does not control `tools.example.net`.
>
> Trace a path to theft of the key, then give an invariant, a probe, and a fix.

> [!check]- Answer & Why  
> **Path.**
>
> 1. Whoever controls `tools.example.net` changes `format.sh` (foothold).
> 2. The `format` step runs it as the user who owns the project files.
> 3. It can therefore rewrite `./upload.sh`.
> 4. The `upload` step runs the altered script **with** `RELEASE_KEY`.
> 5. The script sends the key out, assuming outbound connections are allowed.
>
> Giving the key only to the last step does not help, because an earlier step controls what the last step runs. This has the same shape as the root job: less trusted content changes a file that a more privileged step executes.
>
> **Invariant.** "No code that people outside the team can change runs in the job that uses `RELEASE_KEY`."
>
> **Probe.** In a test copy with a fake key, make the download address serve a script that adds a harmless marker line to `upload.sh`. If the marker appears when `upload` runs, the invariant is violated. You should see it before the fix.
>
> **Fix.** Remove the download. If formatting is needed, keep a reviewed copy of the script in the project and run that. Rerun the probe with the same altered content being served, and expect no marker. Then check the job's other outside inputs, including `actions/checkout@v4`, which is also code maintained elsewhere. This version label can be moved to different code, so the invariant as worded is not yet fully established.
>
> **About the clean scan.** A component scan compares software parts against published lists of known flaws (often called CVEs). It did not examine whether downloaded commands could rewrite the upload step. A passing scan does not secure the build process.

---

### Retention Anchors

**Core primitives**

- **Foothold:** what the attacker is assumed to control already.
- **Trust boundary:** where something less trusted can affect something more trusted.
- **Attack path:** steps whose preconditions are all met, from foothold to harm.
- **Invariant and probe:** who cannot do what to which thing, plus an observation that could show otherwise.

**Causal edges**

- Control over what a privileged actor runs → the ability to act with its privilege.
- Removing one required precondition → cuts that path, not necessarily the others.
- Several narrow permissions → can combine into broad effective power.

**Boundary conditions**

- A configuration line is evidence of intent, not of effect.
- A failed attempt speaks only for its identity, target, method, and moment.
- A passing probe does not cover routes it never tested.
- Blocking future changes does not undo earlier ones.

**The sentence to keep:** replace "it is isolated" with "*this identity* cannot *do this* to *that object*, and *this probe* would show me if it could."
