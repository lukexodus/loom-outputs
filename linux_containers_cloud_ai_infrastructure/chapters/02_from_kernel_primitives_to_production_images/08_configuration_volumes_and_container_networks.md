## Configuration, Volumes, and Container Networks

### Advance Organizer

**Where you are:** Chapter 2 of 9, unit 33 of 81. You can package one program into an image. Real services rarely run alone, so this unit connects two containers.

**Two refreshers:**

- **Your first Dockerfile (ch02.it05):** a Dockerfile is a recipe that builds an image, and each container started from that image gets its own thin *writable layer* for file changes.
- **Bridges and published ports (ch01.it07):** containers attached to a Linux bridge each have their own network namespace and IP address, and publishing a port uses destination NAT to forward a host port into a container.

**The problem:** you have a web service and a **database**, a program whose job is to store records and answer questions about them. Three questions follow.

| Question | Tool introduced here |
| --- | --- |
| How does one image receive different settings? | **Environment-based configuration** |
| Where does data live so it outlasts a container? | **Volumes and bind mounts** |
| How does the service find the database? | **User-defined networks with name resolution** |

> [!question] Entry Prediction  
> Commit to an answer before reading on.
>
> 1. Containers `web` and `db` run on one host. The database in `db` listens on port 5432. The code in `web` connects to `localhost:5432`. Does it connect?
> 2. You create a file inside a container, run `docker stop`, then `docker start`. Is the file there?
> 3. You then remove that container and run a new one from the same image. Is the file there?

> [!check]- Answer & Why
>
> 1. **No.** `web` has its own network namespace, so its `localhost` is its own private loopback interface. Nothing in `web` listens on 5432.
> 2. **Yes.** Stopping ends the processes. The writable layer stays on disk.
> 3. **No.** Removing the container deletes its writable layer. The new container starts with an empty one.

---

### Concrete-to-Abstract Model

Our running case is a **hit counter**. Every web request adds one record to a database and replies with the total. It is tiny, but it has settings, data that matters, and two programs that must talk.

#### 1. Settings arrive as environment variables

An **environment variable** is a named piece of text that a process receives when it starts. Child processes normally inherit it from their parent. Try it:

```bash
docker run --rm -e GREETING=hello alpine printenv GREETING
docker run --rm -e GREETING=kumusta alpine printenv GREETING
```

`alpine` is a very small Linux image that is handy for experiments. `--rm` removes the container when it exits, `-e` sets a variable, and `printenv` prints it. The output is `hello`, then `kumusta`: **same image, different behaviour**.

This is **environment-based configuration**: anything that differs between your laptop, a test server, and production is supplied at start time instead of being written into the code.

Two rules follow from how processes work:

- Values are **always text**. Your code must convert them. In Python, `bool("false")` is `True`, the type coercion trap again.
- Values are **fixed when the process starts**. To change one with Docker, you replace the container.

For many settings, `--env-file settings.env` reads one `NAME=value` per line.

#### 2. Data that matters lives in a mount

From ch01.it03: a **mount** attaches storage onto a directory, and each mount namespace has its own set of mounts. Docker can mount storage from the host into a container's directory. Writes there go to the host's storage and skip the writable layer.

| Where the file is written | Who picks the host location | Survives container removal? | Typical use |
| --- | --- | --- | --- |
| Writable layer | Docker | **No** | Scratch files |
| **Named volume** (`-v pgdata:/path`) | Docker | Yes | Database files |
| **Bind mount** (`-v /host/dir:/path`) | You | Yes | Sharing your source code or config files |

A **volume** is a directory that Docker creates and manages for you, and you refer to it by name. A **bind mount** takes a host directory or file that you choose and makes it appear inside the container.

One difference matters when the image already has files at the target path. An *empty* named volume first receives a copy of those files. A bind mount simply covers them with whatever is on the host.

#### 3. Peers are found by name

Container IP addresses can change when containers are replaced, so writing an IP into your settings is fragile. A **user-defined network** is a bridge network that you create and name. Docker also provides name lookup on it.

```bash
docker network create demo
docker run -d --name target --network demo alpine sleep 600
docker run --rm --network demo alpine getent hosts target
docker run --rm --network demo alpine cat /etc/resolv.conf
```

`-d` runs a container in the background. `getent hosts target` asks, "what address does the name `target` have?" and prints an IP followed by the name. `/etc/resolv.conf` is the file that says which DNS server to ask. Here it shows `127.0.0.11`, Docker's built-in DNS server, reachable from inside the container.

