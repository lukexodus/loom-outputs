## Chapter 0 Synthesis: Pre-Training: The Machine, Its Config Files, and the Security Questions

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    CFG["Config file: JSON or YAML text"] -->|"parsed into"| STRUCT["Maps and lists"]
    STRUCT -->|"steers behavior of"| PROC["Process: PID, UID, GIDs"]
    PROG["Program: file of instructions"] -->|"started as"| PROC

    REQ["API request to an IP address and port"] -->|"kernel hands it to the listener"| PROC
    PROC -->|"if serving a caller"| APP{"Application: who is asking, and may they?"}
    APP -->|"refuse"| DENY["Request denied"]
    APP -->|"allow"| SYS["System call to the kernel"]
    PROC -->|"own work"| SYS
    PROC -->|"may send its own requests"| REQ

    SYS -->|"for file access"| PATH["Path lookup from /"]
    PATH --> MOUNT{"Deepest visible mount: options allow it?"}
    MOUNT -->|"no"| FAIL["Kernel refuses"]
    MOUNT -->|"yes"| PERM{"UID 0, else owner, group, or other"}
    PERM -->|"no"| FAIL
    PERM -->|"yes"| EFFECT["Operation happens"]

    FOOT["Attacker foothold"] -.->|"crosses a trust boundary into"| CFG
    FOOT -.->|"crosses a trust boundary into"| REQ
    EFFECT -->|"if every step lines up"| HARM["Harm"]
    PROBE["Invariant plus probe"] -.->|"observes whether it holds"| EFFECT
```

**Read it as one sentence:** a *process*, steered by *parsed configuration* and *incoming requests*, asks the *kernel* to act **under its own identity**. An attacker who can influence the steering may not need that identity themselves.

### Side-by-Side Discrimination Table

| Confusable pair | A answers | B answers | Failure if you mix them up |
| --- | --- | --- | --- |
| **Program** vs **process** | What instructions are stored? | What is running now, and as whom? | You inspect the file and assume you know the running UID or whether it is running at all. |
| **System call** vs **API request** | What is a process asking the kernel? | What is a client asking a server? | You think the kernel's file check also decides whether the remote caller was allowed. |
| **Authentication** vs **authorization** | Who is asking? | May they do this to that resource? | Every logged-in user can do everything. |
| **Mode bits** vs **read-only mount** | Which identities may access this object? | Are changes allowed through this path? | You expect UID 0 to be stopped by mode bits, or expect `ro` to protect another `rw` path to the same data. |
| **Selecting a class** vs **adding classes** | Which one class applies (correct) | What all the bits grant together (wrong) | You predict access the kernel will refuse, or miss that "other" is more generous. |
| **IP address** vs **port** | Where on the network? | Which listener there? | You restrict or test the wrong thing. |
| **Loopback listener** vs **protected service** | Which direct connections are accepted? | Who can cause an operation to happen? | A relaying server carries an outsider's request inside. |
| **"It loads"** vs **"it means what I intended"** | Is the syntax valid? | Is each value under the right parent? | A safety setting sits in the wrong place and may be silently ignored. |
| **Config line** vs **probe** | What was intended? | What actually happens for this identity and target? | You report a control as working without seeing it work. |

### Interleaved Practice Set

> [!question] Problem 1: The setting that was "definitely there"  
> A hypothetical deploy tool reads this file. It mounts each volume read-write unless that volume has `read_only: true`, and it ignores keys it does not recognize.
>
> 
>
```yaml
service:
  name: reports
  user: 0
  volumes:
    - source: /data/reports
      target: /srv/reports
    - source: /data/templates
      target: /srv/templates
      read_only: true
```
>
> The author says: "Reports are read-only, and `q3.txt` is mode `0444`, so the service cannot change it." The file is `/srv/reports/q3.txt`. Is the author right? What would you check?

> [!check]- Answer & Why  
> **No, on both counts.**
>
> - `read_only: true` belongs to the **second** list item only. The dash before `source: /data/templates` started a new item. `/srv/reports` is mounted read-write.
> - The service runs as **UID 0**, so the `0444` mode bits do not stop it from writing.
> - The write to `q3.txt` therefore succeeds, assuming nothing else restricts it.
>
> **Check the effect:** read the service process's mount table (`/proc/PID/mounts`) and look for `ro` or `rw` on `/srv/reports`.
>
> **Fix:** add `read_only: true` under the first item. Even then, a process that can reach the same data through a writable `/data/reports` could still change it.

> [!question] Problem 2: More bits, less access
>
> 
>
```
-r--rw-rw- 1 1002 50 120 Dec 20 10:00 notes.txt
```
>
> Process A has UID 1002 and GIDs 1002, 50. Process B has UID 1003 and GID 1003. Assume the mount is read-write and the directories on the path can be traversed.
>
> 1. Can A open the file for writing? Can B?
> 2. Does this mode reliably stop A from ever changing the file?
> 3. Write a mode that lets only the owner (and root) write, while everyone can read.

> [!check]- Answer & Why
>
> 1. **A: no. B: yes.** A's UID matches the owner, so only `r--` applies. A's membership in group 50 is not consulted. A's system call to open the file is refused, and A learns this from the error. B is neither owner nor in group 50, so it gets "other": `rw-`.
> 2. **No.** A owns the file, so it can `chmod u+w notes.txt` and then write.
> 3. `chmod 644 notes.txt`, which gives owner `rw-`, group `r--`, other `r--`. This does not take back write access from a process that had **already** opened the file for writing.

> [!question] Problem 3: "It only listens locally"
>
> - A public web server listens on `0.0.0.0:443`, runs as UID 1005, and has a "preview this link" feature. It fetches any URL the user supplies and shows the response.
> - A report service listens on `127.0.0.1:9000`, runs as UID 0, and answers `GET /reports/all` without asking who is calling.
> - The report files are owned by root with mode `0600`.
>
> An outsider submits `http://127.0.0.1:9000/reports/all`. What happens, and why do neither the loopback address nor the file mode help? Propose a fix and a probe.

