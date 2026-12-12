## HTTP messages: request/response anatomy and framing

### Advance Organizer

**Where you are.** This is the first unit of Chapter 13. The layers below it are in place: frames carry packets, packets carry TCP segments, and TCP gives the application a reliable stream of bytes. TLS may sit on top of that stream. HTTP is the application-layer language spoken over it.

**Three refreshers.**

- *Text as bytes and framing (ch00.it05):* text is just bytes, and a receiver finds where one message ends by a delimiter, a length prefix, or a fixed size.
- *Sockets API (ch09.it01):* `recv(fd, n)` hands your program up to `n` bytes, possibly fewer.
- *TLS record layer (ch12.it08):* TLS wraps bytes in typed, length-prefixed records, and after decryption your program again sees a plain byte stream.

**The problem this unit solves.** TCP does not mark where one message ends (see ch08.it01: a byte stream with no message boundaries). A web client and server therefore need an agreed byte layout that says three things: what is being asked or answered, extra details about it, and exactly where the message ends. HTTP/1.1 is that layout. It is plain ASCII text, so you can type a request by hand and read a response with your own eyes.

**Vocabulary.** A *parser* is code that reads raw bytes and splits them into meaningful named pieces. A *header* is one line of the form `name: value` that describes the message. A *body* is the payload bytes that follow the headers.

> [!question] Entry Prediction  
> A server sends a 52-byte HTTP response. Your client calls `recv(4096)` once. Which is most likely, and what would you need to know before treating the bytes as a finished message?  
> (a) Exactly 52 bytes, because the server sent one message.  
> (b) Between 1 and 52 bytes, with no guarantee it is everything.
>
> > [!check]- Answer & Why  
> > (b). TCP delivers a byte stream, not messages. The 52 bytes may arrive in several segments, and `recv` returns whatever has arrived so far, up to the size you asked for. Your code has to decide for itself that it holds a whole message. To do that it needs (1) a way to find where the headers end and (2) a rule for how many body bytes follow. This unit teaches both.

### Concrete-to-Abstract Model

#### Concrete: real bytes

A request typed by hand, with `\r\n` standing for the two bytes CR (`0d`) and LF (`0a`):

```
GET /hello.txt HTTP/1.1\r\n
Host: example.org\r\n
Connection: close\r\n
\r\n
```

That is 65 bytes: 25 for the first line, 19 for each header line, and 2 for the blank line. The first word, `GET`, is the *method*. What each method means is the next unit's topic. Here it is just the word that starts the line (`47 45 54 20` in hex, which is G, E, T, space). `Connection: close` is another header. For now, read it as "close the connection when you finish replying", and a later unit explains why that matters.

The matching response:

```
HTTP/1.1 200 OK\r\n
Content-Length: 13\r\n
\r\n
Hello, world!
```

Here is every byte range:

| Offsets | Bytes | Role |
| --- | --- | --- |
| 0–14 | `HTTP/1.1 200 OK` | **status line** (version, number, reason text) |
| 15–16 | `0d 0a` | CRLF ends the status line |
| 17–34 | `Content-Length: 13` | one header: name, colon, value |
| 35–36 | `0d 0a` | CRLF ends the header line |
| 37–38 | `0d 0a` | **blank line**: the header section is over |
| 39–51 | `Hello, world!` | **body**, 13 bytes |

The request's first line is a **request line**, laid out as `method SPACE target SPACE version`. The response's first line is a **status line**, laid out as `version SPACE number SPACE reason`. The number's meaning is for a later unit, and the reason text is just for humans.

#### Representational: how the parser decides where the message ends

The headers are delimited by CRLF. The body is a different matter, because a body can contain any bytes, including CRLF, so a delimiter would need escaping. HTTP/1.1 instead gives the parser a rule for sizing the body, applied in this order:

```mermaid
flowchart TD
  A["Found CRLF CRLF: header section complete"] --> B{"Transfer-Encoding: chunked present?"}
  B -- yes --> C["Read chunks: size in hex, CRLF, that many data bytes, CRLF. Stop at a chunk of size 0"]
  B -- no --> D{"Content-Length present?"}
  D -- yes --> E["Read exactly that many body bytes"]
  D -- no --> F{"Is this a request or a response?"}
  F -- request --> G["Body length is 0"]
  F -- response --> H["Read until the peer closes the TCP connection"]
```

**Chunked encoding** exists for a server that starts sending before it knows the total size, such as output generated on the fly. It repeats a length-prefix pattern. Each chunk starts with its size in **hexadecimal**, then CRLF, then that many bytes, then CRLF. A chunk of size `0` ends the body:

