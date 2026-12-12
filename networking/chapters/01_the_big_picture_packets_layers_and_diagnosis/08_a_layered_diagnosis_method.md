## A layered diagnosis method

### Advance Organizer

**Goal.** Turn a vague error report ("the site is down") into a ranked list of suspects, one cheap test at a time, and a written record of what each result rules in or out.

**You already have:**

- The skeleton of a web fetch (ch01.it06): resolve, connect, secure, request, respond, close. Each phase can fail on its own.
- Where you capture determines what you can see (ch01.it07).

**When to use this method.** Any time something that should work doesn't, or works slowly. The first move is the same each time: classify the symptom.

**Three symptom signatures:**

| Signature | What it looks like | What it tells you |
| --- | --- | --- |
| **Nothing arrives** | Timeouts, "site can't be reached", silence | A phase never completed, or a packet was dropped without a reply. |
| **Wrong thing arrives** | A reply comes, but it's the wrong address, a 404 or 500 error page, or a certificate for a different name | Someone answered. The path works at least up to the layer that produced the wrong content. |
| **Right thing arrives late** | Correct content, 12 seconds instead of 1 | Every phase worked, but time was spent somewhere. Find where. |

> [!question] Entry Prediction  
> Ana's laptop shows "This site can't be reached" for `portal.example.org`. Ana says other websites load fine. Ben, in the same room on the same network, opens the portal without trouble. A colleague says, "Always start at the physical layer: check the cable, then work upward."
>
> Predict: what is wrong with that advice for this report?

> [!check]- Answer & Why  
> Ana's other sites already load, so her laptop has a working connection and can resolve and fetch other names. Ben's success shows the server and the office path are fine for him. Walking to inspect a cable would therefore split nothing: both outcomes leave the same suspects.
>
> A fixed starting layer ignores evidence you already hold. The right start is the cheapest test whose result separates the remaining suspects. Here that is a question about the name `portal.example.org`, not about cables.

### Conceptual Why + Worked Example

Recall ch01.it01: a network is nodes and links running protocols. A failure means one node isn't keeping its side of an agreement, or a link or path isn't carrying packets. Layers let you ask *which* agreement broke.

**Three vocabulary items:**

- A **hypothesis** is a specific, testable claim about what is broken, for example "Ana's resolver (the DNS server her machine asks) doesn't know this name".
- A **discriminating test** is one whose possible outcomes point to *different* hypotheses. If every outcome leaves the suspect list unchanged, it isn't discriminating.
- **Negative evidence** is a result that counts *against* a hypothesis, including "the thing I feared would fail works fine". It is as valuable as a positive finding.

**Three ways to choose where to start:**

| Strategy | Start | Good when | Wasteful when |
| --- | --- | --- | --- |
| Bottom-up | Lowest layer, then upward | Symptoms suggest no connection at all | An error page already shows the application answered |
| Top-down | The application's own error message | A specific error text is in hand | The message is generic ("can't be reached") |
| Divide-and-conquer | A test in the middle that splits the stack | Symptoms are ambiguous | Rarely wasteful; it is a good default |

```mermaid
flowchart TD
  A["Error report"] --> B{"Symptom signature?"}
  B -->|"nothing arrives"| C["Suspects: resolve, connect, path"]
  B -->|"wrong thing arrives"| D["Someone answered: find the layer that produced the content"]
  B -->|"right thing, late"| E["Time each phase: find where time jumps"]
  C --> F["Pick the cheapest test that splits adjacent suspects"]
  D --> F
  E --> F
  F --> G["Record: what the result rules in and rules out"]
  G --> H{"One suspect left?"}
  H -->|"no"| F
  H -->|"yes"| I["Fix, then re-run the original failing action"]
```

**Worked example.** Report: Ana's laptop can't reach `portal.example.org`; other sites work for her; Ben's laptop reaches it. This pattern, "works from here, not from there", is differential diagnosis: you compare two cases and look for the difference that explains the different outcomes. The term is borrowed from medicine.

**Step 1: Rank hypotheses.** Rank by fit with the evidence, then by cost to check.

1. **H1:** Ana's resolver can't answer for this name (resolve phase).
2. **H2:** Ana's machine can't reach this server's address or port (connect phase).
3. **H3:** Failure in the secure phase. This is unlikely, because a secure-phase failure usually shows a certificate warning, not "can't be reached".
4. **H4:** Ana's laptop has no working connection at all. This is already *ruled out* by "other sites load", which is free negative evidence from the report itself.

