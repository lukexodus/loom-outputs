## Reconciliation: Write a Tiny Control Loop

### Advance Organizer

**Where you are:** Chapter 3, Kubernetes Core, Unit 35 of 81. Chapter 2 showed how to build and run a container. This unit is about *keeping* containers running when nobody is watching.

**Two refreshers:**

- **What `docker run` does (ch02.it04):** `docker run -d` asks the engine to create and start a container from an image, once, in the background.
- **Shell scripts (ch00.it05):** a script is a file of commands, and it can make decisions from variables and exit statuses, and repeat with loops.

**The problem:** you start three containers, and at 3 a.m. one dies. `docker run` has already finished its job, and nothing in those three commands remembers that you wanted three. In this unit you write the missing piece in shell.

> [!question] Entry Prediction  
> Commit to both answers before reading on.
>
> 1. On a fresh machine, you save a file that says "3 containers". You run no script. How many containers exist a minute later?
> 2. A script restarts any missing container. Your program has a bug that makes it exit at once. What do you see after ten minutes?

> [!check]- Answer & Why
>
> 1. **Zero.** A file is stored text. Something has to be running that reads it and acts.
> 2. **Containers still being started and still dying.** Starting a fresh copy runs the same program with the same bug.

---

### Concrete-to-Abstract Model

#### Commands versus a declaration

| Style | What you write | After a crash |
| --- | --- | --- |
| **Imperative** (give orders) | "Start a container." three times | The order was already carried out, so nothing happens |
| **Declarative** (state the goal) | "3 containers should be running." | The statement is now false, so a program can notice and fix it |

The written goal is the **declared desired state**. What is really running is the **observed state**. Making the second match the first is **reconciliation**.

Our declaration is one line in a file named `desired.txt`, holding a count, an image, and a command:

```text
3 alpine:3.22 sleep 86400
```

`sleep 86400` stands in for a server: it stays running for one day.

#### The loop

```mermaid
flowchart TD
    You["You edit desired.txt"] --> D["Declared: want = 3"]
    World["Containers on the machine"] --> O["Observe: have = running count"]
    D --> C{"Compare want with have"}
    O --> C
    C -->|"have < want"| S["Start the missing ones"]
    C -->|"have > want"| R["Remove the extra ones"]
    C -->|"have = want"| N["Do nothing"]
    S --> W["Wait 5 seconds"]
    R --> W
    N --> W
    W --> O
```

This is the **observe, compare, act loop**. One trip around it is a **pass**. The declaration is read again on every pass.

Each pass works from one number:

$$
d = \text{want} - \text{have}
$$

If $d > 0$, start $d$ containers. If $d < 0$, remove $-d$. If $d = 0$, leave things alone.

**Self-healing** means that when reality drifts away from the declaration, the loop brings it back without a person typing anything.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: the script

Run this only in your snapshot-and-restore lab VM. It treats every container whose name starts with `web-` as its own, and it will delete them. Save it as `reconcile.sh`.

```bash
#!/usr/bin/env bash
set -euo pipefail

reconcile_once() {
  local want image cmd have dead victims i

  # Read the declaration. If it is unreadable or malformed, do nothing.
  read -r want image cmd < desired.txt || return 1
  [[ $want =~ ^[0-9]+$ && -n $cmd ]] || return 1

  # Clear away containers that are no longer usable.
  dead=$(docker ps -aq --filter 'name=^web-' --filter 'status=exited' \
         --filter 'status=created' --filter 'status=dead') || return 1
  if [[ -n $dead ]]; then docker rm $dead >/dev/null || return 1; fi

  # Observe: count what is running now.
  have=$(docker ps -q --filter 'name=^web-' --filter 'status=running' | wc -l) || return 1
  echo "want=$want have=$have"

  # Compare and act.
  if (( have < want )); then
    for (( i = have; i < want; i++ )); do
      docker run -d --init --name "web-$(date +%s%N)" "$image" sh -c "$cmd" >/dev/null || return 1
      echo "started one"
    done
  elif (( have > want )); then
    victims=$(docker ps -q --filter 'name=^web-' --filter 'status=running' \
| head -n "$(( have - want ))") || return 1
    docker rm -f $victims >/dev/null || return 1
    echo "removed $(( have - want ))"
  fi
}

while true; do
  reconcile_once || echo "pass failed, trying again later" >&2
  sleep 5
done
```