So the chain from ch00.it08 is unchanged: **name → DNS lookup → IP → TCP connection → application messages**. The new part is that Docker answers the DNS question using container names.

Docker's *default* bridge network, used when you give no `--network`, does **not** offer this name lookup.

#### The whole picture

```mermaid
flowchart LR
  C["curl on the host"] -->|"HTTP to 127.0.0.1:8000"| N["Published port<br/>destination NAT"]
  subgraph APP["appnet: user-defined network"]
    W["web container<br/>env: DB_HOST=db<br/>listens on 8000"]
    R["Docker DNS<br/>127.0.0.11"]
    D["db container<br/>listens on 5432"]
  end
  N --> W
  W -->|"1. what is the IP of db?"| R
  R -->|"2. current IP"| W
  W -->|"3. TCP to that IP, port 5432"| D
  D ---|"mounted at /var/lib/postgresql"| V[("pgdata volume<br/>on host disk")]
```

**Invariant:** treat every container as disposable. **Settings come in at start, data lives in a mount, and peers are found by name.**

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: the hit counter

Use your lab VM. Put two files in an empty directory. The database is **PostgreSQL** ("Postgres"). You talk to it in **SQL**, a text language for database requests. The Python package `psycopg` is a **driver**: library code that speaks Postgres's protocol over TCP.

`app.py`:

```python
import os, signal, sys
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer
import psycopg

DB_HOST = os.environ["DB_HOST"]              # missing -> crash at startup
DB_PASSWORD = os.environ["DB_PASSWORD"]      # missing -> crash at startup
PORT = int(os.environ.get("PORT", "8000"))   # optional; text -> number

def record_hit():
    # leaving the "with" block saves the changes and closes the connection
    with psycopg.connect(host=DB_HOST, user="app", password=DB_PASSWORD,
                         dbname="app", connect_timeout=3) as conn:
        # a table of auto-numbered rows, created only the first time
        conn.execute("CREATE TABLE IF NOT EXISTS hits (id serial PRIMARY KEY)")
        conn.execute("INSERT INTO hits DEFAULT VALUES")   # add one row
        return conn.execute("SELECT count(*) FROM hits").fetchone()[0]

class Handler(BaseHTTPRequestHandler):
    def do_GET(self):
        if self.path != "/":
            self.send_error(404)
            return
        try:
            status, body = 200, f"hits: {record_hit()}\n"
        except psycopg.OperationalError as err:
            print(f"database unavailable: {err}", flush=True)
            status, body = 503, "database unavailable\n"
        self.send_response(status)
        self.end_headers()
        self.wfile.write(body.encode())

# this process is PID 1, so it needs its own SIGTERM handler
signal.signal(signal.SIGTERM, lambda *_: sys.exit(0))
ThreadingHTTPServer(("0.0.0.0", PORT), Handler).serve_forever()
```

`Dockerfile`:

```dockerfile
FROM python:3.13-slim
RUN pip install "psycopg[binary]>=3.2,<4"
COPY app.py /app/app.py
ENTRYPOINT ["python", "/app/app.py"]
```

The install comes before the `COPY`, so editing code does not repeat the install.

#### Step 1: create the network, volume, and containers

```bash
docker network create appnet
docker volume create pgdata

docker run -d --name db --network appnet \
  -e POSTGRES_USER=app -e POSTGRES_PASSWORD=lab-only-pw -e POSTGRES_DB=app \
  -v pgdata:/var/lib/postgresql \
  postgres:18

docker build -t hits:1 .

docker run -d --name web --network appnet \
  -e DB_HOST=db -e DB_PASSWORD=lab-only-pw \
  -p 127.0.0.1:8000:8000 \
  hits:1

curl http://127.0.0.1:8000/
```

`curl` sends an HTTP request from the command line.

| Choice | Why |
| --- | --- |
| `--network appnet` on both | Same network, so the name `db` resolves from `web` |
| `--name db` with `DB_HOST=db` | The container name is the DNS name |
| `POSTGRES_…` variables | The database image is configured through its environment too |
| `-v pgdata:/var/lib/postgresql` | Database files go to the volume |
| No `-p` on `db` | `web` reaches it directly over `appnet`; the host's network does not need a forwarded port |
| `-p 127.0.0.1:8000:8000` | Forwards host loopback port 8000 to the container's port 8000 |
| App binds `0.0.0.0` | Forwarded traffic arrives on the container's network interface, not its loopback |