```
HTTP/1.1 200 OK\r\n
Transfer-Encoding: chunked\r\n
\r\n
5\r\n
Hello\r\n
8\r\n
, world!\r\n
0\r\n
\r\n
```

#### Abstract: the invariant

> An HTTP/1.1 message is **start line, header lines, blank line, optional body**. The parser reads until `CRLF CRLF`, then uses the headers to learn how many more bytes belong to this message. Everything after those bytes belongs to something else.

### Worked → Faded Practice + Misconception Repair

#### Header syntax and the Host header

A header line is `name: value`, and a parser splits it at the **first** colon. Two rules matter in practice:

- Header **names are case-insensitive**. `Content-Length`, `content-length`, and `CONTENT-LENGTH` are the same header. Whitespace around the value is ignored. No space is allowed between the name and the colon.
- Values can contain colons (`Host: localhost:8000`), which is why you split at the first one only.

An HTTP/1.1 request must carry a **`Host` header**. After DNS has turned the name you typed into an IP address, the TCP connection carries only that address and a port, so the name is gone. `Host` repeats the name the client was aiming at. A request without it is rejected as malformed. What servers do with the name is a later unit's subject.

#### Worked example: parsing the 52-byte response

Suppose the bytes arrive and your parser runs. Each step has a reason:

1. **Search the buffer for `0d 0a 0d 0a`.** Only this sequence proves the header section is complete. Until it appears, you cannot know the body length, so you keep calling `recv`.
2. **It starts at offset 35, so the body starts at 35 + 4 = 39.** The head is bytes 0–34.
3. **Split the head on CRLF.** You get the status line and one header line.
4. **Split the status line on spaces, at most twice.** You get the version, the number, and the reason text. The reason may itself contain spaces, which is why you stop splitting after two.
5. **Split the header at the first colon, lowercase the name, and strip the value.** You get `content-length` and `13`. Lowercasing makes later lookups immune to capitalization.
6. **Compute the body's end: 39 + 13 = 52 (exclusive).** The body is bytes 39–51.
7. **Compare the buffer length with 52.** If it is shorter, `recv` more. If it is longer, the extra bytes are the start of whatever comes next.

The audit-level code follows (chunked handling omitted for brevity, though a real parser checks for it first):

```python
def read_response(sock):
    buf = b""
    while b"\r\n\r\n" not in buf:              # step 1: find header end
        data = sock.recv(4096)
        if not data:
            raise EOFError("closed inside headers")
        buf += data
    head, _, rest = buf.partition(b"\r\n\r\n") # step 2: head vs. body-so-far
    lines = head.split(b"\r\n")                # step 3
    status_line = lines[0]
    headers = {}
    for line in lines[1:]:                     # step 5
        name, _, value = line.partition(b":")
        headers[name.strip().lower()] = value.strip()
    if b"content-length" in headers:           # step 6
        need = int(headers[b"content-length"])
        while len(rest) < need:                # step 7: keep reading
            data = sock.recv(4096)
            if not data:
                raise EOFError("closed inside body")
            rest += data
        return status_line, headers, rest[:need], rest[need:]
    while True:                                # no length: read to close
        data = sock.recv(4096)
        if not data:
            return status_line, headers, rest, b""
        rest += data
```

The fourth value returned, `rest[need:]`, is the **leftover**: bytes past this message's end.

**Try it.** Serve a file locally and send the request by hand:

```
mkdir demo && cd demo
printf 'Hello, world!' > hello.txt
python3 -m http.server 8000 &
printf 'GET /hello.txt HTTP/1.1\r\nHost: localhost:8000\r\nConnection: close\r\n\r\n' | nc localhost 8000
```

You should see a status line, several headers, a blank line, and `Hello, world!`. Python's server may report `HTTP/1.0` and add headers such as `Server` and `Date`, and it may capitalize some names differently from others. `curl -v http://localhost:8000/hello.txt` prints the same exchange with `>` marking request lines and `<` marking response lines. Run `kill %1` when you are done.

#### Faded practice

> [!question] Faded step 1: a partial read  
> The first `recv` returned only the first 45 bytes of the 52-byte response.  
> (a) Is the header end in the buffer? At what offset does `CRLF CRLF` start?  
> (b) What is `body_start`?  
> (c) How many body bytes are in hand, and how many more are needed?
>
> > [!check]- Answer & Why  
> > (a) Yes. The sequence occupies offsets 35–38, and 45 bytes cover offsets 0–44, so it is fully inside. (b) 35 + 4 = 39. (c) The buffer holds 45 − 39 = 6 body bytes (`Hello,`). The header says 13, so 13 − 6 = **7 more** bytes are needed. The parser keeps calling `recv` until it has them. Having the headers does not mean having the message.

