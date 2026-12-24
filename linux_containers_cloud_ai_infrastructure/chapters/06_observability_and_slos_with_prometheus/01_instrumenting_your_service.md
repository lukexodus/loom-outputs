## Instrumenting Your Service

### Advance Organizer

**Goal.** You will add numbers about your service's behavior to its code by hand, have a second program collect them, and predict exactly what it will show after a set of requests.

**Three terms first:**

- **Instrumenting** means adding code that records what a program is doing.
- A **metric** is a named number your program keeps, such as "requests answered".
- **Prometheus** is an open-source program that collects metrics and stores them with the time it read them.

**What you bring:**

- From ch00.it10: your small HTTP service has request handlers and routes, listens on a host and port, and writes a log line per request.
- From ch00.it12: throughput is work done per unit of time, and latency is how long one piece of work takes.
- From ch02.it08: containers on the same user-defined network can reach each other by container name.

**When this procedure applies:** you can change the service's code, the service keeps running for a long time, and it can answer HTTP requests.

**Lab setup:** Docker on your lab VM, a fresh directory, and a small Python version of your service that uses only the standard library.

> [!question] Entry Prediction  
> Your service keeps a number in memory and adds 1 for every request. Prometheus collects it every 5 seconds. Between two collections, 40 requests arrive.
>
> 1. How many messages does your service send to Prometheus in that window?
> 2. Prometheus is then stopped for one minute while requests keep arriving. What breaks in your service, and what will Prometheus read when it returns?

> [!check]- Answer & Why
>
> 1. **None.** Prometheus sends the request, and your service only answers. It answers with the current total, not with 40 separate events.
> 2. **Nothing breaks.** Your service does not depend on Prometheus to serve requests. Prometheus has no readings for that minute, but its next reading shows a total that includes every request, because the service kept adding.

---

### Conceptual Why + Worked Example

#### Start with the finished output

Suppose your service has answered `GET /` three times and one request for a page that does not exist. It publishes this plain text at the path `/metrics`:

```text
# HELP app_requests_total Requests answered since this process started.
# TYPE app_requests_total counter
app_requests_total{method="GET",route="/",status="200"} 3
app_requests_total{method="GET",route="other",status="404"} 1
```

Read one line from left to right:

| Part | Example | Meaning |
| --- | --- | --- |
| Metric name | `app_requests_total` | What is being measured |
| **Labels** | `method="GET",route="/",status="200"` | Key-value pairs saying *which kind* |
| Value | `3` | The number right now |

The `# HELP` line describes the metric for humans. The `# TYPE` line says how the number behaves.

#### Concept 1: Time series and labels

Prometheus reads that page repeatedly and writes down each value with a timestamp. One such reading is a **sample**. For the first line above, the stored history might be:

| Time read | Value |
| --- | --- |
| 10:00:05 | 1 |
| 10:00:10 | 1 |
| 10:00:15 | 3 |

That history is a **time series**: a list of timestamped values belonging to one identity. The identity is **the metric name plus the exact set of label pairs**. Change any one label value and you have a different series with its own history. This is why the two lines on the page above are two series, not one.

#### Concept 2: Counters and gauges

Think of a car. The distance meter only climbs, while the fuel needle goes up and down.

| Type | Behavior | Example here | Question it answers |
| --- | --- | --- | --- |
| **Counter** | Only goes up; starts again at 0 when the process restarts | Requests answered | How many have happened? |
| **Gauge** | Goes up and down | Jobs waiting in a list | How many are there right now? |

**Why use a counter for requests?** Prometheus only looks now and then. A running total still includes what happened between looks. A "requests right now" number would miss every request that started and finished between two readings.

#### Concept 3: Pull-based scraping

One collection is called a **scrape**: Prometheus sends `GET /metrics` to an address you configured, called a **target**. This direction, collector asks and service answers, is **pull-based**.

```mermaid
sequenceDiagram
    participant C as Client (curl)
    participant A as Your service (app:8000)
    participant P as Prometheus
    C->>A: GET /
    A->>A: add 1 in memory
    A-->>C: 200
    Note over A,P: Nothing is sent to Prometheus here
    loop Every 5 seconds
        P->>A: GET /metrics
        A-->>P: Current values as text
        P->>P: Store each value with a timestamp
    end
```