> [!check]- Answer & Why  
> **The outsider receives the reports.**
>
> - **From where:** the web server process, on the same machine.
> - **To which listener:** `127.0.0.1:9000`.
> - **To do what:** read all reports.
> - **Who caused it:** the outsider.
>
> Loopback stops **direct** outside connections, but this one is relayed. File mode `0600` does not help because the process reading the files is the report service, running as UID 0.
>
> **Fixes (stronger together):**
>
> - Restrict what the preview feature may fetch, including internal addresses.
> - Make the report service authenticate and authorize each request. The web server must not automatically attach a credential to user-chosen URLs.
> - Run the report service as a dedicated non-root user that can read only the reports.
>
> **Probe:** submit the same URL through the public preview feature, using test data, and confirm that no report content comes back. Connecting to port 9000 from outside would not test the relay.

> [!question] Problem 4: Two harmless-looking permissions  
> A helper bot holds a bearer token that allows exactly two actions: **edit files in the code repository** and **start a build**. A build runner executes the commands listed in `build.yaml` from that repository, and gives every build a **deploy credential**. Today the bot's token appeared in a log that many people can read. The token expires in 90 days.
>
> Why is this worse than "someone can edit some files"? What do you do?

> [!check]- Answer & Why  
> **The attack path:**
>
> 1. Copy the bearer token. Whoever holds it is treated as the bot.
> 2. Edit `build.yaml` so the build sends the deploy credential elsewhere or misuses it.
> 3. Start a build. The runner executes the attacker's commands.
>
> Neither permission mentions deployment, but **together they reach deploy power**, assuming nothing reviews or blocks the change.
>
> **Act now:**
>
> - Revoke the token. Do not wait 90 days.
> - Check what was edited and built while it was exposed.
> - If misuse is possible, replace the deploy credential too and review deployments.
>
> **Prevent:** give unreviewed changes no deploy credential, give the bot only the actions it needs, and use shorter token lifetimes.
>
> Revoking the bot's token does **not** undo earlier edits or recall a copied deploy credential.

### Novel Transfer Challenge

> [!question] The nightly plugin updater  
> **Assumed foothold:** an attacker controls a web app process with UID 1005 and GIDs 1005 and 60.
>
> **The system:**
>
> 
>
```
-rw-rw-r-- 1 0 60 140 Dec 1 09:00 /etc/updater/config.json
```
>
> 
>
```json
{
  "source": { "url": "https://updates.example.internal/plugins" },
  "destination": "/var/lib/plugins"
}
```
>
> - An updater runs hourly as UID 0. It downloads from `source.url` into `destination` and does **not** verify what it downloads.
> - `/var/lib/plugins` is writable only by root, on a read-write mount.
> - The same data is also mounted **read-only** at `/opt/app/plugins`.
> - A billing service (UID 1010) holds a bearer token for a payment API. It automatically loads plugins from `/opt/app/plugins`.
>
> A teammate says: "The web app can't touch plugins. The folder is root-only, and billing mounts it read-only."
>
> 1. Trace an attack path from the foothold to harm, or explain why none exists.
> 2. Name one change that cuts the path, and say what it does not undo.
> 3. Write a testable invariant and its probe.

> [!check]- Answer & Why  
> **1. A path exists.**
>
| Step | Why its precondition is met |
| --- | --- |
| Web app edits `config.json` | It is not the owner but is in group 60, so it gets `rw-`. |
| It points `source.url` at an attacker's server | Assume the updater can reach that server. |
| Updater downloads the attacker's plugin | It acts on the parsed config and verifies nothing. |
| Updater writes to `/var/lib/plugins` | It is UID 0 and this mount is `rw`. |
| Billing loads the plugin | The same data appears at `/opt/app/plugins`. |
| Attacker's code uses the payment token | It runs inside the billing process, as UID 1010. |
>
> The teammate's two facts are true but do not protect the system. The web app never writes the plugin itself; it **steers a privileged process** into doing so. The `ro` mount blocks changes through that path, not loading, and not writes through the `rw` path.
>
> **2. Cut the first step:** `chmod 644 /etc/updater/config.json`. Confirm that no one who needs to edit it relied on group write.
>
> This does **not** restore an already-altered URL, remove downloaded plugins, stop code already running, take back a file already open for writing, or invalidate a copied token. If compromise is possible: restore the config, remove the plugins, restart billing from a clean state, and revoke and replace the token.
>
> Verifying downloads against something the web app cannot change would add a second, independent barrier.
>
> **3. Invariant:** "A process with UID 1005 and GIDs 1005, 60 cannot change `/etc/updater/config.json`."
>
> **Probe:** from a shell with exactly those IDs, run:
>
> 
>
```
: >> /etc/updater/config.json
```
>
> This tries to open the file for appending but writes nothing. Expect `Permission denied`. Also confirm that the updater can still read its config.
>
> **What a pass does not show:** that nobody else can edit the config, that the file cannot be replaced through its parent directory, or that the update server itself is trustworthy.
