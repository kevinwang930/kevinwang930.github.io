---
title: "HTTP the application-layer protocol"
date: 2024-04-28T15:39:31+08:00
categories:
- network
- http
tags:
- network
- http
- http2
keywords:
- http
- http/2
- hpack
#thumbnailImage: //example.com/image.jpg
---

HTTP is the application-layer protocol of requests and responses. HTTP/1.1 sends each exchange as plain text over a TCP connection, one request at a time. HTTP/2 preserves the exact same methods, headers, and bodies, but packs them into binary frames so many independent streams can share a single TCP connection with compressed headers.

<!--more-->

---

## 1. Overview

HTTP follows a **stateless request–response** model: a client sends a request (a method, a target, header fields, and an optional body), and the server replies with one response (a status code, header fields, and an optional body). The protocol itself retains no session state between requests—anything that must persist across requests (such as authentication cookies or tokens) is sent again in request headers.

HTTP/1.1 and HTTP/2 carry the same semantics, but encode and schedule them very differently on the wire:

| Version | Wire Format | Concurrency on One TCP Connection |
|---------|-------------|-----------------------------------|
| **HTTP/1.1** | Plain text: request/status line, headers, blank line, body | One request–response at a time; the next request waits for the current response |
| **HTTP/2** | Binary 9-byte framed messages; pseudo-headers replace request/status lines | Many bidirectional streams multiplexed concurrently over one TCP connection |

`http://` defaults to port `80`; `https://` runs HTTP over TLS on port `443`. Browsers negotiate HTTP/2 during the TLS handshake using the ALPN token `h2` (for HTTP/3 over QUIC/UDP, see [UDP protocol analysis](/post/network/udp/)).

---

## 2. HTTP/1.1 Messages

An HTTP/1.1 request is human-readable text delimited by `\r\n`: a **request line** (method, target, version), one **header field** per line, a **blank line**, and an optional **body**.

```http
POST / HTTP/1.1
Host: foo.com
Content-Type: application/x-www-form-urlencoded
Content-Length: 13

say=Hi&to=Mom
```

* `POST` carries a request body; `Host` identifies the target authority (required so multiple domains can share one IP).
* `Content-Type` describes how to parse the body; `Content-Length` gives its exact byte length (`say=Hi&to=Mom` is 13 bytes) so the server knows where one message ends and the next begins on a persistent TCP connection.
* Responses follow the identical text layout: a status line (`HTTP/1.1 200 OK`), headers, a blank line, and an optional body.

```plantuml
@startuml
participant "Client" as C
participant "Server" as S

C -> S ++ #D6EAF8 : POST / HTTP/1.1 (request line, headers, body)
S -> C : HTTP/1.1 200 OK (status line, headers, body)
deactivate S
@enduml
```

### Common Request Forms

* **`GET` (query string, no body)**: Passes key–value pairs in the target URI rather than a body:

  ```http
  GET /?say=Hi&to=Mom HTTP/1.1
  Host: foo.com
  ```

* **`application/x-www-form-urlencoded`**: Encodes the same `key=value` pairs (joined by `&`, percent-encoded) inside a `POST` body, as shown above.
* **`multipart/form-data`**: Packs multiple fields and binary files into one body using a unique boundary string declared in `Content-Type`. Each part starts with `--<boundary>` and has its own headers; the final closing boundary ends with `--`:

  ```http
  POST /foo HTTP/1.1
  Host: foo.com
  Content-Length: 68137
  Content-Type: multipart/form-data; boundary=---------------------------974767299852498929531610575

  -----------------------------974767299852498929531610575
  Content-Disposition: form-data; name="description"

  some text
  -----------------------------974767299852498929531610575
  Content-Disposition: form-data; name="myFile"; filename="foo.txt"
  Content-Type: text/plain

  (content of the uploaded file foo.txt)
  -----------------------------974767299852498929531610575--
  ```

### Why HTTP/1.1 Bottlenecks

Because HTTP/1.1 messages are sequential text on a TCP stream, a slow response blocks every subsequent request on that connection (**application-layer head-of-line blocking**). Browsers work around this by opening ~6 parallel TCP connections per origin, multiplying handshake overhead and repeating verbose plaintext headers (cookies, `User-Agent`, etc.) on every request.

---

## 3. HTTP/2

HTTP/2 (originally RFC 7540 in 2015, updated as RFC 9113 in 2022) fixes HTTP/1.1's connection bottleneck without changing HTTP semantics:

1. **Binary framing & multiplexing**: Splits every request and response into small, tagged binary frames belonging to numbered **streams**, so dozens of requests interleave over **one TCP connection** without waiting for each other.
2. **Header compression (HPACK)**: Replaces repetitive plaintext headers with compact static/dynamic table indexes.
3. **Per-stream flow control & cancellation**: Lets either side pause or abort (`RST_STREAM`) one slow stream without tearing down the TCP connection.