The mount path depends on the database version. For Postgres 18 and later, the image declares its volume at `/var/lib/postgresql`. For 17 and older, mount at `/var/lib/postgresql/data` instead, or the data will not persist across re-creation. [hub.docker.com](https://hub.docker.com/_/postgres/?tab=description)[hub.docker.com](https://hub.docker.com/%5F/postgres)

On the first run, Postgres needs a few seconds to set itself up. If you get `database unavailable`, wait and run `curl` again. The name can resolve before anything is listening on the port.

#### Step 2: replace both containers

```bash
curl http://127.0.0.1:8000/     # the count goes up by one each time
docker stop web db
docker rm web db
# run the two "docker run" commands from Step 1 again
curl http://127.0.0.1:8000/     # continues from the old count
```

The containers, processes, and writable layers are new. The rows were in `pgdata`, and the new `db` mounted the same volume.

#### Step 3: use a bind mount for your source code

```bash
docker rm -f web
docker run -d --name web --network appnet \
  -e DB_HOST=db -e DB_PASSWORD=lab-only-pw \
  -p 127.0.0.1:8000:8000 \
  -v "$PWD":/app:ro \
  hits:1
```

Your project directory now covers `/app` in the container, and `:ro` makes it read-only there. In `app.py`, change `hits:` to `visits:`, then run `docker restart web` and `curl` again. The new word appears without rebuilding the image. The restart is needed because the running Python process already loaded the old code.

#### Reading failures by layer

Use `docker logs web` to see the error, then match it.

| What you see | How far you got | Likely cause |
| --- | --- | --- |
| Cannot resolve host | DNS failed | Wrong name, different network, or `db` not running |
| Connection refused | Got an address; no listener | Database still starting, wrong port, or `DB_HOST=localhost` |
| Password authentication failed | TCP works | Credentials do not match |
| `KeyError: 'DB_HOST'` and the container exited | App never started serving | Required setting missing |

#### Faded practice: a second, independent copy

> [!question] Fill the blanks  
> Run a "staging" (practice) copy beside the first one, with separate data, on host port 8001. Reuse the image `hits:1`.
>
> 
>
```bash
docker network create stagenet
docker volume create stagedata

docker run -d --name stage-db --network ______ \
  -e POSTGRES_USER=app -e POSTGRES_PASSWORD=stage-pw -e POSTGRES_DB=app \
  -v ______:______ \
  postgres:18

docker run -d --name stage-web --network ______ \
  -e DB_HOST=______ -e DB_PASSWORD=______ \
  -p 127.0.0.1:______:______ \
  hits:1
```

> [!check]- Answer & Why  
> In order: `stagenet`; `stagedata` and `/var/lib/postgresql`; `stagenet`; `stage-db`; `stage-pw`; `8001` and `8000`.
>
> - The image is unchanged. Only its environment differs.
> - The **host** port must differ because 8000 on the host loopback is taken.
> - The **container** port stays 8000 because each container has its own network namespace, so there is no clash.
> - A separate volume means the count starts at 1. A separate network keeps the two stacks' names apart.

#### Misconception 1: "Containers on one host reach each other through localhost"

Test it from inside `web`. `docker exec` starts an extra process inside a running container's namespaces.

```bash
docker exec web python -c "import socket; socket.create_connection(('localhost', 5432), timeout=3)"
# ConnectionRefusedError

docker exec web python -c "import socket; socket.create_connection(('db', 5432), timeout=3); print('connected')"
# connected
```

**Why:** sharing a kernel does not mean sharing a network namespace. Each container here has its own loopback. Publishing Postgres on the host would not change what `localhost` means inside `web`.

**Boundary:** if containers are deliberately set to share a network namespace (`--network container:db`), `localhost` does reach the other one. With `--network host`, a container uses the host's loopback.

#### Misconception 2: "Stopping a container erases its writable layer"

```bash
docker run -d --name scratch alpine sleep 600
docker exec scratch sh -c 'echo keep-me > /note.txt'
docker stop scratch
docker start scratch
docker exec scratch cat /note.txt     # keep-me

docker rm -f scratch
docker run -d --name scratch alpine sleep 600
docker exec scratch cat /note.txt     # No such file or directory
```

**Why:** `stop` ends processes, while `rm` deletes the container and its writable layer. (The stop takes about 10 seconds because `sleep`, as PID 1, has no SIGTERM handler, so Docker eventually sends SIGKILL.)

**A trap close to this one:** some images, including Postgres, declare a volume location themselves. If you give no `-v`, Docker creates an **anonymous volume**, one with a long random name. A replacement container gets a *new* empty one. Your old data may still be on disk, but the new database does not use it, so it looks erased. Name your volumes.

---

### Exit Check (Production & Transfer)

Answer all three without scrolling up. You pass when your reasoning matches as well as your commands.

> [!question] 1. Explain the cause  
> You replace both `web` and `db`, and `db` receives a different IP address. Why does `web` still work with no setting changed, and why are the old records still there?

> [!check]- Answer & Why  
> `web` stores the **name** `db`, not an address. It looks the name up through Docker's DNS when it connects, and gets the current IP. This works because both are on the same user-defined network.
>
> The records survive because the database files were written to the `pgdata` volume, whose lifetime is separate from any container. The new `db` mounted the same volume at the same path.

> [!question] 2. Diagnose a production failure  
> A teammate changes the password. They recreate `db` with `POSTGRES_PASSWORD=new-pw` and the same `pgdata` volume, and recreate `web` with `DB_PASSWORD=new-pw`. Every request now fails with "password authentication failed". Why, and how do you fix it without losing data?

> [!check]- Answer & Why  
> The image's `POSTGRES_…` setup variables take effect only when the data directory is empty; an existing database is left as it is. The volume still holds the **old** password, while `web` sends the new one.  
> [hub.docker.com](https://hub.docker.com/_/Postgres/)  
> Change the password inside the existing database:
>
> 
>
```bash
docker exec db psql -U app -d app -c "ALTER USER app PASSWORD 'new-pw';"
```
>
> `psql` is Postgres's command-line client. This image lets it connect from inside the same container without a password. Deleting the volume would also "fix" the error, but it would destroy every record.

> [!question] 3. Build from a blank page  
> Write the commands for this new system, then describe a test that proves it meets the requirements.
>
> - Image `store:2` is a database. It listens on port 6000 and keeps all its files in `/var/store`.
> - Image `notes:1` is a web service. It listens on port 9000, reads `STORE_HOST`, `STORE_PORT`, and `LOG_LEVEL`, and saves user uploads in `/srv/uploads`.
> - `notes` must read config files from the host directory `./config` at `/etc/notes`, without being able to change them.
> - Database records and uploads must survive replacing both containers.
> - The website must be reachable from the host machine only, on port 9090.

> [!check]- Answer & Why
>
> 
>
```bash
docker network create notesnet
docker volume create storedata
docker volume create uploads

docker run -d --name store --network notesnet \
  -v storedata:/var/store \
  store:2

docker run -d --name notes --network notesnet \
  -e STORE_HOST=store -e STORE_PORT=6000 -e LOG_LEVEL=info \
  -v uploads:/srv/uploads \
  -v "$PWD/config":/etc/notes:ro \
  -p 127.0.0.1:9090:9000 \
  notes:1
```
>
> - **Two volumes** because two separate places hold data that must survive. Forgetting `uploads` is the common miss.
> - **A read-only bind mount** because you own and edit the config on the host.
> - **`127.0.0.1:9090:9000`** limits access to the host's loopback and maps it to the service's port.
> - **No published port for `store`** because only `notes` needs it.
>
> **Test:** save a note and an upload, stop and remove both containers, rerun the two `docker run` commands, and confirm that both items are still there.

---

### Retention Anchors

**Core primitives**

| Primitive | One-line meaning |
| --- | --- |
| `-e NAME=value` | Text setting given to the process at start |
| `-v name:/path` | Docker-managed storage that outlives containers |
| `-v /host/path:/path[:ro]` | A host path you choose, mounted inside |
| `--network mynet` | Private bridge on which container names resolve |
| `-p 127.0.0.1:H:C` | Host loopback port H forwards to container port C |

**Causal edges**

- Separate network namespace → separate `localhost` → connect to peers by name.
- Name lookup at connection time → a replaced container can have a new IP.
- Data written to a mount → it does not depend on the writable layer → it survives `rm`.
- Environment fixed at process start → changing a setting means replacing the container.

**Boundary conditions**

- Name resolution needs a shared **user-defined** network. The default bridge does not provide it.
- A name that resolves does not mean the program behind it is ready. Keep timeouts and retry handling.
- A volume survives container removal, but **not** `docker volume rm`, disk failure, or loss of the host. It is **not a backup**.
- Everything here is for **one host**. These networks and local volumes do not by themselves span several machines.
- With `-v`, a mistyped host path is silently created as an empty directory. Check the path when a bind mount looks empty.
- Environment variables are readable by anyone allowed to run `docker inspect` on the container. Use only throwaway passwords in this lab.

**Cleanup** (the last line permanently deletes the lab data):

```bash
docker rm -f web db stage-web stage-db scratch target
docker network rm appnet stagenet demo
docker volume rm pgdata stagedata
```

**Next:** ch02.it09, *Hardening a Production Image*.
