## One Process, Two Views

**Refreshers**

- **Processes, the kernel and system calls:** a process is a running program with a process ID (PID), and it asks the kernel for services such as opening a file through system calls.
- **Filesystem tree and mounts:** files are reached by paths starting at `/`, and the mount table records which storage appears at which directory.

**Setup for this unit:** all examples assume a Linux server (the **host**) running Docker, a widely used tool for running containers, with default settings.

### Advance Organizer

This course follows three routes an attacker can take through a cloud deployment.

| Area | Question it asks |
| --- | --- |
| **Container isolation** (you are here) | Can code in a container reach the machine underneath? |
| Cloud permissions | What can a stolen identity reach, directly or in several steps? |
| Build pipelines | Can someone change what gets built and shipped? |

Every container-breakout analysis starts from one fact: **what a container actually is**. If you picture the wrong object, you will look for the wrong boundary.

> [!question] Entry Prediction  
> An **Ubuntu** server runs a container made from an **Alpine** package of files. Ubuntu and Alpine are two Linux distributions, meaning different collections of programs built to run on the Linux kernel. The container runs `sleep 3600`, which waits for an hour.
>
> Commit to an answer for each:
>
> 1. If you list processes on the Ubuntu server, does the `sleep` appear?
> 2. The command `uname -r` asks the kernel for its version. Run inside the container, does it report an Alpine kernel or the server's kernel?

> [!check]- Answer & Why
>
> 1. **Yes.** It is an ordinary process on the server.
> 2. **The server's kernel.** The container has Alpine's *files*, but no Alpine kernel was started. The only kernel available to answer is the server's.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: look from both sides

Start a container named `web`, then add a second process to it. `-d` means "run in the background", and `docker exec` runs an extra command in a running container.

```bash
# on the host
$ docker run -d --name web alpine:3.22 sleep 3600
$ docker exec -d web sleep 500
```

**View from inside:**

```bash
$ docker exec web ps -o pid,user,args
PID   USER     COMMAND
    1 root     sleep 3600
    7 root     sleep 500
   13 root     ps -o pid,user,args     # the listing command itself
```

**View from the host.** `PPID` is the parent's PID, meaning the process that started or now looks after this one. Unrelated lines are omitted.

```bash
$ ps -eo pid,ppid,uid,args
    PID    PPID   UID COMMAND
    812       1     0 sshd: /usr/sbin/sshd -D
    901       1     0 /usr/bin/containerd
    955       1     0 /usr/bin/dockerd ...
  48190       1     0 /usr/bin/containerd-shim-runc-v2 ... -id 3f9c2a...
  48213   48190     0 sleep 3600
  48377   48190     0 sleep 500
```

A **shim** is a small helper process that stays beside a container to watch over it.

#### Representational: match the rows

| Inside `web` | On the host | Same | Different |
| --- | --- | --- | --- |
| 1 `sleep 3600` | 48213 `sleep 3600` | command, user number 0 | PID number |
| 7 `sleep 500` | 48377 `sleep 500` | command, user number 0 | PID number |
| not listed | `sshd`, `dockerd`, shim |  | visible only from the host |

The PID numbers differ, so **never match by PID number alone**. A later unit explains why they differ.

```mermaid
flowchart TB
    subgraph H["Host view: all processes"]
        S["812 sshd"]
        D["955 dockerd"]
        M["48190 containerd-shim"]
        subgraph C["Container web view: only its own"]
            A["host 48213 = inside 1<br/>sleep 3600"]
            B["host 48377 = inside 7<br/>sleep 500"]
        end
    end
    H -->|system calls| K["One Linux kernel: 6.8.0-45-generic"]
```

#### A test that could prove this wrong

If the inside and host rows are really **one** process, ending it from the host must remove it from inside. If they were two copies, the inside one would survive. The command `kill` asks the kernel to end a process.

```bash
$ sudo kill 48377                      # on the host, as root
$ docker exec web ps -o pid,user,args
PID   USER     COMMAND
    1 root     sleep 3600
   19 root     ps -o pid,user,args     # "sleep 500" is gone
```

#### Abstract: the invariant

> **A process in a container is a process on the host, handled by the host's kernel. By default the container is shown only its own processes, while a host administrator can see them along with everything else.**

Three terms make this precise:

| Term | What it is | Has a PID? |
| --- | --- | --- |
| **Image** | A stored package of files plus default settings, such as which command to run | No |
| **Container runtime** | The software that takes an image and a run request and has the kernel start processes | Its long-running parts do |
| **Running container** | One or more host processes started from an image, plus their settings and private scratch space for file changes | Each process does |

#### Worked example: find a container's process on the host

**Task:** inside container `api` you see `8 appuser python3 worker.py`. Find it on the host.

**Step 1: record what should survive the change of view.**

```bash
$ docker exec api id -u appuser
1000
```

*Why:* the command line and the numeric user ID match across the two views here. A user *name* is looked up in a file, and the host's file may give number 1000 a different name.