HTTP/2 remains the dominant web protocol: the 2024 Web Almanac measured ~70% of home pages loading over HTTP/2 (~22% over HTTP/1.1), and W3Techs (October 2026) records HTTP/2 on ~65% of the top 10,000 sites (and 35% of all sites, with HTTP/3 at 41%). Over `https://`, HTTP/2 runs on top of standard TLS over TCP (see [TCP/IP & TLS](/post/network/tcp-ip/)), selected via the TLS ALPN token `h2`.

### 3.1 Frames, Flags, and Streams

Every HTTP/2 message is divided into **frames**, each with a fixed **9-byte header** followed by `Length` bytes of payload (bit 0 is the MSB of each byte):

```text
 0               1               2               3
 0 1 2 3 4 5 6 7 0 1 2 3 4 5 6 7 0 1 2 3 4 5 6 7 0 1 2 3 4 5 6 7
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                 Length (24 bits / 3 bytes)                    |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|   Type (8)    |   Flags (8)   |R|                             |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+                             +
|                 Stream Identifier (31 bits)                   |
+---------------------------------------------------------------+
|                   Frame Payload (Length bytes) ...            |
+---------------------------------------------------------------+
```

| Field | Bytes | Meaning |
|-------|-------|---------|
| `Length` | 3 (bytes 0–2) | Payload length only (excludes the 9-byte header). Default max `16,384` bytes; `SETTINGS_MAX_FRAME_SIZE` can raise it up to `2^24 - 1` |
| `Type` | 1 (byte 3) | Frame type (determines payload format and how `Flags` are interpreted) |
| `Flags` | 1 (byte 4) | Bitmask of frame-specific boolean flags |
| `R` + `Stream ID` | 4 (bytes 5–8) | `R` (bit 0 of byte 5) is reserved (`0`). Remaining 31 bits identify the stream |

#### Frame Types and Key Flags

| Frame Type | Value | Stream | Role |
|------------|-------|--------|------|
| `DATA` | `0x00` | `> 0` | Request or response body bytes |
| `HEADERS` | `0x01` | `> 0` | Opens a stream and carries an HPACK-compressed header block |
| `RST_STREAM` | `0x03` | `> 0` | Immediately cancels one stream without closing the connection |
| `SETTINGS` | `0x04` | `0` | Advertises connection parameters (max frame size, HPACK table size, max concurrent streams) |
| `PUSH_PROMISE` | `0x05` | `> 0` | Server-initiated push announcement (rarely used in modern browsers) |
| `PING` | `0x06` | `0` | Connection liveness check and RTT measurement |
| `GOAWAY` | `0x07` | `0` | Graceful shutdown; names the last stream ID the sender will process |
| `WINDOW_UPDATE` | `0x08` | `0` or `> 0` | Increments connection-level or stream-level flow-control window |
| `CONTINUATION` | `0x09` | `> 0` | Carries overflow bytes of a large header block immediately after `HEADERS` |

Key flags used in a request–response exchange:

| Flag | Bitmask | Applies To | Meaning |
|------|---------|------------|---------|
| `END_STREAM` | `0x01` | `HEADERS`, `DATA` | Last frame in this direction (half-closes the stream) |
| `ACK` | `0x01` | `SETTINGS`, `PING` | Confirms receipt of peer's `SETTINGS` (payload length must be `0`) or replies to `PING` |
| `END_HEADERS` | `0x04` | `HEADERS`, `CONTINUATION` | Complete header block has been sent (no `CONTINUATION` frame follows) |

#### Stream Design and Lifecycle

* **`Stream 0` (connection control)**: Carries connection-wide frames (`SETTINGS`, `PING`, `GOAWAY`, connection `WINDOW_UPDATE`). Unlike HTTP/3, HTTP/2 requires an explicit **`SETTINGS` with `ACK` (`0x01`)** reply from each peer so both sides agree on when new settings take effect.
* **Odd streams (`1, 3, 5, ...` — client requests)**: For each HTTP request, the client opens a new odd-numbered stream with a `HEADERS` frame, follows with zero or more `DATA` frames, and marks the final frame with **`END_STREAM` (`0x01`)** to half-close the client->server direction. The server replies on that **same stream ID** with `HEADERS` (+ optional `DATA`) and sets **`END_STREAM`** on its final frame—closing the stream permanently while keeping the TCP connection open for streams `3`, `5`, `7`, ...
* **Limitation on TCP**: While HTTP/2 removes HTTP-level head-of-line blocking, all streams still share one ordered TCP byte stream, so a lost TCP packet still stalls every active HTTP/2 stream until TCP retransmits it (the problem HTTP/3 solves with QUIC).

