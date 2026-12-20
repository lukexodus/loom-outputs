---
deck: Learning::c_posix_systems_programming
tags: [weave, ch08]
status: draft
---

Q: [Ch08 / TCP Sockets] Why does `accept` return a new descriptor instead of reusing the listening one?
A: The listening descriptor stands for the service, while the new descriptor stands for one connection with one peer.
Extra: This keeps `lfd` free to accept the next client, and closing `cfd` ends only that connection.

---

Q: [Ch08 / TCP Sockets] A server loop calls `read(lfd, ...)` and gets nothing useful. What is the root cause?
A: The listening socket has no peer. Data flows only on the descriptor `accept` returned.
Extra: Fix: call `read` and `write` on `cfd`, and use `lfd` only for `accept`.

---

Q: [Ch08 / TCP Sockets] Contrast the client and server call sequences. Why does the client never `bind` or `listen`?
A: A client initiates, so it only needs `socket` then `connect`. `bind` and `listen` exist to receive inbound connections.
Extra: `connect` is what establishes the connection, so the client needs no fixed local address.

---

Q: [Ch08 / TCP Sockets] Why does a missing `htons` on the port compile, run, and fail quietly?
A: `sin_port` is just a 16-bit integer field, so the compiler can't tell host order from wire order. On a little-endian host the bytes go out swapped, which names a different port.
Extra: This is byte-addressed memory (`ch00.it02`) seen from the network side.

---

Q: [Ch08 / TCP Sockets] Contrast `htonl` with `inet_pton` when filling `sin_addr`. When do you use each?
A: `htonl` converts a 32-bit number already in host order. `inet_pton` parses dotted text and writes the address already in wire order.
Extra: Applying `htonl` to `inet_pton` output would swap the bytes a second time.

---

Q: [Ch08 / TCP Sockets] `read` on a connection returns `0`. What should the handler do, and why isn't this an error?
A: Treat it as the peer closing: finish up and `close(cfd)` once. A `0` return means orderly end of stream, not failure.
Extra: Errors are reported as `-1` with `errno`, so `0` and `-1` are distinct outcomes (EOF from `ch07.it01`).

---

Q: [Ch08 / TCP Sockets] What is the long-run symptom of a server that forgets `close(cfd)`, and why does it appear?
A: Each finished client permanently consumes one descriptor from the process's limited table. Eventually `accept` fails.
Extra: Accepted descriptors must be closed exactly once, because a double close risks hitting a reused fd number.

---

Q: [Ch08 / TCP Sockets] A normal user's `bind` to port 80 fails. Why, and what is the usual development fix?
A: Ports below 1024 are privileged, so `bind` fails with a permission error. Use a port of 1024 or above.
Extra: This failure is not a bug in your `sockaddr_in` setup.

---

Q: [Ch08 / Framing] Why must a TCP protocol carry message boundaries inside the data itself?
A: TCP is a boundary-free byte stream, so the number of `send` calls does not determine how `recv` chunks the bytes. The receiver can only learn where a message ends from the data.
Extra: This causal chain is why a length prefix or a delimiter is needed.

---

Q: [Ch08 / Framing] Contrast `SOCK_STREAM` with datagram sockets on boundaries and reliability.
A: Datagram sockets preserve message boundaries but not reliability. TCP streams are reliable and ordered but have no boundaries.
Extra: The framing and accumulation-buffer model applies to the stream case only.

---

Q: [Ch08 / Framing] A single `recv` returns half a frame. What structure and loop does the receiver need?
A: An accumulation buffer (`buf` plus `len`) to hold partial data, and a drain loop that extracts complete frames until none remain.
Extra: A single `recv` may also deliver several frames, so one parse per `recv` is wrong.

---

Q: [Ch08 / Framing] The reader's `next` returns `0`. What does that mean and what does the caller do?
A: It means no complete frame yet. The caller stops draining and `feed`s more bytes after the next `recv`.
Extra: `1` means a frame is ready and `-1` means an illegal length, which is a protocol error.

---