**Why this design helps:**

- Your service never needs to know where Prometheus is.
- A slow or stopped Prometheus does not slow down your requests.
- The number of scrapes depends on the clock, not on how busy the service is.
- A failed scrape is itself visible. Prometheus records a series named `up` for each target: `1` if the scrape worked, `0` if it failed.

**Misconception to drop:** "the application pushes every request to Prometheus." In this setup there is no sending code at all. You will confirm this by experiment below.

#### Worked Example, step 1: decide what to measure

We want to know two things, and the type follows from how each number behaves:

- "How many requests were answered, and how did they end?" This only accumulates, so it is a **counter**: `app_requests_total`. Ending a counter's name in `_total` is the usual convention.
- "How many jobs are waiting?" Adding raises it and finishing lowers it, so it is a **gauge**: `app_jobs_waiting`.

#### Step 2: choose labels you can list in advance

We label each request with `method`, `route` and `status`. Each has a small, fixed set of values.

The trap is `route`. Clients can request any path they like. If you copy the raw path into a label, a program probing `/a1`, `/a2`, `/a3` creates a new series each time. So the code keeps known routes and calls everything else `other`.

**Misconception to drop:** "adding a user ID as a label is harmless." Count the series. Our counter can produce at most 10 combinations of method, route and status. With a `user_id` label and 10,000 users:

$$
10 \times 10{,}000 = 100{,}000 \text{ series (worst case)}
$$

Each series takes memory in your process and in Prometheus, and each is one line on **every** scrape. At about 80 bytes per line, that is about 8 MB of text every 5 seconds. It also copies user identifiers into your monitoring system. Put the user ID in the request log instead.

#### Step 3: write the service

Save this as `app.py`:

```python
from http.server import BaseHTTPRequestHandler, HTTPServer

requests_total = {}            # counter: (method, route, status) -> count
jobs_waiting = 0               # gauge
KNOWN_ROUTES = {"/", "/jobs"}  # fixed list keeps the label values limited

def render_metrics():
    lines = ["# HELP app_requests_total Requests answered since this process started.",
             "# TYPE app_requests_total counter"]
    for (method, route, status), count in sorted(requests_total.items()):
        lines.append(f'app_requests_total{{method="{method}",route="{route}",status="{status}"}} {count}')
    lines += ["# HELP app_jobs_waiting Jobs in the list right now.",
              "# TYPE app_jobs_waiting gauge",
              f"app_jobs_waiting {jobs_waiting}"]
    return "\n".join(lines) + "\n"   # the final newline is required

class Handler(BaseHTTPRequestHandler):
    def reply(self, status, body, content_type="text/plain; charset=utf-8"):
        data = body.encode()
        self.send_response(status)
        self.send_header("Content-Type", content_type)
        self.send_header("Content-Length", str(len(data)))
        self.end_headers()
        self.wfile.write(data)

    def handle_any(self):
        global jobs_waiting
        path = self.path.split("?")[0]      # drop anything after "?"
        if self.command == "GET" and path == "/metrics":
            self.reply(200, render_metrics(), "text/plain; version=0.0.4; charset=utf-8")
            return                          # scrapes are not counted
        status = 404
        if self.command == "GET" and path == "/":
            status = 200
        elif self.command == "POST" and path == "/jobs":
            jobs_waiting += 1
            status = 201
        elif self.command == "DELETE" and path == "/jobs":
            if jobs_waiting > 0:
                jobs_waiting -= 1
                status = 200
            else:
                status = 409                # nothing to finish
        route = path if path in KNOWN_ROUTES else "other"
        key = (self.command, route, status)
        requests_total[key] = requests_total.get(key, 0) + 1
        self.reply(status, f"{status}\n")

    do_GET = do_POST = do_DELETE = handle_any

HTTPServer(("0.0.0.0", 8000), Handler).serve_forever()
```

Why the key lines are written this way:

- **Count after deciding the status**, in one place, so every branch is counted once.
- **Skip `/metrics`** so that looking at the numbers does not change them.
- **Send the `Content-Type` header.** Prometheus version 3 fails a scrape if that header is missing or invalid. [docs.newrelic.com](https://docs.newrelic.com/docs/infrastructure/prometheus-integrations/migrations/v2-upgrade.md)
- **Listen on `0.0.0.0`** (all interfaces), because Prometheus connects from another container.

Real projects usually use an official Prometheus client library for the bookkeeping and the text output. Writing it once by hand shows you what such a library produces.

#### Step 4: tell Prometheus where to look

Save this as `prometheus.yml` in the same directory:

```yaml
global:
  scrape_interval: 5s        # short, so the lab responds quickly
scrape_configs:
  - job_name: app            # becomes the label job="app"
    static_configs:
      - targets: ["app:8000"]  # container name and port; path defaults to /metrics
```

#### Step 5: run both

The image below is pinned to 3.13.7, a long-term support (LTS) release dated 9 December 2026. [prometheus](https://prometheus.io/download/)

```bash
docker network create obs
docker run -d --name app --network obs --init --user 65534:65534 \
  -p 127.0.0.1:8000:8000 -v "$PWD/app.py:/app.py:ro" \
  python:3.13-slim python /app.py
docker run -d --name prom --network obs -p 127.0.0.1:9090:9090 \
  -v "$PWD/prometheus.yml:/etc/prometheus/prometheus.yml:ro" \
  prom/prometheus:v3.13.7
```

#### Step 6: predict, then verify

```bash
B=http://127.0.0.1:8000
curl -s $B/
curl -s $B/
curl -s -X POST $B/jobs      # -X chooses the HTTP method
curl -s -X POST $B/jobs
curl -s -X DELETE $B/jobs
curl -s $B/nope
curl -s $B/metrics
```

Trace it before reading the output. A counter series **does not exist until its first increment**.

| Request | Series touched (method, route, status) | Its value after | `app_jobs_waiting` |
| --- | --- | --- | --- |
| `GET /` | GET, /, 200 | 1 (created) | 0 |
| `GET /` | GET, /, 200 | 2 | 0 |
| `POST /jobs` | POST, /jobs, 201 | 1 (created) | 1 |
| `POST /jobs` | POST, /jobs, 201 | 2 | 2 |
| `DELETE /jobs` | DELETE, /jobs, 200 | 1 (created) | 1 |
| `GET /nope` | GET, other, 404 | 1 (created) | 1 |

The last `curl` shows:

```text
# HELP app_requests_total Requests answered since this process started.
# TYPE app_requests_total counter
app_requests_total{method="DELETE",route="/jobs",status="200"} 1
app_requests_total{method="GET",route="/",status="200"} 2
app_requests_total{method="GET",route="other",status="404"} 1
app_requests_total{method="POST",route="/jobs",status="201"} 2
# HELP app_jobs_waiting Jobs in the list right now.
# TYPE app_jobs_waiting gauge
app_jobs_waiting 1
```

Now wait at least 5 seconds and ask Prometheus for the current values. `promtool` is a command-line helper included in the image.

```bash
docker exec prom promtool query instant http://localhost:9090 'app_requests_total'
docker exec prom promtool query instant http://localhost:9090 'app_jobs_waiting'
docker exec prom promtool query instant http://localhost:9090 'up'
```

The values match the page. Prometheus has added two labels, `job="app"` and `instance="app:8000"`, to record where each series came from. `up` is `1`. Each output line ends with the time of the query.

#### Test the pull claim

```bash
docker logs app               # repeated "GET /metrics" lines from another container
docker stop prom
curl -s $B/ ; curl -s $B/     # the service still answers
docker start prom             # wait 10 seconds, then query again
```

The `GET /`, status 200 series now reads `4`. Prometheus was not running when those two requests arrived, and your service saved no messages for it. It only kept a total.

#### What scraping cannot see

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 560 235" font-family="sans-serif" font-size="12">  
<title>(svg_diagram) A gauge peak between two scrapes is never recorded</title>  
<rect width="560" height="235" fill="`#ffffff`" />  
<text x="280" y="18" text-anchor="middle" fill="`#111111`" font-weight="bold">(svg_diagram) Jobs waiting, seen by two scrapes</text>  
<line x1="60" y1="180" x2="530" y2="180" stroke="`#666666`" />  
<line x1="60" y1="55" x2="60" y2="180" stroke="`#666666`" />  
<text x="45" y="184" fill="`#111111`">0</text>  
<text x="45" y="134" fill="`#111111`">1</text>  
<text x="45" y="84" fill="`#111111`">2</text>  
<path d="M60,180 H200 V130 H270 V80 H350 V130 H525" fill="none" stroke="`#1565c0`" stroke-width="3" />  
<line x1="110" y1="48" x2="110" y2="180" stroke="`#c62828`" stroke-dasharray="5 4" />  
<line x1="460" y1="48" x2="460" y2="180" stroke="`#c62828`" stroke-dasharray="5 4" />  
<circle cx="110" cy="180" r="5" fill="`#c62828`" />  
<circle cx="460" cy="130" r="5" fill="`#c62828`" />  
<text x="110" y="40" text-anchor="middle" fill="`#c62828`">scrape A reads 0</text>  
<text x="460" y="40" text-anchor="middle" fill="`#c62828`">scrape B reads 1</text>  
<text x="310" y="70" text-anchor="middle" fill="`#111111`">peak of 2 is never read</text>  
<text x="200" y="198" text-anchor="middle" fill="`#111111`">POST</text>  
<text x="270" y="198" text-anchor="middle" fill="`#111111`">POST</text>  
<text x="350" y="198" text-anchor="middle" fill="`#111111`">DELETE</text>  
<text x="500" y="220" text-anchor="middle" fill="`#111111`">time →</text>  
</svg>

A gauge is a snapshot, so short peaks can vanish. A counter keeps the evidence: the `POST /jobs` series still shows that two jobs were added.

---

### Faded Example

Extend the service to track logins. You need a counter of login attempts by result and a gauge of active sessions (users currently logged in). Fill blanks A to G.

```python
logins_total = {}       # result -> count
sessions_active = 0
KNOWN_ROUTES = {"/", "/jobs", ___A___}

# In handle_any: add sessions_active to the "global" line, then add branches
elif self.command == "POST" and path == "/login":
    logins_total["ok"] = logins_total.get("ok", 0) + 1
    sessions_active ___B___
    status = 200
elif self.command == "POST" and path == "/login-bad":
    logins_total[___C___] = logins_total.get(___C___, 0) + 1
    status = 401
elif self.command == "POST" and path == "/logout" and sessions_active > 0:
    sessions_active ___D___
    status = 200

# In render_metrics
lines.append("# TYPE app_logins_total ___E___")
for result, count in sorted(logins_total.items()):
    lines.append(f'app_logins_total{{___F___}} {count}')
lines.append("# TYPE app_sessions_active ___G___")
lines.append(f"app_sessions_active {sessions_active}")
```

> [!question] Faded Steps and Prediction  
> Fill A to G. Then, from a fresh start, send `POST /login`, `POST /login`, `POST /login-bad`, `POST /logout`. Write every new or changed sample line.

> [!check]- Answer & Why
>
> - **A:** `"/login", "/login-bad", "/logout"`. Without this, all three are labeled `route="other"` and you cannot tell them apart.
> - **B:** `+= 1`, and **D:** `-= 1`. A session starting raises the current count; one ending lowers it.
> - **C:** `"fail"`. The results are a fixed set of two, so they are safe as label values.
> - **E:** `counter`, because attempts only accumulate.
> - **F:** `result="{result}"`.
> - **G:** `gauge`, because it can go down.
>
> 
>
```text
app_requests_total{method="POST",route="/login",status="200"} 2
app_requests_total{method="POST",route="/login-bad",status="401"} 1
app_requests_total{method="POST",route="/logout",status="200"} 1
app_logins_total{result="fail"} 1
app_logins_total{result="ok"} 2
app_sessions_active 1
```
>
> `app_jobs_waiting 0` is still present. A gauge without labels is printed from the start.

---

### Boundary Conditions & Failure Modes

| Situation | What happens | What to do |
| --- | --- | --- |
| Service restarts | Counters and the gauge return to 0, because they lived in process memory | Read a drop in a counter as a restart, not as "requests undone" |
| Series never incremented | It is **absent**, which is not the same as 0 | Create important series with value 0 at startup |
| Process exits between scrapes | Changes since the last scrape are lost | Very short jobs do not fit plain pull; Prometheus offers a separate relay, the Pushgateway |
| Several copies behind one shared address | Each scrape may reach a different copy, so values jump | List each copy as its own target |
| Request rejected before your code | For example, the Python server answers `PUT` with 501 itself, so it is not counted | Remember that you only count what reaches the counting line |
| Code crashes before the counting line | The failed request is missing from the counter | In real code, count in a step that runs even when an error is raised |
| One slow request | This server handles one request at a time, so the scrape waits and may time out | Use a server that handles requests concurrently, and protect shared numbers with a lock (one updater at a time) |
| `/metrics` open to the internet | Outsiders can read details about your system | Keep it on a private network |

**When `up` is 0,** check in this order:

1. Is the service running? Use `docker ps -a` and `docker logs app`.
2. Are both containers on the same network, and are the target name and port right?
3. Is the service listening on `0.0.0.0` and not only on `127.0.0.1`?
4. Is the `Content-Type` header correct and the page well formed? The Targets page at `http://127.0.0.1:9090/targets` shows the scrape error.

`up = 1` means only that the scrape worked. It does not show that your other routes work.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted Problem  
> Use the original `app.py` with no login additions. Run `docker restart app`, then send exactly:
>
> `GET /`, `DELETE /jobs`, `POST /jobs`, `GET /admin`, `GET /backup.zip`, `POST /jobs`, `DELETE /jobs`, `GET /metrics`
>
> 1. Write every sample line on the page.
> 2. How many series does your service expose?
> 3. You restart the service again and send one `GET /`. After the next scrape, what does a current-value query for `app_requests_total` return?

> [!check]- Answer & Why  
> **1.**
>
> 
>
```text
app_requests_total{method="DELETE",route="/jobs",status="200"} 1
app_requests_total{method="DELETE",route="/jobs",status="409"} 1
app_requests_total{method="GET",route="/",status="200"} 1
app_requests_total{method="GET",route="other",status="404"} 2
app_requests_total{method="POST",route="/jobs",status="201"} 2
app_jobs_waiting 1
```
>
> - The first `DELETE` found an empty list, so it got 409. A different status means a different series.
> - `/admin` and `/backup.zip` both map to `other`, so they share one series.
> - `GET /metrics` is not counted.
>
> **2.** Six: five counter series and one gauge series. `up` is created by Prometheus, not exposed by your service.
>
> **3.** Only the `GET`, `/`, `200` series, with value 1, plus the `job` and `instance` labels. The restart cleared memory. Series that disappeared from the page drop out of the current-value result, although their past samples remain stored.

> [!question] Transfer: a chatbot service  
> Two identical copies of a program that runs a language model sit behind one shared, load-balancing address, `chat:8000`. Prometheus scrapes only that address. A teammate proposes:
>
> - (a) a metric for total replies sent
> - (b) a metric for replies being generated right now
> - (c) a label on (a) holding the user's question text
>
> Successive scrapes of (a) read `500, 120, 503, 124`.
>
> Choose types for (a) and (b), judge (c), explain the readings, and fix the setup.

> [!check]- Answer & Why
>
> - **(a) Counter**, because replies accumulate. **(b) Gauge**, because the number rises when generation starts and falls when it ends.
> - **(c) Reject it.** Question text has practically unlimited values, so nearly every new question creates a new series. It can also contain private information.
> - **Readings:** each copy has its own memory and its own counter. The load balancer sends some scrapes to one copy (about 500) and some to the other (about 120). Prometheus stores them all as one series, because the name and labels are identical.
> - **Fix:** give each copy a reachable name and list both, for example `targets: ["chat-1:8000", "chat-2:8000"]`. The `instance` label then separates them into two series that each climb steadily.

---

### Retention Anchors

**Decision triggers**

- "Can this number go down while the program keeps running?" If yes, use a gauge. If no, use a counter.
- "Can I list every value this label could take?" If no, it does not belong in a label.

**Invariants**

- One series is one metric name plus one exact set of labels.
- The service keeps current values. Prometheus comes and reads them.
- Prometheus stores readings taken at scrape times, not individual requests.

**Error traps**

- Expecting a counter line before the first event.
- Using raw paths, user IDs or message text as labels.
- Scraping several copies through one shared address.
- Treating `up = 1` as proof that the whole service is healthy.

**Cleanup:** `docker rm -f app prom && docker network rm obs`

**Next:** ch06.it02 uses PromQL, Prometheus's query language, to turn these stored series into rates and combined views.