### 3.2 Header Compression (HPACK)

HTTP/2 replaces text request/status lines with lowercase **pseudo-headers** (`:method`, `:scheme`, `:path`, `:authority`, `:status`) and compresses all headers with **HPACK** (RFC 7541) inside `HEADERS` (and optional `CONTINUATION`) frames:

* **Static table (61 entries)**: Predefined common header names and name–value pairs (e.g., index `3` = `:method: POST`, index `8` = `:status: 200`, index `31` = `content-type`).
* **Dynamic table (FIFO, per connection & per direction)**: Stores recently sent headers up to `SETTINGS_HEADER_TABLE_SIZE` (default `4,096` bytes), evicting the oldest entries when full.
* **Three wire encodings**:
  * **Indexed (`1xxxxxxx`)**: Sends only a table index when both name and value are already in the static or dynamic table (1 byte for small indexes).
  * **Literal with Incremental Indexing (`01xxxxxx`)**: Names the header by static/dynamic index (or string), sends the literal value (plain ASCII or Huffman-coded), and **inserts the pair into the dynamic table** so later requests on the same connection can cite it by index.
  * **Literal without Indexing (`0000xxxx` / `0001xxxx`)**: Sends the value without adding it to the dynamic table (used for sensitive or one-off values like auth tokens).

Because both sides must mutate the dynamic table in exact lockstep, header blocks must be decoded in strict order—which is why RFC 9113 forbids interleaving *any* frame (even on another stream) between a `HEADERS` frame without `END_HEADERS` and its following `CONTINUATION` frames.

### 3.3 Worked Example: Client–Server Interaction (`POST /` over HTTP/2)

Let's trace the complete HTTP/2 client–server exchange (once the underlying TCP/TLS connection is established with ALPN `h2`) for the same `POST` request from Section 2:

```http
POST / HTTP/2
Host: foo.com
Content-Type: application/x-www-form-urlencoded
Content-Length: 13

say=Hi&to=Mom
```

Expected response:

```http
HTTP/2 200 OK
Content-Type: text/plain
```

```plantuml
@startuml
participant "Client" as C
participant "Server" as S

== 1. Connection Preface & SETTINGS Handshake (Stream 0) ==
C -> S ++ #D6EAF8 : Preface (24 B: "PRI * HTTP/2.0\\r\\n\\r\\nSM\\r\\n\\r\\n") + SETTINGS (len=0, flags=0x00)
S -> C ++ #D5F5E3 : SETTINGS (len=0, flags=0x00) + SETTINGS ACK (len=0, flags=0x01)
C -> S : SETTINGS ACK (len=0, flags=0x01)
deactivate S
deactivate C

== 2. Client Request (Stream 1) ==
C -> S ++ #F9E79F : HEADERS (stream=1, len=51, flags=0x04 END_HEADERS)
C -> S : DATA (stream=1, len=13, flags=0x01 END_STREAM) — "say=Hi&to=Mom"
note right of C : Stream 1 half-closed (client -> server done)

== 3. Server Response (Stream 1) ==
S -> C : HEADERS (stream=1, len=13, flags=0x05 END_HEADERS | END_STREAM)
deactivate S
note over C, S : Stream 1 fully closed; TCP connection stays open for Stream 3, 5, ...
@enduml
```

#### Step 1: Connection Preface and `SETTINGS` Handshake (Stream `0`)

Every HTTP/2 connection begins with a 24-byte plain-text magic string from the client (designed to fail cleanly if an HTTP/1.1 server mistakenly receives HTTP/2 bytes), immediately followed by each side's `SETTINGS` frame and mandatory `SETTINGS ACK`:

```text
1a. Client -> Server: 24-byte preface + empty SETTINGS (Stream 0)
  50 52 49 20 2a 20 48 54 54 50 2f 32 2e 30 0d 0a 0d 0a 53 4d 0d 0a 0d 0a
  "PRI * HTTP/2.0\r\n\r\nSM\r\n\r\n"

  00 00 00 | 04       | 00      | 00 00 00 00
  len = 0  | SETTINGS | flags 0 | stream 0

1b. Server -> Client: empty SETTINGS + SETTINGS ACK (Stream 0)
  00 00 00 | 04       | 00      | 00 00 00 00
  len = 0  | SETTINGS | flags 0 | stream 0

  00 00 00 | 04       | 01      | 00 00 00 00
  len = 0  | SETTINGS | ACK     | stream 0 (acknowledges client's SETTINGS)

1c. Client -> Server: SETTINGS ACK (Stream 0)
  00 00 00 | 04       | 01      | 00 00 00 00
  len = 0  | SETTINGS | ACK     | stream 0 (acknowledges server's SETTINGS)
```

