## A Container Is a Process

### Advance Organizer

You already know that a **process** is a running program with a process ID (PID), and that `/proc` shows you the kernel's live records about each one.

- **Processes and exit status refresher:** processes form a parent/child tree, `SIGKILL` (signal 9) ends a process immediately, and the parent learns how it ended.
- **File descriptors and `/proc` refresher:** descriptors 0, 1 and 2 are a process's input, output and error channels, and `/proc/<PID>/fd` shows where each one leads.

**The problem.** You want several services on one Linux machine. Each needs its own files and library versions, and should not trip over the others. Giving each one a whole separate computer, even a simulated one, is heavy. Containers are a lighter answer.

**Where this fits.** This unit establishes what a container *is*. Next, you will create one of its restricted views yourself, using the machine's hostname.

Four words you need first:

| Term | Plain meaning |
| --- | --- |
| **Host** | The Linux system on which containers run. Here, your lab VM. |
| **Image** | A downloadable package of files (programs and libraries) plus some startup settings. |
| **Docker** | A tool that starts containers from images. |
| **Daemon** | A background service that waits for requests. |

**Lab setup.** This unit assumes an Ubuntu 24.04 lab VM with Docker Engine (not Docker Desktop). Take a snapshot first, then run:

```bash
sudo apt update && sudo apt install -y docker.io
sudo docker pull alpine:3     # downloads a small prebuilt Linux image called Alpine
```

### Entry Prediction

> [!question] Commit before you run anything  
> On your Ubuntu VM you will start `sleep 3600` inside an Alpine container. Write down your answers.
>
> 1. Will `ps` on the Ubuntu host list that `sleep` process?
> 2. `uname -r` prints the running kernel's version. Inside the container, will it show an Alpine kernel or Ubuntu's kernel?
> 3. Inside the container, will `sleep` have the same PID that the host sees?

> [!check]- Answer & Why
>
> 1. **Yes.** It is an ordinary process on the host.
> 2. **Ubuntu's.** The Alpine image supplies files, and no second kernel is started.
> 3. **No.** It will typically be 1 inside and some larger number on the host. It is one process, numbered differently depending on who asks.
>
> If you guessed otherwise, you were probably picturing a small separate computer. The trace below tests that picture.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: a worked trace

Your PIDs, IDs and version numbers will differ from the sample output.

**Step 1: start the container.**

```bash
sudo docker run -d --name demo alpine:3 sleep 3600
```

`-d` runs it in the background, `--name demo` gives it a label, `alpine:3` is the image, and `sleep 3600` is the program to run. Docker prints a long ID.

**Step 2: ask Docker for the host PID.**

```bash
PID=$(sudo docker inspect --format '{{.State.Pid}}' demo)
echo "$PID"        # 4821
```

Docker records which host process it started for each container, and `inspect` reads that record.

**Step 3: look from the host.**

```bash
ps -o pid,ppid,user,args -p "$PID"
#     PID    PPID USER     COMMAND
#    4821    4799 root     sleep 3600
ps -o pid,comm -p 4799      # use your PPID here
#     PID COMMAND
#    4799 containerd-shim
```

It is a normal process with a normal parent. The parent is not your shell, because the `docker` command you typed only *sends a request* to a daemon. A small helper, `containerd-shim`, stays behind as the parent.

**Step 4: look from inside.**

```bash
sudo docker exec demo ps -o pid,ppid,user,args
# PID   PPID  USER     COMMAND
#     1     0 root     sleep 3600
#     7     0 root     ps -o pid,ppid,user,args
```

`docker exec` starts an *additional* process with the same views as the container. From here, `sleep` is PID 1. Its PPID shows as 0 because its parent exists but is outside what this view can see. Your host shell and every other host process are missing from the list.

**Step 5: compare the kernels.**

```bash
uname -r                          # 6.8.0-90-generic
sudo docker exec demo uname -r    # 6.8.0-90-generic
```

They match because both questions are answered by the same running kernel.

**Step 6: compare other views.** Run each command on the host, then again with `sudo docker exec demo` in front.

| Command | On the host (sample) | Inside `demo` (sample) |
| --- | --- | --- |
| `hostname` | `labvm` | `3f9c2a7b1d4e` |
| `grep PRETTY_NAME /etc/os-release` | Ubuntu 24.04 | Alpine Linux |
| `ip addr` | `lo`, `enp0s3`, others | `lo`, `eth0` |

#### Representational: one kernel, two views

```mermaid
flowchart TB
  CLI["docker command in your shell"] -. "request" .-> D["Docker daemons"]
  D -. "set up and start" .-> SHIM
  subgraph K["Lab VM: ONE Linux kernel. The host view includes every process here"]
    SHIM["containerd-shim, host PID 4799"]
    subgraph C["What the demo container can see"]
      S["sleep 3600: host PID 4821, inside PID 1"]
    end
    SHIM -->|"parent of"| S
  end
```

