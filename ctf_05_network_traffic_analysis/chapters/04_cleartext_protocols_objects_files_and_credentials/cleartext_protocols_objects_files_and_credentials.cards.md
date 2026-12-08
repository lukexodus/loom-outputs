---
deck: Learning::ctf_05_network_traffic_analysis
tags: [weave, ch04]
status: draft
---

Q: [Ch4 / HTTP object export] A response carries `Content-Encoding: gzip`. Why won't the exported file size match `Content-Length`?
A: `Content-Length` counts the encoded bytes sent on the wire, not the decoded object.
Extra: The body on the wire and the object on disk are different things, so expect a mismatch.

---

Q: [Ch4 / HTTP object export] Why does a `Transfer-Encoding: chunked` response have no `Content-Length`, and why are wire bytes larger than the file?
A: The length isn't known up front, so the body is framed in chunks, each with a size line and CRLF overhead.
Extra: Reassembly strips that framing, so the file is smaller than the wire total.

---

Q: [Ch4 / HTTP object export] Follow Stream shows a large server-to-client body. Why is saving those bytes not the same as the file?
A: Follow Stream shows raw wire bytes, including headers and any chunk or compression wrapping, while the file is the decoded body.
Extra: The dissector's export removes the wrapper, and Follow Stream does not.

---

Q: [Ch4 / HTTP object export] An exported file won't open. What do you read first?
A: `Content-Encoding` and `Transfer-Encoding` on the response.
Extra: These two headers explain most wrapper problems, so check them before reaching for other tools.

---

Q: [Ch4 / HTTP object export] The protocol hierarchy shows `http` and one big server-to-client stream. What is the next move?
A: List the request/response pairs, then export the objects.
Extra: Listing first tells you how many files to expect, which you need later to spot a gap.

---

Q: [Ch4 / HTTP object export] Why can the exporter silently fail to write an object that is clearly in the capture?
A: Export runs the dissector, so it can't write what the dissector can't reassemble, such as truncated, encrypted, or undecoded-port traffic.
Extra: A missing export file means the object wasn't reassembled, not that the bytes aren't in the pcap.

---

Q: [Ch4 / HTTP headers] Why is a filter like `Transfer-Encoding == "chunked"` fragile?
A: The header value may carry other tokens, so exact equality can miss a response that is in fact chunked.
Extra: Use a contains or token-aware match instead.

---

Q: [Ch4 / HTTP headers] A response has `Content-Type: application/zip` and `Content-Encoding: gzip`. What does `Content-Type` describe?
A: The object itself, the zip, not the gzip wrapper around it.
Extra: Decode the wrapper first, then judge the file by `Content-Type`.

---

Q: [Ch4 / HTTP objects] You export a `.gz` file. Is it automatically a decoding failure?
A: No. Check the headers: a legitimate `.gz` download is itself the object, and no `Content-Encoding` has failed.
Extra: A `.gz` is a decoding failure only if the headers say the wrapper should have been removed.

---

Q: [Ch4 / HTTP sessions] Why can analysing one request in isolation mislead you?
A: A `Cookie` header, or an earlier `Set-Cookie`, ties the request to a session whose other requests explain it.
Extra: Follow the cookie back to the response that set it before judging the request.

---

Q: [Ch4 / Evidence handling] Why hash the pcap first and keep it read-only?
A: It pins the evidence, so every later finding can be tied to a known, unmodified file.
Extra: A hash taken after you've touched the file proves nothing.

---

Q: [Ch4 / Carving] Export produced fewer files than there were big server-to-client streams. What do you do?
A: Carve the missing stream by hand.
Extra: The gap between streams seen and files exported is the signal that the exporter skipped something.

---

Q: [Ch4 / Carving] Carved stream bytes begin with `HTTP/` instead of a file magic. Where do you cut?
A: At the first `0d0a0d0a`, with the body starting at `sep + 4`.
Extra: The headers end at the first blank line, so everything before it is not part of the file.

---

Q: [Ch4 / Carving] Why search for the first `\r\n\r\n` rather than the last?
A: Binary bodies can contain that byte sequence by chance, so the last match can fall inside the body and cut it short.
Extra: Only the first blank line is guaranteed to be the header/body boundary.

---

Q: [Ch4 / Carving] Why is a hard-coded offset from a previous capture (100 for a PNG, 106 for a ZIP) wrong?
A: Header length varies per response, so each capture has its own boundary.
Extra: Find the separator in the bytes in front of you every time.

---

Q: [Ch4 / Carving] What check comes before opening any carved file?
A: Compare `len(body)` to `Content-Length`.
Extra: A mismatch means the carve is incomplete or mis-cut, and no viewer can fix that.

---

Q: [Ch4 / Carving] `file` calls your carved PNG a valid PNG. Does that prove it's complete?
A: No. `file` checks only the start of the file, and it accepted a PNG with a hole in it.
Extra: Only a full format parse proves completeness.

---

Q: [Ch4 / Carving] You're about to edit the carve offset a third time. What's the right move?
A: Stop and re-triage: check byte counts and the encoding headers.
Extra: Repeated offset edits mean the model of the stream is wrong, not the number.

