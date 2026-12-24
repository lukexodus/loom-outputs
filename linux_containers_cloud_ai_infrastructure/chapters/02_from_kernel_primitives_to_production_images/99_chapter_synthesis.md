## Chapter 2 Synthesis: From Kernel Primitives to Production Images

The chapter's one big idea is that **an image is files plus default settings, and a container is ordinary Linux processes with a restricted view, restricted resources and restricted powers.**

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    subgraph BUILD["Build time"]
        A["Dockerfile + build context"] --> B["Steps run in order<br/>first cache miss reruns all below"]
        B --> C["Build stage<br/>compilers, temporary files"]
        C -->|"COPY --from: only what is needed"| D["Final stage<br/>non-root USER, exec form"]
        D --> E["Image: layers + default settings<br/>tag can move, digest is exact"]
    end

    subgraph SETUP["Container setup"]
        E -->|"pull if missing"| F["docker run<br/>image defaults + your flags"]
        F --> G["engine, containerd, runc<br/>config.json"]
        G --> H["overlayfs<br/>image = lower, new upper"]
        G --> I["Namespaces<br/>what it can see"]
        G --> J["cgroups<br/>how much it can use"]
        G --> K["Capabilities + seccomp<br/>what it may do"]
    end

    subgraph RUN["Run time"]
        H --> L["Your process starts<br/>PID 1 unless an init is used"]
        I --> L
        J --> L
        K --> L
        V["Volumes and bind mounts"] -->|"data outlives the container"| L
        I --> N["Own localhost<br/>peers by name on a user-defined network"]
        J -->|"memory limit exceeded"| O["OOM kill<br/>OOMKilled = true"]
        L --> S{"On SIGTERM, what happens?"}
        S -->|"handler finishes in time"| P["Graceful, exit 0"]
        S -->|"lost or too slow"| Q["SIGKILL after grace period, 137"]
        S -->|"init forwards, no handler"| R["Exit 143, work cut off"]
    end
```

### Side-by-Side Discrimination Table

**The four restrictions**

| Mechanism | Question it answers | Use it to | What it does not do |
| --- | --- | --- | --- |
| Namespaces | What can I see? | Give separate PIDs, mounts, network | Limit resources or remove powers |
| cgroups | How much can I use? | Cap memory, CPU, process count | Hide anything |
| Capabilities | Which privileged operations may I do? | Remove pieces of root's power | Block ordinary owner access |
| seccomp | Which system calls may I make? | Shrink the kernel surface you can reach | Match command names |

**Confusable pairs**

| Pair | Use the first when... | Use the second when... | Failure if confused |
| --- | --- | --- | --- |
| `RUN` vs `CMD` | Preparing the image | Setting what happens at start | A server started by `RUN` blocks the build |
| `ENTRYPOINT` vs `CMD` | The program is the image's purpose | The default should be easy to replace | Extra words replace all of `CMD` |
| `EXPOSE` vs `-p` | Documenting the port | Actually publishing it | The host cannot reach the service |
| Tag vs digest | You want a readable, movable name | You need the exact same bytes | Builds change silently, or a pinned base goes unpatched |
| Volume vs bind mount | Docker should manage lasting data | You need a specific host path | A mistyped path gives an empty directory |
| Writable layer vs volume | Data is disposable | Data must survive `rm` | Data is lost with the container |
| `-e` vs build secret mount | Passing a setting at run time | A build step needs a credential | A secret is exposed or stored in the image |
| Same-`RUN` delete vs later `rm` | You want the file never stored in a layer | You only need it hidden | The bytes still ship |
| Exec form vs shell form | Your program should receive signals directly | You need shell features such as `$VAR` | `SIGTERM` may stop at the shell |
| Signal handler vs minimal init | The app must finish its work | You need forwarding and zombie reaping | Init alone exits quickly but cuts work off |

### Interleaved Practice Set

> [!question] 1. One Dockerfile, three complaints
>
> 
>
```dockerfile
FROM python:3.12-slim
WORKDIR /app
COPY . .
RUN pip install -r requirements.txt
RUN rm .env
CMD python app.py
```
>
> `app.py` is a server with no signal handling. The team reports:
>
> - Every code edit reinstalls all packages.
> - A reviewer recovered a password from `.env` in the shipped image.
> - `docker stop` takes about 10 seconds and the exit code is 137.
>
> Explain each cause and rewrite the file.

> [!check]- Answer & Why
>
> - **Reinstalls:** `COPY . .` changes whenever any copied file changes. That is a cache miss, so `pip install` below it runs again.
> - **Password:** `COPY` stored `.env` in a layer. The later `rm` only added a whiteout in a higher layer.
> - **Slow stop:** there is no handler. Depending on the image's shell, either `/bin/sh` stays as PID 1 or it hands over to Python. In both cases `SIGTERM` does not end the server, so `SIGKILL` follows.
>
> 
>
```dockerfile
FROM python:3.12-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY app.py .
USER 10001
CMD ["python", "app.py"]
```
>
> Also add `.env` to `.dockerignore`, and **change the leaked password**. Rebuilding does not recall copies of the old image.
>
> Exec form alone does **not** fix the stop. Python is now PID 1, so `app.py` still needs a `SIGTERM` handler that finishes in time. For a real project, pin the base image by digest too.

> [!question] 2. The shop that forgets  
> The `shop-db` image stores its data in `/data` and declares no volume.
>
> 
>
```bash
docker network create shop
docker run -d --name db --network shop shop-db
docker run -d --name api --network shop \
  -e DB_HOST=localhost -p 127.0.0.1:8000:8000 shop-api
