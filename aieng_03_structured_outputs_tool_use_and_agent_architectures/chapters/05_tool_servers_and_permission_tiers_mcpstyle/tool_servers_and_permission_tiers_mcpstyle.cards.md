---
deck: Learning::aieng_03_structured_outputs_tool_use_and_agent_architectures
tags: [weave, ch05]
status: draft
---

Q: [Tool Protocol / Roles] The model writes text asking for a tool. Which component decides whether that call is actually carried to a server?
A: The host.
Extra: The host owns the conversation and the loop. The protocol runs no agent loop, and the model never talks to a server directly.

---

Q: [Tool Protocol / Credentials] A tool server holds a backend API key. What must be true for the key to stay out of the model's message list?
A: The server never writes it into a reply, and nothing else in the run can read it.
Extra: Process separation protects nothing if another tool can read the server's config or environment.

---

Q: [Tool Protocol / Credential vs Permission] A `delete_record` server hides its database password from the model. Why can the delete still be unsafe?
A: Hiding the credential does not decide whether this call is permitted.
Extra: The model can use the server's authority without ever seeing the secret.

---

Q: [Tool Protocol / stdio] You add a debug `print()` to a stdio tool server and the client starts failing to parse. What is the fix?
A: Send logs to `stderr`, keeping `stdout` for protocol messages only.
Extra: The client reads each line on `stdout` as a protocol message.

---

Q: [Tool Protocol / Lost Reply] A write call was sent but no reply arrived. What should you do before retrying?
A: Read the state to find out whether the write happened.
Extra: A missing reply means the outcome is unknown, not that the write failed.

---

Q: [Discovery / Statelessness] A server saves client capabilities from one request and reuses them for the next one on the same pipe. Why is this wrong?
A: A shared pipe does not imply a shared conversation, so capabilities must be read from the current request.
Extra: Under the 2026-07-28 revision, every request states its own version and client capabilities, with no `initialize` handshake to expect.

---

Q: [Discovery / `server/discover`] Who is obliged to do what with `server/discover`?
A: The server must provide it, while the client may choose whether to call it.
Extra: A server cannot assume discovery happened before a tool call arrives.

---

Q: [Discovery / `ttlMs`] You want clients to treat your tool list as fresh for 5 minutes. What value goes in `ttlMs`?
A: `300000`.
Extra: The unit is milliseconds, and the value is a freshness hint rather than a guarantee.

---

Q: [Discovery / Cache Scope] Your tool list differs by caller. How must its cache scope be marked?
A: `private`.
Extra: A shared cache could otherwise serve one caller's list to another.

---

Q: [Discovery / Advertised vs Enforced] Your tool's schema caps `limit` at 100, yet a call arrives with 10000. What must stop it?
A: Validation inside the server's call handler.
Extra: An advertised schema describes what you want. It does not force the sender to comply.

---

Q: [Server Build / Schema Source] Why generate the advertised schema and the enforced schema from one definition?
A: So the two cannot drift apart.
Extra: Drift means the model is told one contract while the server applies another.

---

Q: [Errors / Bad Arguments] The tool exists, but the model's arguments break its `inputSchema`. Which error channel do you use?
A: A tool result with `isError: true` and a message saying how to fix the call.
Extra: The model needs that detail to repair its next attempt.

---

Q: [Errors / Unknown Tool] A call names a tool the server does not have. Result error or protocol error?
A: Protocol error, `-32602`.
Extra: No tool was reached, so there is no tool outcome to report.

---

Q: [Errors / Server Fault vs Tool Failure] How does a crash from a bug in your server differ in reporting from a reached tool whose backend cannot deliver?
A: The server bug is protocol error `-32603`, and the undelivered tool work is a result with `isError: true`.
Extra: Ask whether the protocol machinery broke or the tool ran into a problem it can describe.

---

Q: [Errors / Retry Safety] A result has `isError: true`. Why is that not enough to justify retrying?
A: The flag does not say whether an effect occurred or whether repeating it is safe.
Extra: Judge from the specific failure and the operation's idempotency guarantee.

---

Q: [Results / `structuredContent`] How does MCP `structuredContent` differ from LLM structured output in who produces it?
A: Your server code produces and validates `structuredContent`, while the model produces structured output.
Extra: On success, `structuredContent` must fit the tool's `outputSchema`.

---

Q: [State Handles / No Logins] A server has no user logins. What two properties must its state handles have, given that holding one grants access?
A: Random and short-lived.
Extra: With verified callers, check ownership of the handle on every call instead of trusting possession.

---

Q: [Pausing for Input / Sealed State] A sealed `requestState` cannot be edited. Why must it still be bound to caller, request and expiry, with single use enforced in storage?
A: A valid seal can be copied and replayed.
Extra: Sealing detects tampering, not reuse.

---

Q: [Pausing for Input / Seal Limits] A `requestState` seal verifies. What does this say about who supplied the accompanying `inputResponses`?
A: Nothing.
Extra: A seal protects integrity. It gives neither secrecy nor proof of who answered.

---