**Step 2: ask the runtime.** `docker top` lists a container's processes using **host** PIDs.

```bash
$ docker top api        # only the worker line shown
UID    PID     PPID    C   STIME   TTY   TIME       CMD
1000   61002   60977   0   09:14   ?     00:00:02   python3 worker.py
```

*Why:* the runtime arranged for this process to start, so it knows which host processes belong to `api`. Searching by command alone could hit a lookalike.

**Step 3: confirm directly with the kernel's `/proc` view.** The `cmdline` file separates words with invisible zero bytes, so `tr` turns them into spaces.

```bash
$ tr '\0' ' ' < /proc/61002/cmdline
python3 worker.py
$ grep Uid /proc/61002/status
Uid:    1000    1000    1000    1000
```

*Why:* this checks the runtime's report against a second source.

**Conclusion:** inside PID 8 is host PID 61002.

### First-Principles Mechanism & Misconceptions

#### Why it must be a process

The kernel is what creates processes, schedules them and answers their system calls. A standard container brings no second kernel. Whatever runs "in the container" therefore has to be a process that the host's kernel created and manages.

What makes it a container is how it is **set up**. When the process is started, the kernel is asked to show it a narrower picture of the system and to apply limits. Later units show how to inspect each part of that setup.

```mermaid
flowchart LR
    I["Image on disk"] --> R["Container runtime"]
    Q["Run request"] --> R
    R -->|system calls to set up and start| K["Host kernel"]
    K -->|creates| P["Host process"]
    P -->|its own system calls go to| K
```

The runtime is often a chain of programs. In this example `dockerd` passes the request to `containerd`, which uses a shim and a tool called `runc`. `runc` makes the final setup calls and exits. The runtime **does not relay the application's system calls**: once running, the process calls the kernel directly.

#### Misconception 1: "A container is a small virtual machine that boots its own operating system"

A virtual machine is a simulated computer that starts up its own operating system. People carry that picture over to containers.

> [!question] Predict, then test  
> A colleague says: "This container runs Alpine, so a flaw in the Ubuntu server's kernel can't be reached from inside it." Which two commands, run inside `web`, would test the reasoning, and what will they show?

> [!check]- Answer & Why
>
> 
>
```bash
$ docker exec web grep '^NAME' /etc/os-release
NAME="Alpine Linux"
$ docker exec web uname -r
6.8.0-45-generic
```
>
> The first reads a **file** that came from the image. The second asks the **kernel**, which is the server's Ubuntu kernel. The colleague is wrong: system calls from this container are handled by that kernel.
>
> **Repair:** "Alpine container" means "a process using Alpine's files". Nothing boots, and a container does not give you a separate kernel as a protective wall.

#### Misconception 2: "The image and the running container are the same thing"

> [!question] Predict, then test  
> You start `web2` from the same image as `web`. You then run this:
>
> 
>
```bash
$ docker exec web sh -c 'echo hello > /tmp/note'
```
>
> Will `web2` have `/tmp/note`? Will a new container started from the image tomorrow have it?

> [!check]- Answer & Why  
> **No to both.** The write went into `web`'s private scratch space. The image was not changed.
>
> **Repair:** one image can produce many containers, and each has its own processes and file changes. The reverse also matters for security: rebuilding an image with a fix **does not change containers already running** from the old one. They must be replaced.

This also limits what image scanning tells you. A scanner may report CVEs (public ID numbers for known software flaws) in an image. That report describes the packaged files. It does not show what a running container has changed since it started, and it does not show that the image was built from the intended source by an untampered process.

#### Where the simple model needs care

- **macOS and Windows desktops:** Docker Desktop runs Linux containers inside a Linux system it manages in the background. "Host" then means that system, so your laptop's own process list will not show the `sleep`.
- **Sandboxed runtimes:** some, such as gVisor and Kata Containers, deliberately add a layer between the application and the host kernel. Check which runtime is in use before applying this model.
- **Settings:** configuration can change what a container is shown, and some setups translate user numbers between inside and outside. Later units cover both.
- **Stopped containers:** the runtime can keep a stopped container's record and file changes, but it has no running process.

### Contrasting Cases

| Case | Image involved? | What the host process list shows | Lesson |
| --- | --- | --- | --- |
| `web` and `web2`, both running `sleep 3600` | One, shared | Two separate `sleep` processes | Same command does not identify the container, so use `docker top <name>` |
| `sleep 3600` typed into a host shell | No | One `sleep` process | **Not a container**, although the command line is identical |
| Image listed by `docker image ls`, never run | Yes | Nothing for it | **Not a container**: stored files do not execute |

#### The same idea in Kubernetes

**Kubernetes** is a system that runs containers across many machines, each called a **node**. A **Pod** is a group of one or more containers placed together on one node. Its **PodSpec** is the part of a text file that says what to run. Here the indented text format is called YAML.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: shop
spec:                      # the PodSpec
  containers:
    - name: cache
      image: redis:7
    - name: ticker
      image: alpine:3.22
      command: ["sleep", "900"]