The inner box limits what `sleep` can **see**. It does not put a second kernel underneath `sleep`.

#### Abstract: the rule

A **namespace** is a kernel feature that gives a group of processes its own scoped view of one kind of thing, such as the process list, the hostname, the files, or the network interfaces. Ordinary host processes use the host's default views.

> **A running container is one or more ordinary host processes, started with their own namespaces, all using the host's kernel.**

| Shared with the host | Seen differently inside (in this lab) |
| --- | --- |
| The kernel | The process list and PID numbers |
| The CPU cores and physical memory | The hostname |
| The system clock | The files |
|  | The network interfaces |

#### Faded Example: you fill in the commands

Start a second container that prints a line every 5 seconds:

```bash
sudo docker run -d --name ticker alpine:3 sh -c 'while true; do echo tick; sleep 5; done'
```

> [!question] Complete the trace
>
> 1. Get the host PID of the container's first process: `PID=$(________)`
> 2. List **all** of this container's processes with their host PIDs: `sudo docker ____ ticker`
> 3. List them as the container sees them.
> 4. How many processes make up this container, not counting your inspection command? Run step 2 again after 10 seconds. What changed?

> [!check]- Answer & Why
>
> 1. `PID=$(sudo docker inspect --format '{{.State.Pid}}' ticker)`
> 2. `sudo docker top ticker`
> 3. `sudo docker exec ticker ps -o pid,ppid,user,args`
> 4. **Two:** the `sh` loop and its current `sleep 5`. The `sh` PID stays the same, while the `sleep` PID changes because each pass of the loop creates a new child.
>
> **Why the children are inside too:** a child process starts with its parent's namespaces. So a container is a family of processes sharing the same views, and it need not be only one.

### First-Principles Mechanism & Misconceptions

#### Why the same process gets different answers

A program cannot look at the machine's process list or hostname directly. It asks the kernel through a **system call** (a program's request to the kernel). The kernel knows which namespaces the asking process belongs to, and answers from that view. So one process can be 4821 to you and 1 to itself.

To start a container, Docker's daemons hand the job to a low-level launcher (`runc`, by default). It asks the kernel to set up the views, starts your program in them, and exits. The Linux kernel has no single object called a "container". It is a combination of kernel features applied to processes.

#### Why Alpine files work on an Ubuntu kernel

The image holds user-space files, not a kernel that gets booted. Alpine's programs make system calls to whatever Linux kernel is running. Linux works hard to keep those calls compatible, so this usually works. It can fail if a program needs a kernel feature the host lacks, or was built for a different processor type.

#### Misconception 1: "A container is a small virtual machine with its own kernel"

A **virtual machine (VM)** is software that imitates a computer. It boots its **own** kernel on that imitated hardware.

> [!question] Predict, then test  
> You send `SIGKILL` from the **host** to `sleep`:
>
> 
>
```bash
PID=$(sudo docker inspect --format '{{.State.Pid}}' demo)
sudo kill -KILL "$PID"
sudo docker ps -a --filter name=demo
```
>
> What status will `demo` show? What would you expect if `sleep` were hidden inside a separate computer?

> [!check]- Answer & Why  
> The status is **`Exited (137)`**, where $137 = 128 + 9$, and 9 is `SIGKILL`.
>
> The host's kernel manages this process directly, so your `kill` reaches it. The container was running that program, so when the program ended, the container stopped. With a VM, the host would not have a PID for a `sleep` running inside the guest.
>
> Use `-KILL` as written. A plain `SIGTERM` behaves differently for a container's first process, and a later unit explains why.

**Refute.** The host listed the process, signalled it, and reported the same kernel version as the container. A matching version alone would not prove sharing, since two separate kernels can have the same version. Seeing and signalling the process from the host is the stronger evidence.

**Repair.** Replace "small computer" with "**process with a restricted view**".

|  | Container (this lab) | Virtual machine |
| --- | --- | --- |
| Kernel | The host's | Its own |
| Starting one means | Starting processes | Booting a kernel, then processes |
| Host `ps` shows | Each process inside | Typically the VM program, not the processes inside |
| Kernel crash | Takes down host and all containers | A guest kernel crash normally stays in that VM |

#### Misconception 2: "Two different PIDs means two copies of the process"

There is one `sleep`, using one set of memory, scheduled once. PID 1 and PID 4821 are two names for it in two views. That is why ending 4821 ended "PID 1".

#### Boundary conditions

- **Docker Desktop** (on macOS, Windows or Linux) runs containers inside a hidden Linux VM. They share *that VM's* kernel, so your desktop's own process list will not show them this way.
- **Sandboxed runtimes** change the kernel story. Kata Containers places containers inside lightweight VMs. gVisor puts its own kernel-like program between the container and the host kernel.
- **A view is not a limit.** Namespaces control what a process sees, not how much CPU or memory it uses. A container without limits competes like any process and can be picked by the OOM killer. Limits come from **cgroups**, later in this chapter.
- **A view is not a perfect wall.** In this default setup, `sleep` ran as root (UID 0) on the host too. Docker adds further restrictions, but the shared kernel enforces them, so a serious kernel flaw can cross the boundary.