#### Why each choice matters

| Line or idea | Reason |
| --- | --- |
| `|| return 1` everywhere | **If you cannot observe, do not act.** Bash ignores `set -e` inside a function called on the left of `||`, so each failure is checked by hand |
| Check that `want` is a number | In shell arithmetic an empty value counts as 0, which could remove every container |
| Remove dead containers | Stopped containers stay on disk and pile up |
| `date +%s%N` in the name | Gives each new container a different name (time in nanoseconds) |
| `--init` | Adds the minimal init process as PID 1, so signals and zombies are handled |
| `docker rm -f` | Sends SIGKILL. Fine for `sleep`; a real server should get SIGTERM and time to finish first |

#### Worked trace: run it and disturb it

In terminal A:

```bash
echo '3 alpine:3.22 sleep 86400' > desired.txt
bash reconcile.sh
```

Cause each event below from terminal B, then watch the next pass.

| Pass | Event before the pass | want | have | $d$ | Action | Why |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Fresh start | 3 | 0 | +3 | Start 3 | Nothing exists yet |
| 2 | Nothing | 3 | 3 | 0 | None | Goal already true |
| 3 | `docker kill` one of them | 3 | 2 | +1 | Start 1 | The dead one (exit 137) is cleared and not counted |
| 4 | `echo '2 alpine:3.22 sleep 86400' > desired.txt` | 2 | 3 | −1 | Remove 1 | The goal moved, not the world |
| 5 | `docker run -d --name web-manual alpine:3.22 sleep 86400` | 2 | 3 | −1 | Remove 1 | The newest goes first, so your manual one is removed |

Passes 3 to 5 use the **same rule**. The loop never asks *what happened*. It only asks how things differ *now*.

**Spiral link:** `Restart=on-failure` in a systemd unit (ch00.it14) is a relative of this: it reacts when one service's process fails. Your loop compares a count, so it also handles deleted containers, extra containers, and a changed goal.

#### Faded step: your turn

> [!question] Part A: trace  
> Three containers are running and the file says 3. Between two passes, **two are killed** and the file is changed to `1 alpine:3.22 sleep 86400`. What are `want`, `have`, and the action on the next pass?

> [!check]- Answer & Why  
> `want=1`, `have=1`, **no start and no removal** (the two dead containers are cleared). The loop has no memory of there having been three, so it does not replace the casualties and then remove them again.

> [!question] Part B: fill the blanks  
> This version only prints its decision, so you can test it without Docker.
>
> 
>
```bash
decide() {   # $1 = want, $2 = have
  if   (( $2 < $1 )); then echo "start $(( ______ ))"
  elif (( ______ ));  then echo "remove $(( ______ ))"
  else echo "nothing"
  fi
}
```

> [!check]- Answer & Why  
> The blanks are `$1 - $2`, then `$2 > $1`, then `$2 - $1`. Each action uses the size of the gap, so one pass can close it. Check: `decide 5 1` prints `start 4`, and `decide 2 2` prints `nothing`.

#### Misconception 1: "Applying a file starts the containers"

A **manifest** is a file that declares what you want. `desired.txt` is a tiny one.

**Test it:** press Ctrl+C in terminal A, change the count to 5, and run `docker ps`. The count of containers does not change. Now kill one: it stays dead. The containers that survived keep running, but the healing has stopped.

Kubernetes keeps the same split. Applying a manifest **records** what you want, and running programs **then act** on it. "Accepted" does not mean "running".

#### Misconception 2: "Self-healing fixes bugs"

**Test it:** stop the loop, remove the old containers, and declare a broken program:

```bash
docker rm -f $(docker ps -aq --filter 'name=^web-')
echo '3 alpine:3.22 echo missing-setting >&2; exit 1' > desired.txt
bash reconcile.sh
```

Every pass reports `want=3 have=0` and starts three more. With a 5-second wait, that is nearly $12 \times 3 = 36$ doomed containers per minute.

The loop is working correctly. It restores **what you declared**, and what you declared is broken. A person has to fix the program or the declaration.

It also deletes each dead container along with its logs. To read the error, press Ctrl+C just after a pass, then run `docker ps -a` and `docker logs <name>`.

(systemd, by default, gives up after several rapid failures. This loop never does.)

#### Boundary conditions

| The loop helps when... | It breaks or misleads when... |
| --- | --- |
| The loop itself is running | It crashes or is stopped. It could be run as a systemd service so something restarts it |
| A failure makes the process exit | The process hangs: it still counts as running, even if every request times out |
| You compare the thing that changed | You change only the image or command: the count still matches, so old containers stay |
| A short gap is acceptable | A crash just after a pass waits about 5 s, plus start time |
| The machine stays up | The VM dies, taking the loop and the containers with it |

---

### Exit Check (Production & Transfer)

Answer without scrolling up.

> [!question] 1. Explain the cause  
> The loop is running with three healthy containers. A teammate changes the command in `desired.txt` from `sleep 86400` to `sleep 999` and says, "It's deployed." Is it? Explain, then say what the loop would need to do differently.

> [!check]- Answer & Why  
> **No.** The loop compares only the *number* of running containers. `want=3` and `have=3`, so $d = 0$ and nothing is done. The new command is used only when a container has to be started, which can leave a **mix** of old and new.
>
> To fix this, the loop must also observe each container's image and command, compare them with the declaration, and replace the ones that differ. A loop corrects only what it observes and compares.

> [!question] 2. Write it from a blank file  
> New setting, no Docker. Write `reconcile_once` so that folder `slots/` holds exactly as many files named `slot-*` as the number in `want.txt`. It must do nothing if the number cannot be read. Test it by deleting a file, adding one, and changing the number.
>
> Two tools you may use: `mktemp slots/slot-XXXXXX` creates a uniquely named empty file, and `find slots -name 'slot-*'` lists the matching files.
>
> Then answer: if a deleted file had text in it, does healing bring the text back?

> [!check]- Answer & Why
>
> 
>
```bash
reconcile_once() {
  local want have i f
  read -r want < want.txt || return 1
  [[ $want =~ ^[0-9]+$ ]] || return 1
  mkdir -p slots || return 1
  have=$(find slots -name 'slot-*' | wc -l) || return 1

  if (( have < want )); then
    for (( i = have; i < want; i++ )); do
      mktemp slots/slot-XXXXXX >/dev/null || return 1
    done
  elif (( have > want )); then
    find slots -name 'slot-*' | head -n "$(( have - want ))" |
      while read -r f; do rm -- "$f"; done
  fi
}
```
>
> Check your version for four things: it reads the goal on every call, observes before acting, acts on the difference, and does nothing when the difference is zero. That last property makes it **idempotent** once the goal is met: running it again changes nothing.
>
> **The text does not come back.** The replacement is a new, empty file. This loop restores the count, not the lost contents, and the same is true of your replacement containers.

---

### Retention Anchors

**Core primitives**

- **Declarative desired state:** write what should be true, not the steps to do once.
- **Observe, compare, act:** read the goal, look at reality, close the gap, repeat.
- **Self-healing:** drift from the goal is corrected without a person.

**Causal edges**

- File saved, no loop running → nothing happens.
- Container dies → `have` drops → next pass starts a replacement.
- Goal edited → next pass moves reality toward it.
- Broken declaration → the loop faithfully recreates the breakage.

**Boundary sentence:** a control loop enforces only **what you declared**, only for **what it can observe**, and only **while it is running**.

**Next:** Unit ch03.it02 looks at the parts of Kubernetes, where they run, and which of them does this kind of work.