---

Q: [Ch4 / Carving] Why do `chunked` and `gzip` bodies break a naive slice at the boundary?
A: The bytes after the header are chunk framing or a compressed stream, not the final file, so `Content-Length` and the slice don't match the file.
Extra: Decode the transfer and content encodings before comparing lengths or checking magic.

---

Q: [Ch4 / FTP] A server replies `227 Entering Passive Mode (192,168,1,5,19,137)`. What data port do you look for?
A: 5001, from 19 × 256 + 137.
Extra: The last two numbers are the high and low bytes of the port.

---

Q: [Ch4 / FTP] Why does an FTP session need two sets of sequence numbers?
A: Commands and the file transfer travel on two separate TCP connections, each with its own numbering.
Extra: Reassemble each stream on its own, and don't mix numbering across them.

---

Q: [Ch4 / FTP] How do you find the data stream when the control channel only names a port?
A: Look for the SYN to that port.
Extra: The data connection is a fresh TCP handshake, and its SYN marks the stream start.

---

Q: [Ch4 / FTP] In active mode, what does the `PORT` command name, and who opens the data connection?
A: It names the client's port, and the server connects out to it.
Extra: Active mode swaps the usual roles, so look for a server-initiated SYN.

---

Q: [Ch4 / Telnet] Why does following a Telnet stream in both directions double each character you typed?
A: The server echoes input back, so both the typed character and its echo appear.
Extra: Read one direction only, such as client to server for keystrokes.

---

Q: [Ch4 / Telnet] When rebuilding a Telnet session from packets, why drop packets led by `0xff`?
A: `0xff` begins option negotiation, which isn't user data.
Extra: Drop those packets, then join the remaining bytes for the readable session.

---

Q: [Ch4 / Mail credentials] What does a base64 `AUTH PLAIN` blob decode to?
A: NUL, username, NUL, password.
Extra: The NUL bytes are the field separators, so split on them to read the credentials.

---

Q: [Ch4 / Mail credentials] Server `334` challenges appear in a login exchange. What do they decode to?
A: `Username:` and `Password:`, the prompts, so the client's replies that follow are the credentials.
Extra: Decode each reply in order and pair it with its challenge.

---

Q: [Ch4 / TCP reassembly] Why can you skip retransmission overlap when joining a stream?
A: Sequence numbers are byte offsets, so overlapping bytes land at the same position and can be skipped.
Extra: Place bytes by offset instead of concatenating packets.

---

Q: [Ch4 / tshark] `ftp.*` and `smtp.*` fields come back empty for traffic you know is FTP or SMTP. Why, and what's the fallback?
A: Tshark picks dissectors by port number, so a non-standard port isn't decoded. Fall back to ranking streams and checking the first bytes.
Extra: Empty fields mean the dissector wasn't applied, not that the protocol is absent.

---

Q: [Ch4 / Timed drill] Your export comes back empty. What does that mean?
A: The exporter failed, so go back to re-triage.
Extra: An empty export is evidence about the tool, and the capture can still hold files.

---

Q: [Ch4 / Timed drill] How do you detect that an extraction is incomplete?
A: Count what the control channel or filter promised, then count what the exporter delivered. A gap means carve.
Extra: The promised count comes from the traffic itself, not from the tool.

---

Q: [Ch4 / Timed drill] At minute 5 you have no HTTP or FTP objects. What's the rule?
A: Return to the protocol hierarchy.
Extra: A time box stops you from digging deeper into a wrong assumption about the protocol.

---

Q: [Ch4 / Timed drill] Why write the pass condition before running the extraction?
A: It stops you from judging the result by what it happens to look like.
Extra: A condition set in advance can't be bent to fit the output.

---

Q: [Ch4 / Timed drill] A file's extension says one thing and its magic bytes say another. Which wins?
A: The magic bytes.
Extra: Labels and names are claims, and a hash helps only when you have something to compare it to.

---

Q: [Ch4 / Timed drill] Why is the script, not the file, the deliverable of a drill?
A: A script makes the next capture a one-line rerun.
Extra: The file serves one capture, and the script serves every capture like it.

---

Q: [Ch4 / Timed drill] The data stream's command text reads `SIZE q.exe`, and you were matching `RETR`. What went wrong?
A: The filter assumed the retrieval command, so it missed the stream.
Extra: Match on what the stream actually shows, and don't assume the command you expect.

---

Q: [Ch4 / Timed drill] A carved filename contains `&`. What goes wrong when typed unquoted in a shell?
A: The shell treats `&` as a control operator and splits or backgrounds the command, so the name is mangled.
Extra: Quote every filename that comes from capture data.

---

Q: [Ch4 / Safety] You've carved an `.exe` sample. Do you run it to see what it does?
A: Never.
Extra: Identify and verify it from bytes and hashes, and don't execute carved samples.

---

Q: [Ch4 / Written verdict] What three things does the verdict template require you to state?
A: The protocol, where the file lives (stream N or object list), and the checks it passed with the sha256.
Extra: The template makes the verdict reproducible by someone who wasn't there.