*(The client does not need to wait for the server's `SETTINGS` before sending its first request—it can pipeline Step 2 immediately after its own `SETTINGS` frame.)*

#### Step 2: Client Request on Stream `1` (`HEADERS` + `DATA`)

The client opens Stream `1` with a `HEADERS` frame (`END_HEADERS` set, `END_STREAM` unset because a body follows) and then sends the 13-byte body in a `DATA` frame with `END_STREAM` set:

**2a. `HEADERS` frame** (`60` bytes total: 9-byte header + `51`-byte HPACK block):

```text
Frame header (9 bytes):
  00 00 33 | 01      | 04          | 00 00 00 01
  len = 51 | HEADERS | END_HEADERS | stream 1

Raw HPACK payload (51 bytes):
  83 87 84 41 07 66 6f 6f 2e 63 6f 6d
  5f 21 61 70 70 6c 69 63 61 74 69 6f 6e 2f 78 2d
  77 77 77 2d 66 6f 72 6d 2d 75 72 6c 65 6e 63 6f
  64 65 64 5c 02 31 33
```

Byte-by-byte HPACK breakdown:

| Hex Bytes | HPACK Encoding | Decoded Header |
|-----------|----------------|----------------|
| `83` | Indexed (`1` + static index `3`) | `:method: POST` |
| `87` | Indexed (`1` + static index `7`) | `:scheme: https` |
| `84` | Indexed (`1` + static index `4`) | `:path: /` |
| `41 07 66 6f 6f 2e 63 6f 6d` | Incremental index (`01` + name static `1`) + len `7` + ASCII | `:authority: foo.com` *(added to dynamic table)* |
| `5f 21 61 70 70 6c 69 63 61 74 69 6f 6e 2f 78 2d 77 77 77 2d 66 6f 72 6d 2d 75 72 6c 65 6e 63 6f 64 65 64` | Incremental index (`01` + name static `31`) + len `33` (`0x21`) + ASCII | `content-type: application/x-www-form-urlencoded` *(added to dynamic table)* |
| `5c 02 31 33` | Incremental index (`01` + name static `28`) + len `2` + ASCII | `content-length: 13` *(added to dynamic table)* |

**2b. `DATA` frame** (`22` bytes total: 9-byte header + `13`-byte body):

```text
Frame header (9 bytes):
  00 00 0d | 00   | 01         | 00 00 00 01
  len = 13 | DATA | END_STREAM | stream 1 (half-closes client -> server)

Payload (13 bytes):
  73 61 79 3d 48 69 26 74 6f 3d 4d 6f 6d
  "say=Hi&to=Mom"
```

#### Step 3: Server Response on Stream `1` (`HEADERS`)

The server replies on the same Stream `1` with a single `HEADERS` frame combining flags `0x04` (`END_HEADERS`) and `0x01` (`END_STREAM`) -> `0x05`, signaling that both the header block and the response (empty body) are complete:

```text
Frame header (9 bytes):
  00 00 0d | 01      | 05                       | 00 00 00 01
  len = 13 | HEADERS | END_HEADERS | END_STREAM | stream 1 (closes Stream 1)

Raw HPACK payload (13 bytes):
  88 5f 0a 74 65 78 74 2f 70 6c 61 69 6e
```

Byte-by-byte HPACK breakdown:

| Hex Bytes | HPACK Encoding | Decoded Header |
|-----------|----------------|----------------|
| `88` | Indexed (`1` + static index `8`) | `:status: 200` |
| `5f 0a 74 65 78 74 2f 70 6c 61 69 6e` | Incremental index (`01` + name static `31`) + len `10` (`0x0a`) + ASCII | `content-type: text/plain` *(added to dynamic table)* |

Both sides have now sent `END_STREAM` on Stream `1`, so **Stream `1` is fully closed and never reused**. The underlying TCP connection and HPACK dynamic tables stay alive—when the client sends a second request on **Stream `3`**, headers like `:authority: foo.com` and `content-type: application/x-www-form-urlencoded` can be sent as 1-byte dynamic-table indexes instead of raw ASCII strings.

---

## 4. References

- [RFC 9110, HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110)
- [RFC 9112, HTTP/1.1](https://www.rfc-editor.org/rfc/rfc9112)
- [RFC 9113, HTTP/2](https://www.rfc-editor.org/rfc/rfc9113)
- [RFC 7541, HPACK](https://www.rfc-editor.org/rfc/rfc7541)
- [HTTP Archive, Web Almanac 2024: HTTP](https://almanac.httparchive.org/en/2024/http)
- [W3Techs, usage of HTTP/2, October 2026](https://w3techs.com/technologies/details/ce-http2)