**Step 2: Cheapest discriminating test.** `nslookup portal.example.org` on Ana's laptop. It asks only the resolve question, so it separates H1 from H2. The output format varies by operating system.

```
$ nslookup portal.example.org
Server:   198.51.100.7
Address:  198.51.100.7#53
** server can't find portal.example.org: NXDOMAIN
```

**Reading it.** `NXDOMAIN` means the resolver answered with a definite "no such name". The resolver was reachable (consistent with other sites working), but it doesn't know this name. This **rules in** H1 for Ana's resolver. It does **not** clear H2: the connect phase was never reached, so it is untested, not healthy.

**Step 3: Run the same test on Ben's laptop.**

```
$ nslookup portal.example.org
Server:   192.0.2.53
Name:     portal.example.org
Address:  203.0.113.10
```

The two machines use *different resolvers* (198.51.100.7 vs 192.0.2.53). That is the difference between the working and failing cases.

**Step 4: Confirm.** On Ana's laptop, ask Ben's resolver directly: `nslookup portal.example.org 192.0.2.53`. It returns `203.0.113.10`. The name is fine, and Ana's configured resolver is the culprit. After fixing her setting, re-run the original action (open the page) to confirm the user-visible symptom is gone.

**Ledger:**

| Hypothesis | Test | Result | Rules in / out |
| --- | --- | --- | --- |
| H4 no connection | Report: other sites load | Loads | Out |
| H1 resolver lacks name | `nslookup` on Ana | NXDOMAIN | In |
| H1 is Ana-specific | `nslookup` on Ben | Address returned | In (the resolvers differ) |
| H1 resolver is the cause | Ask Ben's resolver from Ana | Address returned | Confirmed |
| H2 connect | Not yet run | n/a | **Untested** |
| H3 secure | Not yet run | n/a | **Untested** |

### Faded Example

Report: "The portal loads, but takes about 12 seconds. Ben's takes 1 second." You run curl with timing variables, `curl -s -o /dev/null -w "%{time_namelookup} %{time_connect} %{time_appconnect} %{time_starttransfer} %{time_total}\n" https://portal.example.org/`. Each value is **cumulative** seconds since the start.

```
Ana: 0.012 0.040 0.110 11.900 12.000
Ben: 0.010 0.035 0.105  0.650  0.700
```

The columns map to phases: name lookup ends the resolve phase, `time_connect` ends the connect phase, `time_appconnect` ends the secure phase, and `time_starttransfer` is when the first byte of the response arrives.

**Step 1 (given).** Signature: right thing arrives late. Suspects are the phases; the method is to find where the time jumps.

**Step 2 (given).** Ana's connect phase took $0.040 - 0.012 = 0.028$ s, similar to Ben's.

> [!question]  
> Fill in the missing steps:
>
> 1. How long did Ana's secure phase take, and is it different from Ben's?
> 2. Which phase holds nearly all of the extra time?
> 3. Name which phases this *rules out* for Ana, and what you would test next to compare Ana and Ben in that region.

> [!check]- Answer & Why
>
> 1. Secure phase: $0.110 - 0.040 = 0.070$ s for Ana vs $0.105 - 0.035 = 0.070$ s for Ben. They are identical.
> 2. The wait for the first response byte: $11.900 - 0.110 = 11.790$ s for Ana vs $0.650 - 0.105 = 0.545$ s for Ben. That is where the 12 seconds went.
> 3. Resolve, connect, and secure all behaved normally, so they are ruled out *as the slow part*. The delay sits between "request sent" and "first byte back". It could be the server's processing for Ana's request, or a delay on the path that only affects Ana's request. Next, test whether the delay depends on *what* is requested, for example the same timing command for a trivial page, and on *who* asks (Ana vs Ben). Timing separates phases, but it cannot say whether the slow component is the server or the path. Another test must do that.

### Boundary Conditions & Failure Modes

**Where the method breaks, and what to do:**