```

On the chosen node, an agent called the **kubelet** asks a container runtime to run these. A root user on the node will find a `redis-server` process and a `sleep 900` process. The vocabulary changed, but the object did not.

#### Faded example: your turn

> [!question] Complete steps 2 and 3  
> Container `cache` was started with `docker run -d --name cache redis:7`.
>
> **Step 1 (done for you).** Record the inside fingerprint: the command is `redis-server *:6379`, and the user number is 999.
>
> 
>
```bash
$ docker exec cache grep Uid /proc/1/status
Uid:    999     999     999     999
```
>
> The host shows two similar processes:
>
> 
>
```bash
$ ps -eo pid,ppid,uid,args        # only redis lines shown
   1440       1   112 /usr/bin/redis-server 127.0.0.1:6379
  52810   52788   999 redis-server *:6379
```
>
> **Step 2.** Which command gets the runtime's answer?
>
> **Step 3.** Which host PID matches, how would you confirm it, and can `cache` see the other one?

> [!check]- Answer & Why  
> **Step 2:** `docker top cache`, because the runtime knows which host processes belong to that container.
>
> **Step 3:** **52810**. The command and user number match, and `docker top cache` should list it. Confirm with `grep Uid /proc/52810/status` and by reading `/proc/52810/cmdline`.
>
> PID 1440 has a different command line and user number. Its parent is the host's PID 1 and not a shim, which suggests the host started its own Redis service. With default settings, `cache` is not shown that process.

### Exit Check (Unassisted Production)

Answer each before opening it.

> [!question] 1. Mechanism recall  
> Explain how a file package on disk becomes a line in the host's process list. Name each actor.

> [!check]- Answer & Why  
> A run request names an **image**. The **container runtime** prepares the files and settings, then makes system calls. The **host kernel** creates a process with that setup. It appears on the host because it is one of that kernel's processes. An answer that includes "the container boots" is wrong, because no boot occurs.

> [!question] 2. Discrimination  
> Which of these are processes on the host, and which belong to the container `web`?  
> (a) the `alpine:3.22` image, (b) `web`'s `sleep 3600`, (c) `web`'s shim, (d) a stopped container.

> [!check]- Answer & Why
>
> - **(a)** is not a process. It is stored files and settings.
> - **(b)** is a host process **and** belongs to the container.
> - **(c)** is a host process that looks after the container from outside. It is not in the container's process list.
> - **(d)** has no process. Only its record and file changes remain.

> [!question] 3. Novel transfer  
> This Pod runs on a node with a standard runtime and default settings. The image runs as root unless told otherwise. `env` sets an **environment variable**, a named value handed to a process when it starts.
>
> 
>
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: report
spec:
  containers:
    - name: generator
      image: python:3.12-alpine
      command: ["python3", "-m", "http.server", "8000"]
      env:
        - name: DB_PASSWORD
          value: "demo-only-value"
```
>
> An attacker has root on the node. Predict: (a) what they see in the process list and under which user number, (b) whether they can get the password without entering the container, and (c) whether the container is shown the kubelet process. Give one check for (b) that could fail.

> [!check]- Answer & Why  
> **(a)** An ordinary `python3 -m http.server 8000` process with user number **0**. "Inside a container" does not turn UID 0 into an ordinary user on the host. Other restrictions may apply to it, but the numeric identity is root.
>
> **(b)** **Yes.** Host root can read the process's `/proc` entries, including its environment.
>
> **(c)** **No**, with default settings. The host can look at the container's process, while the container is not shown the node's other processes.
>
> **Check:** after finding the host PID, run the following as root. The claim fails if nothing matching appears.
>
> 
>
```bash
tr '\0' '\n' < /proc/<pid>/environ | grep '^DB_PASSWORD='
```
>
> **Security consequence:** control of a node exposes the workloads running on it. A container does not hide its secrets from the machine that runs it.

> [!question] 4. Spiral link: system calls  
> The Python process above opens a file. Who receives the request, and what part does the runtime play at that moment?

> [!check]- Answer & Why  
> The process makes a system call **directly to the node's kernel**, just as any process does. The kernel applies the setup attached to that process when deciding what it can find and access. The runtime arranged that setup earlier and does not pass the call along.

### Retention Anchors

**Primitives**

- **Image:** stored files and default settings. It does not execute.
- **Runtime:** turns an image and a request into a set-up process.
- **Container:** host process or processes with a restricted view, plus their settings and file changes.

**Causal edges**

- Image + request → runtime → system calls → kernel creates a host process.
- One kernel → `uname -r` matches inside and outside (standard runtime).
- Same process → ending it from the host removes it from the container.

**Refuted**

- ~~"It boots its own operating system."~~ It uses the image's files and the host's kernel.
- ~~"Image and container are one thing."~~ One image can yield many containers, and rebuilding it does not update running ones.

**Matching routine:** fingerprint (command and user number) → ask the runtime for host PIDs → confirm in `/proc`.

**Next:** how to read the kernel's identifiers that show which view a process has been given.