Q: [Ch08 / Framing] Why must the decoded length be bounded before it is used for a copy, `malloc`, or wait target?
A: The length comes from the peer, so an unvalidated value can overflow the buffer or force a huge allocation or an endless wait.
Extra: Reject over-limit lengths with `-1`, never "clamp and continue".

---

Q: [Ch08 / Framing] After extracting a frame, why `memmove` rather than `memcpy` to shift leftover bytes, and when is `len` updated?
A: The leftover region overlaps the consumed frame, and `memcpy` has undefined behavior on overlap. Update `len` after the move size is computed.
Extra: Updating `len` first would corrupt the size of the move.

---

Q: [Ch08 / Framing] EOF arrives while `len > 0` in the accumulation buffer. How should this be classified?
A: As a truncated frame, which is an error. A clean finish is EOF with an empty buffer.
Extra: This is why the EOF check must consult the buffer state rather than only the `read` result.

---

Q: [Ch08 / Framing] How does newline-delimited framing differ from length-prefix, and what problem do they share?
A: A delimiter scheme scans the accumulation buffer for the delimiter instead of decoding a header. Both still need a maximum size, which is the maximum line length in the delimiter case.
Extra: Without that bound, a peer that never sends the delimiter grows the buffer without limit.

---

Q: [Ch08 / Nonblocking] Why does one silent client stall every other client in a single-flow blocking server?
A: The blocking `read` suspends the only flow of execution, so control never returns to `accept` for the next client.
Extra: This is the failure that `O_NONBLOCK` and the epoll loop are built to remove.

---

Q: [Ch08 / Nonblocking] A nonblocking `read` returns `-1` with `EAGAIN`. How should the program treat it?
A: As a normal "not ready now, try later". Move on and do not tear down the connection.
Extra: Only `errno` values outside the known not-ready set mean the connection is truly broken.

---

Q: [Ch08 / Nonblocking] Does `O_NONBLOCK` make data arrive faster? What does it actually change?
A: No. It changes only whether you are suspended while waiting. The data arrives at the same time either way.
Extra: This refutes the "nonblocking means faster" misconception.

---

Q: [Ch08 / Nonblocking] A descriptor is "ready" for reading. Why doesn't that mean the full message has arrived?
A: Ready means the next call won't suspend you, and it may return only a few bytes (or EOF). The framing layer decides completeness.
Extra: Readiness is about the call, and completeness is about the protocol.

---

Q: [Ch08 / Nonblocking] A nonblocking `write` returns a short count or `EAGAIN` because the send buffer is full. What must the program do?
A: Remember which bytes are still unsent, because the kernel will not hold them for you.
Extra: Per-connection pending-output state is what the epoll unit stores in the struct.

---

Q: [Ch08 / Nonblocking] Why is polling nonblocking calls in a tight loop not a real solution?
A: Nothing suspends, so the loop spins at 100% CPU while idle.
Extra: A kernel-assisted wait (epoll) fills this gap by sleeping until some descriptor is ready.

---

Q: [Ch08 / epoll] `epoll_wait` returns an event for a socket. What does it tell you, and what does it not?
A: Only that the descriptor is ready. It carries no data, so you still must `read` or `write`.
Extra: Treating the event as the data is a common misunderstanding.

---

Q: [Ch08 / epoll] Why does per-event handler state belong in the connection's `struct` rather than local variables?
A: Handlers return after each event, so locals vanish while the connection continues across many events.
Extra: The accumulation buffer, pending output, and fd all live in `struct conn`.

---

Q: [Ch08 / epoll] Why is registering the address of a stack-allocated `struct conn` in `data.ptr` a bug?
A: The pointer must outlive its registration, and a stack object dies when the function returns, leaving epoll holding a dangling pointer.
Extra: Heap-allocate the struct, and free it only after `EPOLL_CTL_DEL`.

---

Q: [Ch08 / epoll] A `send` came up short and bytes remain buffered. How must the epoll interest change, and why?
A: Switch interest from `EPOLLIN` to `EPOLLOUT`. Interest should match the buffer: pending bytes mean wait for writability.
Extra: Leaving `EPOLLIN` set while output is pending lets the buffer grow while it can't drain.