### Contrasting Cases

| Case | In host `ps`? | Own kernel? | Own views? | Verdict |
| --- | --- | --- | --- | --- |
| `sleep 3600 &` typed in your shell | Yes | No | No, uses the host's | **Not** a container |
| `demo` (`sleep` in Alpine) | Yes | No | Yes | Container with one process |
| `ticker` (`sh` plus `sleep`) | Yes, both | No | Yes, shared by both | Container with two processes |
| Your lab VM, seen from your physical computer | Only as a VM program | Yes | It is a whole separate system | **Not** a container |

The first two rows run the same program. What differs is the views it was started with, and here the files it came from.

### Exit Check (Unassisted Production)

Answer each one before opening its key.

> [!question] 1. Mechanism recall  
> Without notes, explain in three sentences or fewer why a process can be PID 1 inside a container and PID 4821 on the host, while `uname -r` matches in both places.

> [!check]- Answer & Why  
> There is one process, managed by one host kernel. Its namespace gives it a scoped process list with its own numbering, so the answer depends on which view is asking. `uname -r` matches because no second kernel was booted.
>
> A complete answer names **one process**, **scoped view** and **shared kernel**.

> [!question] 2. Discrimination  
> Classify each case as container, VM, ordinary process, or not enough evidence.
>
> - (a) The host `ps` shows `nginx` as PID 900. From its own surroundings it sees itself as PID 1 with a different hostname.
> - (b) The host shows one `qemu-system-x86_64` process. Inside it, `uname -r` differs from the host's.
> - (c) All you know is that `uname -r` matches inside and outside.

> [!check]- Answer & Why
>
> - (a) **Container** (in Linux terms, a process with its own namespaces). The host sees it directly, yet it has its own scoped views.
> - (b) **VM.** A different kernel is running, and the host sees the program imitating the machine.
> - (c) **Not enough evidence.** Containers and ordinary processes share the host kernel, and a VM can happen to run the same version.

> [!question] 3. Novel transfer  
> Run this, then act without using `docker inspect`:
>
> 
>
```bash
sudo docker run -d --name burner alpine:3 sh -c 'while :; do :; done'
```
>
> Find the busy process with a host tool, confirm that it belongs to `burner`, and say what it does to other programs on the VM.

> [!check]- Answer & Why
>
> 
>
```bash
ps -eo pid,ppid,user,pcpu,args --sort=-pcpu | head -n 5
sudo docker top burner     # the host PID should match
```
>
> The loop uses close to one full CPU core. The host kernel time-slices it alongside everything else, so other work can slow down, especially on a one-core VM. A scoped view hides processes from the container, but does not restrict its CPU use.

> [!question] 4. Novel transfer  
> A teammate wants to reproduce a bug in an **old Linux kernel**. Their plan is to run an old distribution's image on your Ubuntu 24.04 host. Will it work?

> [!check]- Answer & Why  
> **No.** The image gives them the old distribution's files, but the programs still run on your Ubuntu kernel. To test an old kernel they need to boot it, for example in a VM.

> [!question] 5. Spiral link: descriptors and `/proc`  
> For `ticker`, predict where descriptor 1 of the `sh` process leads. Then check it from the host, and explain how `sudo docker logs ticker` can show the ticks.
>
> 
>
```bash
PID=$(sudo docker inspect --format '{{.State.Pid}}' ticker)
sudo ls -l /proc/$PID/fd
```

> [!check]- Answer & Why  
> Descriptor 1 leads to a **pipe** (`pipe:[...]`). `echo` writes into it, Docker's helper processes read the other end and save the output, and `docker logs` prints the saved copy.
>
> The host's `/proc` works on this process just as on any other, because it *is* an ordinary process with a scoped view.

Clean up when you finish:

```bash
sudo docker rm -f demo ticker burner
```

### Retention Anchors

**Primitives**

- **Container:** one or more host processes with their own namespaces.
- **Namespace:** a scoped view of one kind of thing.
- **VM:** an imitated computer that boots its own kernel.

**Causal edges**

- One shared kernel → host `ps` sees container processes, and `uname -r` matches.
- Scoped views → different PIDs, hostname, files and network interfaces.
- Child inherits its parent's namespaces → a container can hold a family of processes.
- First process ends → the container stops.

**Refuted**

- ~~A container is a small VM with its own kernel.~~ It is processes on the host's kernel.
- ~~Two PIDs mean two processes.~~ It is one process seen from two views.
- ~~Isolation of view also limits resources.~~ Limits are a separate mechanism.