> [!question] Faded step 2: a wrong length  
> The server mistakenly sends `Content-Length: 5` with the same 13-byte body, and all 52 bytes reach the buffer. Fill in: body end = 39 + __; body = __; leftover = __ bytes. What do you expect the user to see?
>
> > [!check]- Answer & Why  
> > Body end = 39 + 5 = 44. Body = `Hello`. Leftover = 52 − 44 = **8 bytes** (`, world!`). The parser has no way to know the header is wrong, since it trusts the length. The page is silently cut short, and the 8 stray bytes become the front of whatever the parser reads next on that connection. A length that is too small fails quietly, which makes it a hard bug to spot.

#### Misconception repair

| Belief | Why it feels right | What actually happens | Fix |
| --- | --- | --- | --- |
| **"One `recv()` returns one complete HTTP message."** | The server wrote the message in one call. | TCP re-cuts the stream into segments by MSS and timing. Under TLS the bytes are also re-cut into records and decrypted. `recv` returns whatever is available, so you can get half a header or a message plus the start of the next one. | Loop: accumulate into a buffer, find `CRLF CRLF`, compute the body end, and keep any leftover. |
| **"Header names are case-sensitive."** | Code variable names and file paths are. | The spec defines field names as case-insensitive, and servers and proxies differ in how they capitalize. A parser doing `headers["Content-Length"]` misses `content-length`, finds no length, and falls back to reading until close, which stalls if the connection stays open. | Lowercase names at parse time. Do not assume values are case-insensitive, since that depends on the header. |

### Exit Check (Production & Transfer)

> [!question] Causal explanation  
> Why must a parser find the blank line *before* it can decide how to read the body? And why does HTTP size the body with a length rather than a CRLF delimiter?
>
> > [!check]- Answer & Why  
> > The information that sizes the body (`Content-Length` or `Transfer-Encoding`) lives *inside* the headers, so the parser cannot choose a body strategy until the header section is complete. The blank line is the marker that says it is. Headers are text lines that never legitimately contain a raw CRLF, so a CRLF delimiter works without escaping. A body can hold arbitrary bytes, including CRLF, so a delimiter would need an escaping scheme, while a byte count needs none. Chunked encoding applies the same idea: each chunk is length-prefixed.

> [!question] Novel application  
> A hand-written request reaches a server. Its two lines of interest are `Content-Length: 20` and a body of `hello world!`. The sender typed only 12 bytes.  
> (a) Predict what the server and the client each do next, and why nothing finishes quickly.  
> (b) Rewrite the body using chunked encoding, with the size line in hexadecimal.
>
> > [!check]- Answer & Why  
> > (a) The server follows the declared length. It has 12 of the 20 bytes and waits for 8 more. The client believes it has sent everything and waits for a response. Each side is waiting on the other, so the exchange stalls until a timeout or close breaks it. A length that is too large shows up as a hang, unlike the quiet truncation of a length that is too small.  
> > (b) 12 in hexadecimal is `c`, so the body becomes `c\r\nhello world!\r\n0\r\n\r\n`, preceded in the headers by `Transfer-Encoding: chunked` instead of `Content-Length`. The terminating `0` chunk tells the receiver the body is complete, so no byte count has to be declared in advance.

### Retention Anchors

**Core primitives**

- **Start line** (request line or status line), then **header lines** (`name: value`), then a **blank line**, then an optional **body**.
- **CRLF** delimits lines. `CRLF CRLF` marks the end of the header section.
- **Body length** comes from chunked encoding first, then `Content-Length`, then (for responses) connection close. A request with no length has no body.
- **Header names are case-insensitive**, and parsers split at the first colon.
- **`Host`** names the host the client was aiming at, which TCP itself no longer carries.

**Causal edges**

- TCP has no message boundaries, so `recv` boundaries tell you nothing, and the parser must supply framing.
- Length information lives in the headers, so the header end must be found first.
- Bodies can contain any bytes, so they are sized by count (`Content-Length` or chunk sizes), not by delimiter.
- A wrong `Content-Length` that is **too small** truncates silently and leaves leftover bytes. One that is **too large** hangs until a close or timeout.

**Boundary conditions**

- A case-sensitive header lookup breaks length detection.
- Leftover bytes after a message belong to the next message, never to this body.
- Real parsers must check `Transfer-Encoding` before `Content-Length`. A message that disagrees with itself about its length is a classic source of parser mismatches, so careful servers reject it.
- Sending bare LF instead of CRLF is tolerated by some parsers but is not what the specification requires.
- What methods, numbers, and `Connection` actually mean is deferred to later units, starting with the next, ch13.it02 (methods and semantics).