Q: [Pausing for Input / Write Timing] Why should a tool write nothing before returning `input_required`?
A: The retry may never come.
Extra: An early write would leave a partial effect that no later call completes or undoes.

---

Q: [Pausing for Input / Multiple Rounds] Round two needs an answer given in round one. Where should the server make sure it is?
A: Inside `requestState`.
Extra: Do not expect the client to resend earlier answers.

---

Q: [Pausing for Input / External Commit] Why is a local unique key insufficient when the commit calls an outside payment service?
A: It cannot tell you or control what happened at the remote service.
Extra: Use a journal and a stable idempotency key, and reconcile unknown outcomes before retrying.

---

Q: [Permission Tiers / Assignment] One `manage_file` tool accepts both `read` and `delete` actions. Which action sets its tier?
A: `delete`, the worst accepted argument.
Extra: Splitting the tool lets the read path be granted without destructive power.

---

Q: [Permission Tiers / General Tools] You are asked to assign a tier to a `run_sql` tool that accepts any statement. What should you do first?
A: Narrow it to the specific operations the task needs.
Extra: A general-purpose tool's worst case is too broad for a tier to mean much.

---

Q: [Permission Tiers / Hidden Tools] A tool is left out of the list for a run. Why must the call handler still refuse it?
A: It can still be requested by name.
Extra: The list is a menu. Every route to a side effect must pass the gate.

---

Q: [Permission Tiers / Destructive Grants] A task holds a write grant and the model calls a destructive tool. What is required before it runs?
A: A grant naming that destructive tool, plus approval.
Extra: Write access does not imply destructive access.

---

Q: [Permission Tiers / Self-Approval] The model calls a tool with `"approved": true` in its arguments. How should the server treat this as authority?
A: As no authority at all.
Extra: Rights come from launch settings or verified identity, and the model writes nothing that widens permission.

---

Q: [Permission Tiers / Testing Refusals] A forbidden write returns an error in your test. What else must the test check?
A: That the stored data is unchanged.
Extra: Code can perform the effect and then report a failure.

---

Q: [Annotations / Trust] An unverified server marks a tool `readOnlyHint: true`. What should your client assume?
A: It writes and is unsafe to repeat.
Extra: A wrong trusted label can skip approval and allow free retries, duplicating a write with no error.

---

Q: [Annotations / Direction] In which direction may a server's hint change your client's policy?
A: Only toward stricter.
Extra: A claim of danger can add caution, but a claim of safety cannot grant permission.

---

Q: [Annotations / Enforcement] Listing a tool as `read` in your client vs giving its database connection a read-only role: which prevents database writes?
A: The read-only database role.
Extra: The list only changes how your client calls the tool, and the role protects only that database.

---

Q: [Prompt Injection / Confused Deputy] A web page the agent reads says to email a private file, and the agent does it. What makes the agent a confused deputy?
A: It used its own authority for a stranger's purpose.
Extra: A firm system prompt lowers the odds but does not close this path.

---

Q: [Prompt Injection / Read-Only Leak] A run can read private data and fetch any URL, but cannot write. How can injected text still leak the data?
A: It gets the model to put the data into a requested address.
Extra: An outbound read is still an outbound channel.

---

Q: [Prompt Injection / Trusted Server] An honest, trusted server returns a customer's support ticket. Why treat the ticket text as untrusted?
A: A stranger could have written it.
Extra: Trust in the delivery mechanism does not transfer to the content.

---

Q: [Prompt Injection / Breaking the Path] An agent must read private data and untrusted email, and must keep its ability to send. What control still breaks the leak path?
A: Hold every outbound action for informed human approval.
Extra: The approver must be able to see what is being sent and where.

---

Q: [Server Build / Audit] A call is refused at the permission gate. Should it get an audit row?
A: Yes, one row, like every other incoming message.
Extra: Refusals can reveal probing, injection or a misconfigured client.

---

Q: [Server Build / Log Order] Why log a call before acting on it?
A: So a crash during the action still leaves evidence that it was attempted.
Extra: Logging only after success loses the cases most in need of investigation.

---

Q: [Server Build / Looped Calls] Each call is permitted, but the model can repeat it in a loop. What additional control is needed?
A: A rate limit.
Extra: Permission decides whether an action is allowed, not how often.

---

Q: [Server Build / Type Validation] A Python validator accepts `True` as a quantity because it passes `isinstance(value, int)`. What is the fix?
A: Reject `bool` explicitly before accepting integers.
Extra: `bool` is a subclass of `int` in Python.

---

Q: [Server Build / Dispatch] A handler checks for `read` and `update`, and its `else` branch deletes. What should the fallback do instead?
A: Refuse the call.
Extra: An unexpected action must never select a side effect by elimination.

---

Q: [Server Build / Ownership Order] Why check ownership before returning a stored result for a repeated request?
A: Otherwise another caller could obtain the owner's result.
Extra: Idempotency lookup is still a data read and needs authorization.

---

Q: [Server Build / Replay Order] Why look up the stored result before applying the business rule?
A: So a retry of a successful write gets its original result, even though that write changed the state.
Extra: Rechecking the rule first could wrongly reject the retry, for example as "already closed".