---

Q: [Ch08 / epoll] What must a handler do right after `conn_close(ep, c)`, and why?
A: Return immediately without touching `c`, because the struct has been destroyed.
Extra: One creator (`conn_new`) and one destroyer (`conn_destroy`) keep the lifetime simple.

---

Q: [Ch08 / epoll] `epoll_wait` returns `-1` with `EINTR`. What is the correct response?
A: Retry the wait. A signal interrupted the call, but the loop and its connections are fine.
Extra: Treating `EINTR` as fatal would kill a healthy server on any signal delivery.

---

Q: [Ch08 / epoll] Why must the accepted socket be explicitly set `O_NONBLOCK`?
A: You cannot rely on inheriting it from the listener, and a blocking accepted socket reintroduces the stall problem.
Extra: Set the flag with `fcntl(F_GETFL)` then `F_SETFL` using `flags | O_NONBLOCK`.

---

Q: [Ch08 / Edge-Triggered] Why can an `EPOLLET` connection stall forever if the handler reads only part of the available data?
A: Edge-triggered reports changes, not leftovers. Unread bytes cause no new change, so no new event, and the client sits stalled.
Extra: With no EOF either, the connection is never torn down.

---

Q: [Ch08 / Edge-Triggered] What two conditions must hold for edge-triggered mode to work, and what happens if either is dropped?
A: Descriptors must be nonblocking and every event must be drained fully. Otherwise the loop hangs on a blocking read or stalls on leftovers.
Extra: The drain loop runs `read` until `-1`/`EAGAIN`, retries on `EINTR`, and treats `0` as peer finished.

---

Q: [Ch08 / Edge-Triggered] `EPOLLRDHUP` fires, hinting the peer sent FIN. Why not tear down immediately?
A: Unread bytes may still be buffered. Drain first, then tear down.
Extra: The hint is early, so closing at once could lose the final data.

---

Q: [Ch08 / Edge-Triggered] What is the correct teardown order and why does it matter?
A: `EPOLL_CTL_DEL`, then `close`, then `free`, and never touch `c` afterwards. Deregistering first keeps epoll from reporting a pointer that is about to die.
Extra: `close` before `DEL` also invites use of a stale fd number.

---

Q: [Ch08 / Edge-Triggered] Why is an explicit `EPOLL_CTL_DEL` safer than relying on `close` to remove the registration?
A: `close` removes the registration only when it closes the last fd for that socket. With `dup`, `fork`, or a missing `FD_CLOEXEC` another fd keeps it alive.
Extra: Then events keep arriving carrying a freed `data.ptr`.

---

Q: [Ch08 / Edge-Triggered] While iterating `evs[]`, why is freeing a connection other than the current event's dangerous?
A: A later entry in the same batch may reference it, so you would dereference a freed pointer.
Extra: Free only the connection whose event you are handling.

---

Q: [Ch08 / Edge-Triggered] A hard read error path skips teardown. What exactly leaks?
A: Both the file descriptor and the heap-allocated `struct conn`.
Extra: This is why every close path must go through the single `conn_close` route.

---

Q: [Ch08 / Edge-Triggered] A connection struct referenced only from inside epoll shows up in a leak report. Why is it reported as a direct leak?
A: Leak tools can't see pointers stored inside the kernel's epoll structure, so no user-visible pointer remains to the block.
Extra: LSan or Valgrind at exit plus `/proc/PID/fd` counts expose such leaks.

---

Q: [Ch08 / Edge-Triggered] The listener stays level-triggered, yet its accept loop still runs until `EAGAIN`. What does that discipline buy?
A: It handles every pending connection in one pass and keeps the same drain habit as the connection handlers.
Extra: It also means the code stays correct if the listener is later made edge-triggered.

---

Q: [Ch08 / Audit] How would you check that a running event-loop server leaks no descriptors after clients disconnect?
A: Compare the fd count in `/proc/PID/fd` before and after the clients connect and leave, and use Valgrind `--track-fds` for leftover sockets at exit.
Extra: A count that climbs with each disconnect points to a skipped `close` or teardown path.