```
>
> 1. The API cannot reach the database. Why?
> 2. A teammate changes a local settings file to say `DB_HOST=db` and runs `docker restart api`. It still fails. Why?
> 3. Later, `db` is removed and recreated with the same command. All orders are gone. Why?

> [!check]- Answer & Why
>
> 1. Each container has its own network namespace, so `localhost` inside `api` means `api` itself. Use the peer's name, `db`.
> 2. The environment was set when the container was created, and a restart keeps it. Editing a file on the host changes nothing here. Replace the container:
>
>    
>
   ```bash
   docker rm -f api
   docker run -d --name api --network shop \
     -e DB_HOST=db -p 127.0.0.1:8000:8000 shop-api
   ```
> 3. The orders were written to the container's upper layer, which was removed with the container. Run the database with `-v shopdata:/data`.
>
> A volume survives `docker rm`, but it is still not a backup. Adding it now also does not bring the lost orders back.

> [!question] 3. Root with nothing in its pockets  
> You start `docker run -it --cap-drop ALL alpine sh`. You are UID 0, and `/etc/motd` is a root-owned file from the image. You run:
>
> 
>
```bash
echo hi >> /etc/motd     # line 1
chown 1000 /etc/motd     # line 2
rm /etc/motd             # line 3
```
>
> For each line, say whether it works and what changes in the upper layer. Then: if a seccomp filter also refused the ownership-change call, would `--cap-add CHOWN` fix line 2?

> [!check]- Answer & Why
>
> - **Line 1 works.** Root owns the file, so ordinary owner access is enough. Opening it for writing causes a copy-up.
> - **Line 2 fails** with "Operation not permitted". Changing the owner to another user needs `CAP_CHOWN`. The upper copy stays as it was after line 1.
> - **Line 3 works.** Root owns `/etc` and can write to it. The upper copy is removed and a whiteout hides the lower original.
> - **Seccomp follow-up: no.** The filter refuses the call before capabilities are consulted.
>
> The image never changed. A new container from it shows the original file.

> [!question] 4. Three dead containers
>
> - **A:** `docker stop` took 10 s. Exit 137, `OOMKilled=false`.
> - **B:** Nobody stopped it. Exit 137, `OOMKilled=true`.
> - **C:** Started with `--init`. `docker stop` returned in under a second. Exit 143, and a half-written report was left behind.
>
> Diagnose each. Which ones would a better signal handler fix?

> [!check]- Answer & Why
>
> - **A:** `SIGTERM` was lost, or the handler did not finish in time. Check who is PID 1, whether there is a handler, and how long it needs.
> - **B:** The container hit a memory limit or the host ran short of memory, and the kernel killed it. Check the cgroup limit and the app's memory use.
> - **C:** Init forwarded `SIGTERM`, but the app had no handler, so the default action ended it at once.
>
> A handler can fix **C**, and can fix **A** if it receives the signal and finishes in time. It cannot fix **B**, because `SIGKILL` cannot be caught. A fast stop is not the same as a graceful one.

### Novel Transfer Challenge

> [!question] The programming-lab autograder  
> Your department grades C programs that students submit. The current system keeps **one long-running container** as root, copies each submission in, compiles it, runs it, then does `rm -rf /work/*`.
>
> Problems so far:
>
> - One student's results were affected by files an earlier submission left outside `/work`.
> - A program that spawned processes without end froze the server.
> - A program that ignores `SIGTERM` ran for an hour.
> - A student printed the expected answers, which were stored in the container.
>
> Redesign it. Each submission gets 10 seconds, 256 MB and no network. Should the compiler be in the final image? What risk remains after your design?

> [!check]- Answer & Why  
> **Use one new container per submission.** Removing `/work` never cleaned the rest of the upper layer or stopped leftover processes. A new container gives a fresh upper layer and a fresh process tree.
>
> 
>
```bash
trap 'docker rm -f sub-42 >/dev/null 2>&1' EXIT   # register teardown first

docker run -d --name sub-42 \
  --network none \
  --memory 256m --memory-swap 256m \
  --pids-limit 64 \
  --cap-drop ALL --security-opt no-new-privileges \
  --user 10001:10001 --init \
  --read-only --tmpfs /tmp:exec,size=64m \
  --log-opt max-size=1m \
  -v "$PWD/sub-42/src:/src:ro" \
  -v "$PWD/sub-42/out:/out" \
  grader@sha256:<digest> /usr/local/bin/grade

timeout 10 docker wait sub-42 || docker kill sub-42
docker inspect -f '{{.State.ExitCode}} {{.State.OOMKilled}}' sub-42
```
>
| Need | What provides it |
| --- | --- |
| Same clean start | New container from a pinned digest |
| Process and memory limits | cgroup settings (`--pids-limit`, `--memory`) |
| No network | `--network none`, leaving only loopback |
| Hard time limit | `docker kill` sends `SIGKILL`, which cannot be ignored |
| Less power inside | Non-root, no capabilities, no new privileges, default seccomp left on |
| Controlled writes | Read-only root, a small `/tmp`, and `/out` for results |
>
> **Expected answers stay on the host.** The container only produces output, and a trusted script compares it afterward. Treat everything in `/out` as untrusted. The host's `out` directory must be writable by UID 10001, and `src` must exist and be readable.
>
> **Yes, the compiler belongs in the final image.** Compiling the submission is a *run-time* job for this service. "No build tools in production" applies to tools needed only to build the service itself.
>
> **Remaining risks:**
>
> - The kernel is still shared, so a kernel flaw could let a program escape. For stronger isolation, run the graders inside a separate virtual machine.
> - A program can still fill the host disk through `/out`, so put a size limit on that storage.