- **Untested is not healthy.** When an early phase fails, later phases were never exercised. Record them as "untested", as in the ledger above.
- **The test may not use the real path.** `nslookup` asks its own question and may bypass the cache the browser uses. A browser may also go through different settings than curl. If the test and the real action disagree, find out why before trusting either.
- **One successful ping proves little.** A `ping` sends a small test message to an IP address and waits for an echo. Success shows that one kind of message reached that address and came back. It says nothing about name resolution, whether the server's port 443 accepts connections, the secure phase, or whether HTTP gives the right content. Some networks permit ping but drop other traffic. A *failed* ping is also weak evidence, since some hosts ignore echo requests by design.
- **Absence in a capture needs the right capture point.** From ch01.it07: not seeing a packet only counts as negative evidence if your capture point could have seen it.
- **Layers leak.** Heavy packet loss at a lower layer can look like "the page is slow" at the top. A symptom's layer is not always the fault's layer.
- **Multiple faults and intermittency.** Fixing one fault may reveal another. For intermittent faults, a single passing test proves little, so repeat it.
- **Don't confuse the bottom of the stack with "network is down".** Chapter 2 starts at the bottom: how bits travel over a medium, and how to test it. Here, treat the lowest layer as the question "does this machine have any working connection at all?".

**Source check.** The `-w` timing variables and `nslookup` output formats are documented in each tool's manual page (`man curl`, `man nslookup`). Output layout differs between systems [Unverified for your specific OS], so read your tool's own documentation before relying on a column.

### Exit Check (Unassisted Problem & Transfer)

> [!question]  
> **Unassisted problem.** Ben's laptop shows a certificate warning ("connection not private") for `portal.example.org`. Ana's laptop opens the same page normally.
>
> Write 3 ranked hypotheses, the single cheapest discriminating test, and what each outcome of that test would rule in and out. (A certificate is a signed statement that a server really is the named site; it has a validity period.)

> [!check]- Answer & Why  
> **Signature:** wrong thing arrives. Something answered, but its identity doesn't match, so resolve and connect worked to *some* machine.
>
> **Ranked hypotheses:**
>
> 1. Ben's laptop clock is wrong, so a valid certificate looks expired or not yet valid.
> 2. Something on Ben's path (a captive login page or a filtering device) is answering instead of the real server.
> 3. The server's certificate really has expired or has the wrong name. Ana's success makes this unlikely.
>
> **Cheapest test:** read the certificate details in the warning and compare the date on Ben's laptop with a trusted time.
>
> - If the warning says "expired/not yet valid" and the laptop's date is wrong, hypothesis 1 is **in**, and 2 and 3 are **out**.
> - If the clock is correct and the certificate names a different organization, hypothesis 2 is **in**.
> - If the clock is right and the certificate is the portal's own but expired, hypothesis 3 is **in**, though Ana's success contradicts it.
>
> The test is discriminating because each outcome points to a different suspect, and it takes under a minute.

> [!question]  
> **Novel transfer.** From home, `ssh admin@203.0.113.20` times out. From the office, it connects. From home, `ping 203.0.113.20` gets replies. Apply the method: what is the signature, what does the ping result rule in and out, and what would you test next?

> [!check]- Answer & Why  
> **Signature:** nothing arrives, for ssh only. SSH is a different application, but the method is the same.
>
> **Ping result:** the home machine has a working connection, and echo messages reach the server's address and return. This is negative evidence against "the address is unreachable from home" *for echo traffic*. It does **not** clear the ssh connection (port 22), which a ping never touches.
>
> **Differential:** the office works and home doesn't, so the difference is the client side or the path. [Inference] Something between home and the server, such as a firewall rule that drops port 22 from home addresses, fits "ping works, ssh silently times out". That is a guess until tested.
>
> **Next discriminating test:** try the same port from home to another host you know accepts it, or try a different port on this host. If port 22 fails everywhere from home, suspect the home network. If it fails only to this server, suspect that server or its rules.

### Retention Anchors

**Decision triggers**

- Report arrives → classify as *nothing arrives*, *wrong thing arrives*, or *right thing late*.
- Several suspects → pick the **cheapest test whose outcomes point to different suspects**.
- "Works from here, not from there" → list what differs (client settings, path, time) and test each difference.

**Invariants**

- Every test result goes in the ledger as rules in, rules out, or untested.
- Phases after a failure are untested, not healthy.
- A fix isn't done until the original failing action works.

**Error traps**

- Always starting at the cable (or always at the application) regardless of evidence.
- "Ping works, so the network is fine."
- Treating a missing packet as proof when the capture point couldn't see it.
- Trusting a test that doesn't follow the same path as the real action.
