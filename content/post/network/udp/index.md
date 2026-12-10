---
title: "UDP protocol analysis"
date: 2026-10-18T21:02:00+02:00
categories:
- network
- udp
tags:
- network
- udp
- http3
keywords:
- udp
- http/3
- quic
- qpack
#thumbnailImage: //example.com/image.jpg
---

UDP is a minimal, connectionless transport: it wraps a payload in an 8-byte header, hands the datagram to IP, and keeps no state about whether it arrives. That simplicity makes UDP ideal both for lightweight exchanges (like DNS) and as a clean foundation for modern user-space transports like QUIC and HTTP/3.

<!--more-->

---

## 1. Overview

UDP's design goal is **minimal overhead and zero setup latency**. Unlike TCP, it deliberately omits handshakes, ordering, retransmission, and congestion control. A UDP endpoint is simply an IP address and a port: the sender transmits one datagram, and the network may deliver it, drop it, reorder it, or duplicate it. Each datagram arrives as a self-contained message with no protocol relationship to the one before or after it.

Every UDP header is fixed at **8 bytes**:

| Field | Bytes | Meaning |
|-------|-------|---------|
| Source port | 2 | Sender's port (`0` when no reply port is needed) |
| Destination port | 2 | Target socket port on the receiver |
| Length | 2 | Header plus payload size, in bytes (minimum `8`, maximum `65,535`) |
| Checksum | 2 | Integrity check over the IP pseudo-header, UDP header, and payload |

* **MTU limit**: Although the 16-bit length field can express up to `65,535` bytes, typical path MTUs are much smaller (~1,500 bytes on Ethernet). UDP never splits messages into segments; oversized datagrams are either fragmented by IP or dropped.
* **Checksum rules**: Optional in IPv4 (`0x0000` means unused), mandatory in IPv6. Because `0x0000` signals "no checksum", a valid checksum that computes to `0x0000` is transmitted as `0xffff`.

---

## 2. Datagram

Bit 0 is the most significant bit of each byte. The four header fields occupy bytes 0–7, and the payload begins at byte 8:

```text
 0               1               2               3
 0 1 2 3 4 5 6 7 0 1 2 3 4 5 6 7 0 1 2 3 4 5 6 7 0 1 2 3 4 5 6 7
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|          source port          |       destination port        |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
 4               5               6               7
 0 1 2 3 4 5 6 7 0 1 2 3 4 5 6 7 0 1 2 3 4 5 6 7 0 1 2 3 4 5 6 7
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|            length             |           checksum            |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
| data ...                                                      |
+---------------------------------------------------------------+
```

### Pseudo-header and Checksum

The checksum covers three inputs: the UDP header, the payload, and an IP **pseudo-header** that is never transmitted on the wire (source IP, destination IP, a zero byte, protocol number `17`, and the UDP length). Including the IP addresses ensures a packet corrupted in transit and misdelivered to the wrong host is silently discarded—without wasting wire bytes repeating IP headers. Any reliability, ordering, or retransmission is left to protocols above UDP.

### Connectionless Lifecycle

* **Server**: Binds a socket to a local port and waits; binding sends nothing on the wire. Each arriving datagram delivers one complete message along with the sender's address. Closing the socket sends no teardown packet, so clients are not notified when the server stops.
* **Client**: Opens a socket (sending nothing) and immediately transmits datagrams whenever data is ready—no handshake or `accept`. Closing the client socket likewise sends nothing.

### Example: Sending `hi`

Sending the 2-byte payload `hi` from `192.0.2.1:50000` to `192.0.2.2:443` produces a single 10-byte UDP datagram (checksum `0x4e61`):

```text
Hex   : c3 50 | 01 bb | 00 0a | 4e 61 | 68 69
Field : 50000 | 443   | 10    | csum  | "hi"
        src     dst     len     chk     data
```

---

## 3. HTTP/3

HTTP/3 (RFC 9114) runs HTTP semantics over **QUIC** (RFC 9000), and each QUIC packet travels inside a UDP datagram:

```plantuml
@startuml
left to right direction

rectangle "HTTP/3 Frames\n(HEADERS, DATA)" as h3 #D6EAF8
rectangle "QUIC Packet\n(STREAM frame)" as quic #D5F5E3
rectangle "UDP Datagram" as udp #F9E79F
rectangle "IP Packet" as ip #FAD7A0

h3 --> quic
quic --> udp
udp --> ip
@enduml
```

**Why build HTTP/3 on QUIC over UDP instead of TCP?**

1. **Eliminating head-of-line blocking**: HTTP/2 multiplexes many requests onto one TCP connection, but TCP delivers a single ordered byte stream—one lost TCP segment stalls every HTTP/2 stream behind it. QUIC delivers streams independently, so a lost UDP datagram pauses only the stream whose bytes were lost.
2. **Faster setup (1-RTT)**: QUIC integrates TLS 1.3 directly into its transport handshake instead of stacking a separate TLS handshake on top of a TCP 3-way handshake, negotiating HTTP/3 via ALPN `h3`.
3. **Connection migration & deployability**: Because TCP is locked inside OS kernels and middleboxes, evolving it is slow. Running QUIC in user space over UDP lets it evolve rapidly and identify connections by **Connection IDs** rather than IP/port pairs, so connections survive network switches (e.g., Wi-Fi to cellular).

Browsers typically discover HTTP/3 via an `Alt-Svc: h3=":443"` response header or an HTTPS DNS record, then connect over UDP port 443. HTTP methods, status codes, and header semantics remain the same as in [HTTP](/post/network/http/). (As of October 2026, W3Techs reports HTTP/3 on 41% of websites.)

### 3.1 QUIC Packet Headers

QUIC splits packet headers into two forms by design: a self-describing **Long Header** for connection setup (before parameters are negotiated), and a minimal **Short Header** for 1-RTT application traffic (once both sides know the version and connection IDs). On the wire, QUIC header protection masks the packet number and the low bits of byte 0; the layouts below show the unprotected header.

#### Long Header (Handshake)

```text
byte 0:
 0 1 2 3 4 5 6 7
+-+-+-+-+-+-+-+-+
|1|1|T T|R R|P P|
+-+-+-+-+-+-+-+-+

bytes 1–4 and onward:
 1               2               3               4
 0 1 2 3 4 5 6 7 0 1 2 3 4 5 6 7 0 1 2 3 4 5 6 7 0 1 2 3 4 5 6 7
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                            version                            |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|  DCID length  | destination connection id (0..20 bytes) ...   |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|  SCID length  | source connection id (0..20 bytes) ...        |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
| type-specific fields: token, length, packet number, payload   |
+---------------------------------------------------------------+
```

| Field | Position | Meaning |
|-------|----------|---------|
| Header form | Byte 0, bit `0` | `1` = long header |
| Fixed bit | Byte 0, bit `1` | Always `1` |
| Long packet type (`T`) | Byte 0, bits `2–3` | `00` Initial, `01` 0-RTT, `10` Handshake, `11` Retry |
| Reserved (`R`) | Byte 0, bits `4–5` | `00` (unused for Retry) |
| PN length (`P`) | Byte 0, bits `6–7` | Packet number length in bytes is this value + 1 (`00` = 1 byte, ..., `11` = 4 bytes; unused for Retry) |
| Version | Bytes 1–4 | QUIC v1 is `00 00 00 01` |
| DCID / SCID | Byte 5+ | 1-byte length + 0–20 byte Destination / Source Connection ID |
| Type-specific fields | Remainder | **Initial**: token length, token, packet length, packet number, payload.<br>**Handshake**: packet length, packet number, payload.<br>**Retry**: retry token, retry integrity tag |

#### Short Header (1-RTT Application Data)

Once the handshake completes, packets drop the version, SCID, and DCID length—keeping only the Destination Connection ID (for routing and connection migration) and packet number to minimize per-packet overhead:

```text
byte 0:
 0 1 2 3 4 5 6 7
+-+-+-+-+-+-+-+-+
|0|1|S|R R|K|P P|
+-+-+-+-+-+-+-+-+
| destination connection id (negotiated length, no length byte) |
| packet number (1..4 bytes)                                    |
| encrypted payload (e.g., STREAM frames carrying HTTP/3)       |
+---------------------------------------------------------------+
```

| Bits of byte 0 | Name | Meaning |
|----------------|------|---------|
| `0` | Header form | `0` = short header |
| `1` | Fixed bit | Always `1` |
| `2` | Spin (`S`) | Passive RTT measurement bit (`0` or `1`) |
| `3–4` | Reserved (`R`) | `0` |
| `5` | Key phase (`K`) | Identifies the active encryption key during key rotation |
| `6–7` | PN length (`P`) | Packet number length in bytes is this value + 1 |

**Why 1–4 bytes on the wire is enough (62-bit logical Packet Number):** Logically, a QUIC packet number is a **62-bit integer** (`0` to `2^62 - 1`, ≈ 4.6 × 10^18, which never wraps—that is why `ACK`'s `Largest Acknowledged` is a 62-bit varint). To save header bytes, the sender truncates it to only the least-significant **1 to 4 bytes**—enough bits to exceed twice the span of currently unacknowledged packets (up to `2^31`, ≈ 2.1 billion packets in flight at 4 bytes). The receiver reconstructs the full 62-bit packet number by picking the value closest to `largest_received_pn + 1` whose low bytes match the wire value (RFC 9000 §17.1 & Appendix A).

#### QUIC Encryption Levels (How Initial Is Decrypted Before TLS)

Every QUIC packet payload is AEAD-encrypted across three progressively stronger key levels (RFC 9001):

| Level | Header | Key Source | Confidential? |
|-------|--------|------------|---------------|
| **Initial** | Long (`0xc0`) | Public: HKDF from fixed RFC 9001 salt (`0x38762cf7f55934b34d179ae6a4c80cadccbb7f0a`) + Client `DCID` | No (prevents middlebox tampering and protocol ossification) |
| **Handshake** | Long (`0xe0`) | TLS 1.3 ECDHE (`ClientHello` + `ServerHello` `key_share`) | Yes |
| **1-RTT** | Short (`0x40`) | TLS 1.3 application traffic secrets (after handshake `Finished`) | Yes |

Why encrypt Initial packets when anyone can derive the key? Not for confidentiality—real confidentiality begins once `ServerHello` completes the ECDHE exchange—but to stop middleboxes from parsing or ossifying on QUIC framing, detect accidental corruption, and keep all three encryption levels on one uniform AEAD packet pipeline. Because the salt is fixed in RFC 9001 and the Client `DCID` appears in plaintext, both sides derive Initial keys immediately:

```text
initial_secret        = HKDF-Extract(rfc9001_v1_salt, client_DCID)
client_initial_secret = HKDF-Expand-Label(initial_secret, "client in", "", 32)
server_initial_secret = HKDF-Expand-Label(initial_secret, "server in", "", 32)
```

### 3.2 QUIC Frames

A QUIC packet's decrypted payload holds one or more **QUIC transport frames** (distinct from HTTP/3 frames, which live inside QUIC `STREAM` frames). Integer fields use **QUIC variable-length integers (`varint`, RFC 9000 §16)** so small, frequent numbers (like stream `0` or short lengths) occupy just 1 byte while still supporting 62-bit offsets and IDs:

```text
 0 1 2 ...
+-+-+-+-+-+-+-+-+
|L L| value ... |   00 = 1 byte  (6-bit value,  0..63)
+-+-+-+-+-+-+-+-+   01 = 2 bytes (14-bit value, 0..16,383)
                    10 = 4 bytes (30-bit value, 0..1,073,741,823)
                    11 = 8 bytes (62-bit value, 0..4,611,686,018,427,387,903)
```

**1. `PADDING` Frame (`0x00`, RFC 9000 §19.1)** — pads Client Initial packets to ≥ `1,200` bytes (both verifying minimum path MTU and preventing UDP amplification attacks where a tiny spoofed packet could trigger a large server handshake reply):

```text
 0 1 2 3 4 5 6 7   (bit 0 = MSB, bit 7 = LSB)
+-+-+-+-+-+-+-+-+
|0|0|0|0|0|0|0|0|  Type = 0x00 (1 byte, no other fields)
+-+-+-+-+-+-+-+-+
```

**2. `ACK` Frame (`0x02` / `0x03`, RFC 9000 §19.3)** — acknowledges received packet numbers:

```text
 0 1 2 3 4 5 6 7
+-+-+-+-+-+-+-+-+
|0|0|0|0|0|0|1|E|  Type = 0x02 (E=0) or 0x03 (E=1), 1 byte
+-+-+-+-+-+-+-+-+
| Largest Acknowledged (varint: 1/2/4/8 bytes)                  |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
| ACK Delay (varint: 1/2/4/8 bytes)                             |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
| ACK Range Count (varint: 1/2/4/8 bytes)                       |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
| First ACK Range (varint: 1/2/4/8 bytes)                       |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
| ACK Ranges [0..ACK Range Count - 1]:                          |
|   Gap (varint) | ACK Range Length (varint)                    |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
| [ECN Counts (if E=1): ECT0, ECT1, ECN-CE (3 varints)]         |
+---------------------------------------------------------------+
```

| Bits of byte 0 (from MSB) | Mask | Field | Meaning |
|---------------------------|------|-------|---------|
| `0–1` | `0xc0` | Varint prefix | Fixed `00` (1-byte varint) |
| `2–6` | `0x3e` | Frame ID | Fixed `00001` (identifies `ACK` frame) |
| `7` | `0x01` | `E` (`ECN`) | `0` = `0x02` (no ECN counts); `1` = `0x03` (ECN counts follow) |

| Field | Meaning |
|-------|---------|
| `Largest Acknowledged` | Highest packet number being acknowledged in this packet number space |
| `ACK Delay` | Time elapsed since receiving `Largest Acknowledged` (scaled by `2^ack_delay_exponent` μs, default `8` μs units), letting the sender subtract receiver processing delay from RTT |
| `ACK Range Count` | Number of additional `(Gap, ACK Range Length)` pairs that follow (`0` = single contiguous block) |
| `First ACK Range` | Number of contiguous packets immediately preceding `Largest Acknowledged` that are also acknowledged (`0` = only `Largest Acknowledged`; `k` = `[Largest - k .. Largest]`) |
| `ACK Ranges` | Native selective acknowledgment (SACK): each pair reports a gap of `Gap + 2` unacknowledged packets followed by `ACK Range Length + 1` acknowledged packets |
| `ECN Counts` | Present only if `E=1` (`0x03`): cumulative counts of received `ECT(0)`, `ECT(1)`, and `ECN-CE` packets for congestion control |

**Packet-level, not stream-level (how the sender knows what was acked):** An `ACK` frame carries only **QUIC packet numbers**—never Stream IDs or byte offsets. It works because every QUIC packet gets a unique, monotonically increasing Packet Number (`PN`, never reused even on retransmission), and the **sender remembers what it packed into each `PN`** in a local sent-packet table:

```text
Client's local sent-packet table (1-RTT space):
  PN = 1 -> Stream 2, offset 0..2  (00 04 00: Control + SETTINGS)
  PN = 2 -> Stream 0, offset 0..70 (HEADERS + DATA, FIN=1)
```

When the server replies with `02 01 00 00 00` (`Largest Acknowledged = 1`, `First ACK Range = 0` -> packet `1` only), the client simply looks up `PN = 1` in its table and knows Stream `2`'s `SETTINGS` bytes were delivered. If `PN = 1` is lost, the client resends those same Stream `2` bytes in a *new* packet (e.g., `PN = 5`), so the `ACK` unambiguously tells the client which copy arrived (fixing TCP's retransmission ambiguity) while keeping `ACK` frames tiny even when one packet carries multiple streams. QUIC keeps three independent packet number spaces—**Initial**, **Handshake**, and **1-RTT (Application Data)**—each starting at `0`, so an `ACK` only references packet numbers from its own encryption level.

**3. `CRYPTO` Frame (`0x06`, RFC 9000 §19.6)** — carries ordered TLS 1.3 handshake bytes:

```text
 0 1 2 3 4 5 6 7
+-+-+-+-+-+-+-+-+
|0|0|0|0|0|1|1|0|  Type = 0x06 (1 byte; bits 0–1: 00, bits 2–7: 000110)
+-+-+-+-+-+-+-+-+
| Offset (varint: 1/2/4/8 bytes)                                |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
| Length (varint: 1/2/4/8 bytes)                                |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
| Crypto Data (Length bytes, TLS 1.3 handshake bytes) ...       |
+---------------------------------------------------------------+
```

**4. `STREAM` Frame (`0x08`–`0x0f`, RFC 9000 §19.8)** — carries application stream bytes (HTTP/3):

```text
 0 1 2 3 4 5 6 7
+-+-+-+-+-+-+-+-+
|0|0|0|0|1|O|L|F|  Type = 0x08..0x0f (1 byte)
+-+-+-+-+-+-+-+-+
| Stream ID (varint: 1/2/4/8 bytes)                             |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
| [Offset (varint: 1/2/4/8 bytes, present if O=1)]              |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
| [Length (varint: 1/2/4/8 bytes, present if L=1)]              |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
| Stream Data (Length bytes if L=1, else rest of packet) ...    |
+---------------------------------------------------------------+
```

| Bits of byte 0 (from MSB) | Mask | Field | Meaning |
|---------------------------|------|-------|---------|
| `0–1` | `0xc0` | Varint prefix | Fixed `00` (1-byte varint) |
| `2–4` | `0x38` | Frame ID | Fixed `001` (identifies `STREAM` frame, `0x08`–`0x0f`) |
| `5` | `0x04` | `O` (`OFF`) | `0` = `Offset` omitted (implicit `0`); `1` = `Offset` varint present |
| `6` | `0x02` | `L` (`LEN`) | `0` = `Length` omitted (data runs to end of QUIC packet); `1` = `Length` varint present |
| `7` | `0x01` | `F` (`FIN`) | `0` = stream remains open; `1` = marks end of this stream direction |

**How multiple frames in one QUIC packet are divided:** To avoid per-frame length overhead, QUIC packs frames back-to-back with **no separator** and **no universal length header**. The receiver reads the leading varint type byte, parses that frame type's exact RFC 9000 grammar, and immediately reads the next byte as the following frame's type until the packet ends:

* **Fixed size**: `PADDING` (`0x00`) and `PING` (`0x01`) are always 1 byte.
* **Count-driven**: `ACK` (`0x02`) uses `ack_range_count` to specify how many `(gap, ack_range)` varint pairs follow.
* **Explicit `length` varint**: `CRYPTO` (`0x06`) and `STREAM` with `LEN=1` (`0x0a`, `0x0b`) carry an explicit byte length so another frame can follow in the same packet.
* **Consume to end of packet**: `STREAM` with `LEN=0` (`0x08`, `0x09`) saves length bytes when one stream fills the remainder of the packet, so it must be the last frame.

```text
[02 00 00 00 00]                         [06 00 7a <122 B ServerHello>]      [00 00 ...]
 ^-- ACK (5 bytes: range_count = 0) --^   ^-- CRYPTO (ends after 0x7a B) --^  ^-- PADDING (1 B each)
```

Because there is no generic length field, unknown QUIC frame types cannot be skipped (they trigger `FRAME_ENCODING_ERROR`). Coalescing multiple QUIC packets into one UDP datagram (as in Step 2 below) follows the same principle: Long Header packets include a `packet length` varint to delimit where the next QUIC packet starts, while a Short Header packet has no length field and must appear last.

### 3.3 HTTP/3 Streams, Frames, and QPACK

HTTP/3 maps its control plane and request/response traffic onto **two distinct kinds of QUIC streams**, each with its own format and lifecycle:

#### 1. Unidirectional Streams (Control & QPACK — Long-Lived, Connection-Wide)

Client-initiated unidirectional streams (`2, 6, 10, ...`) and server-initiated unidirectional streams (`3, 7, 11, ...`) begin with a **single `stream type` varint**. This leading varint is a **stream-type prefix—not an HTTP/3 `type | length` frame**—and declares the stream's permanent role:

```text
+----------------------+---------------------------------------------------+
| stream type (varint) | stream contents (format depends on stream type)   |
+----------------------+---------------------------------------------------+
```

| Stream Type | Value | What Follows |
|-------------|-------|--------------|
| Control stream | `0x00` | HTTP/3 frames (`type \| length \| payload`), starting with `SETTINGS` |
| Push stream | `0x01` | Push ID + HTTP/3 response frames |
| QPACK encoder stream | `0x02` | Raw QPACK encoder instructions (does **not** use HTTP/3 `type \| length` frames) |
| QPACK decoder stream | `0x03` | Raw QPACK decoder instructions (does **not** use HTTP/3 `type \| length` frames) |

**Design intention of control streams & `SETTINGS`:**
* **Parallel startup with no coordination**: Both client and server independently open their own unidirectional control stream (`2` for client, `3` for server) so neither has to wait for the other before sending `SETTINGS` right after the handshake.
* **Connection-wide parameters (`SETTINGS`)**: `SETTINGS` is sent **once**, as the very first frame on each control stream, advertising HTTP/3 configuration for the connection (such as QPACK dynamic-table capacity and maximum header list size). Even when defaults are used, an empty `SETTINGS` frame (`04 00`) is sent.
* **Lives for the entire connection**: Control and QPACK streams are **never closed** while the connection is active (`FIN=0`). Closing a critical stream is treated as a connection error (`H3_CLOSED_CRITICAL_STREAM`).

#### 2. Bidirectional Request Streams & HTTP/3 Frames (`type | length | payload`)

Client-initiated bidirectional streams (`0, 4, 8, ...`) are exclusively HTTP request/response streams. Because their role is fixed, they have **no stream-type prefix**—HTTP/3 frames start at byte 0.

**Per-request stream lifecycle (and why HTTP/3 creates one stream per request):**
1. **Open one stream per HTTP request**: For each HTTP request, the client opens a fresh bidirectional QUIC stream (`0`, then `4`, `8`, `12`, ...). Opening a QUIC stream requires no extra round trip, and many streams can run concurrently.
2. **Client half-closes on send completion (`FIN=1`)**: The client writes `HEADERS` (and optional `DATA`) on Stream `0` and sets **`FIN=1`** on its final `STREAM` frame. The client->server direction of Stream `0` is now closed, while server->client stays open for the response.
3. **Server replies on the same stream and closes (`FIN=1`)**: The server writes response `HEADERS` (and optional `DATA`) on Stream `0` and sets **`FIN=1`** on its final frame. With both directions finished, **Stream `0` is completely closed and never reused**. *(Long-lived streaming protocols such as gRPC or `CONNECT` simply leave `FIN=0` until done.)*
4. **Connection stays open**: The underlying QUIC connection—along with control streams `2`/`3` and QPACK streams—remains open and is reused by future requests on Stream `4`, `8`, `12`, ...

This one-stream-per-request design accomplishes two things at once: it **isolates packet loss per request** (no head-of-line blocking across concurrent requests) and **offloads framing duties to QUIC**. Because QUIC's Stream ID correlates request and response and QUIC's `FIN` bit marks message completion, HTTP/3 frames need no stream ID, `END_STREAM`, `CONTINUATION`, `WINDOW_UPDATE`, or `PING`.

All HTTP/3 frames (on request streams, and on control streams after the `0x00` prefix) share one simple `type | length | payload` layout:

```text
+-------------------+----------------------+------------------+
|   type (varint)   |   length (varint)    |     payload      |
+-------------------+----------------------+------------------+
```

| HTTP/3 Frame Type | Value | Role |
|-------------------|-------|------|
| `DATA` | `0x00` | Request or response body bytes (distinct from unidirectional stream type `0x00`) |
| `HEADERS` | `0x01` | QPACK-encoded header block |
| `SETTINGS` | `0x04` | Sent once as the first frame on each side's control stream |
| `GOAWAY` | `0x07` | Graceful shutdown on the control stream; names the last accepted request stream |

#### 3. QPACK Header Compression

**QPACK** (RFC 9204) compresses headers using a static table and an optional dynamic table. Why couldn't HTTP/3 reuse HTTP/2's HPACK? HPACK updates its dynamic table inline on a single ordered TCP stream; across QUIC's independent, potentially out-of-order streams, inline updates would either corrupt table state or re-introduce head-of-line blocking. QPACK avoids this by sending dynamic-table updates on dedicated unidirectional streams (`0x02` / `0x03`) alongside the request streams. Every `HEADERS` payload starts with a 2-byte prefix (`Required Insert Count` and `Base`)—when both are `00 00`, the header block depends only on the static table and literals, so it can be decoded immediately without waiting on QPACK streams.

### 3.4 Worked Example: `POST /` over HTTP/3

To see every layer working together, let's trace the same `POST` exchange from the [HTTP](/post/network/http/) post between client `192.0.2.1:50000` and server `192.0.2.2:443`:

```http
POST / HTTP/3
Host: foo.com
Content-Type: application/x-www-form-urlencoded
Content-Length: 13

say=Hi&to=Mom
```

Expected response:

```http
HTTP/3 200 OK
Content-Type: text/plain
```

```plantuml
@startuml
participant "Client\n(192.0.2.1:50000)" as C
participant "Server\n(192.0.2.2:443)" as S

== TLS 1.3 Handshake inside QUIC ==
C -> S ++ #D6EAF8 : 1. Initial (public key): CRYPTO -> ClientHello (key_share, ALPN h3)
S -> C ++ #D6EAF8 : 2a. Initial (public key): ACK + CRYPTO -> ServerHello (key_share)
note over C, S : Both sides derive Handshake keys from ECDHE key_share
S -> C : 2b. Handshake (encrypted): CRYPTO -> EncryptedExtensions (ALPN h3), Cert, CertVerify, Finished
deactivate S
C -> S : 2c. Handshake (encrypted): ACK + CRYPTO -> Finished
deactivate C
note over C, S : Handshake complete -> switch to 1-RTT Short Header + application keys

== HTTP/3 over 1-RTT Short Header ==
C -> S : 3. Stream 2 (control, stays open) -> SETTINGS
S -> C : 3. Stream 3 (control, stays open) -> SETTINGS
C -> S ++ #F9E79F : 4. Stream 0 -> HEADERS + DATA (FIN=1, client half-closes)
S -> C : 5. Stream 0 -> HEADERS (FIN=1, Stream 0 fully closed)
deactivate S
@enduml
```

Each step below shows both the **real bytes** (wire headers + decrypted QUIC/HTTP/3 frames) and the **decoded meaning** of every field.

#### Step 1: Client Initial (`ClientHello`, Initial Keys)

The client pads its Initial UDP datagram to `1,200` bytes (UDP length `1,208` = `0x04b8`). The payload is encrypted with `client_initial_secret` derived from `DCID = 01 02 03 04 05 06 07 08` + the RFC 9001 salt, allowing the server to decrypt it immediately before any TLS key exchange:

```text
UDP header (8 bytes):
  c3 50 | 01 bb | 04 b8 | checksum
  50000 | 443   | 1208  | csum

QUIC Initial long header (inside UDP payload):
  c0 | 00 00 00 01 | 08 01 02 03 04 05 06 07 08 | 08 11 12 13 14 15 16 17 18 | 00 | 44 96 | 00

  c0                           -> byte 0 = 11 00 00 00 (long=1, fixed=1, type=Initial 00, reserved=00, PN len=1 byte)
  00 00 00 01                  -> version 1
  08 01 02 03 04 05 06 07 08   -> DCID len (8) + Destination Connection ID (used to derive Initial keys)
  08 11 12 13 14 15 16 17 18   -> SCID len (8) + Source Connection ID
  00                           -> token length = 0
  44 96                        -> 2-byte varint packet length = 1174 bytes (PN + payload + 16-byte AEAD tag)
  00                           -> 1-byte packet number = 0

Decrypted QUIC payload (using client_initial_secret):
  06 | 00 | len | <TLS 1.3 ClientHello> | 00 00 ... (PADDING frames to 1200 bytes)

  QUIC CRYPTO frame (type 0x06, offset 0):
    ClientHello
      server_name: foo.com
      supported_versions: TLS 1.3
      key_share: x25519 (client public key)
      ALPN: h3
```

#### Step 2: Server Initial + Handshake, and Client `Finished`

The server coalesces two QUIC packets into one UDP datagram back to port `50000` (with DCID and SCID swapped):

**2a. Server Initial (`ServerHello`, encrypted with `server_initial_secret`):**

```text
UDP header (8 bytes):
  01 bb | c3 50 | length | checksum
  443   | 50000 | len    | csum

QUIC Initial long header (packet 1 in UDP payload):
  c0 | 00 00 00 01 | 08 11 12 13 14 15 16 17 18 | 08 01 02 03 04 05 06 07 08 | 00 | length | 00

  c0                           -> byte 0 = 11 00 00 00 (long=1, fixed=1, type=Initial 00, reserved=00, PN len=1 byte)
  08 11 12 13 14 15 16 17 18   -> DCID (client's SCID)
  08 01 02 03 04 05 06 07 08   -> SCID (server's CID)

Decrypted QUIC payload (using server_initial_secret):
  02 | ...                     -> ACK frame (0x02) acknowledging client Initial PN 0
  06 | 00 | len | <ServerHello> -> CRYPTO frame (0x06, offset 0):
    ServerHello
      supported_versions: TLS 1.3
      cipher_suite: TLS_AES_128_GCM_SHA256
      key_share: x25519 (server public key)
```

With both `key_share` values exchanged, client and server compute the shared ECDHE secret and derive **Handshake keys**—true confidentiality begins here.

**2b. Server Handshake (`EncryptedExtensions` + `Certificate` + `Finished`, encrypted with Handshake keys):**

```text
QUIC Handshake long header (packet 2, coalesced in the same UDP datagram):
  e0 | 00 00 00 01 | 08 11 12 13 14 15 16 17 18 | 08 01 02 03 04 05 06 07 08 | length | 00

  e0                           -> byte 0 = 11 10 00 00 (long=1, fixed=1, type=Handshake 10, reserved=00, PN len=1 byte)
  00 00 00 01                  -> version 1
  08 11 12 13 14 15 16 17 18   -> DCID (client's CID)
  08 01 02 03 04 05 06 07 08   -> SCID (server's CID)
  length | 00                  -> packet length (varint) + 1-byte packet number = 0

Decrypted QUIC payload (using server Handshake key):
  06 | 00 | len | <TLS 1.3 Handshake flight>

  QUIC CRYPTO frame (type 0x06, offset 0):
    EncryptedExtensions (ALPN: h3)
    Certificate (foo.com)
    CertificateVerify (signature over handshake)
    Finished (verify_data)
```

**2c. Client Handshake (`Finished`, encrypted with Handshake keys):**

The client verifies the server's certificate and `Finished` MAC, then replies with a QUIC Handshake packet (`e0`) carrying an `ACK` for server Handshake PN 0 and a `CRYPTO` frame with the client's 36-byte TLS 1.3 `Finished` message (type `0x14`, 3-byte length `0x000020`, 32-byte SHA-256 `verify_data`):

```text
UDP header (8 bytes):
  c3 50 | 01 bb | 00 5d | checksum
  50000 | 443   | 93    | csum

QUIC Handshake long header (inside UDP payload, 85 bytes total):
  e0 | 00 00 00 01 | 08 01 02 03 04 05 06 07 08 | 08 11 12 13 14 15 16 17 18 | 3d | 00

  e0                           -> byte 0 = 11 10 00 00 (long=1, fixed=1, type=Handshake 10, reserved=00, PN len=1 byte)
  00 00 00 01                  -> version 1
  08 01 02 03 04 05 06 07 08   -> DCID len (8) + Server's Connection ID
  08 11 12 13 14 15 16 17 18   -> SCID len (8) + Client's Connection ID
  3d                           -> 1-byte varint packet length = 61 bytes (1 B PN + 44 B payload + 16 B AEAD tag)
  00                           -> 1-byte packet number = 0 (Handshake PN space starts at 0)

Decrypted QUIC payload (44 bytes, using client Handshake key):
  [02 00 00 00 00]  [06 00 24  14 00 00 20  <32-byte HMAC-SHA256 verify_data>]

  02 00 00 00 00               -> ACK frame (0x02): largest_acked=0, delay=0, range_count=0, first_range=0
  06 00 24                     -> CRYPTO frame (0x06): offset=0, length=36 bytes (0x24)
    14                         -> TLS HandshakeType: Finished (20)
    00 00 20                   -> TLS message length: 32 bytes
    <32 bytes>                 -> verify_data = HMAC-SHA256(finished_key, transcript_hash)
```

Both sides now derive **1-RTT application keys** and switch to the compact Short Header (`0x40`). (In practice, the client can coalesce Step 3's 1-RTT packet into this same UDP datagram right after the 85-byte Handshake packet.)

#### Step 3: Control Streams (`SETTINGS`)

Unlike HTTP/2, HTTP/3 has **no `SETTINGS` ACK** frame and no reply on the peer's control stream (it is unidirectional). Instead, each side independently opens its own long-lived unidirectional control stream (`2` for client, `3` for server) inside a **1-RTT Short Header** packet (`0x40` = `01 0 00 0 00`: short header, fixed bit, 1-byte PN) with `FIN=0` (`0x0a`), and QUIC's transport `ACK` frame (`0x02`) confirms packet delivery.

**3a. Client Control Stream (Client -> Server, Stream `2`):**

```text
UDP header (8 bytes):
  c3 50 | 01 bb | length | checksum
  50000 | 443   | len    | csum

QUIC Short Header (client -> server, 1-RTT application key):
  40 | 01 02 03 04 05 06 07 08 | 01
  SH | 8-byte DCID (server's)  | PN = 1

Decrypted QUIC STREAM frame:
  0a | 02       | 03     | 00 04 00
  ST | stream 2 | len 3  | HTTP/3 payload (LEN=1, FIN=0 -> control stream stays open)

HTTP/3 control stream bytes:
  [00]                          [04       | 00]
  unidirectional stream type 0   HTTP/3 frame: SETTINGS (0x04), length = 0
  (Control — prefix, not a frame)
```

**3b. Server Control Stream (Server -> Client, Stream `3`):**

```text
UDP header (8 bytes):
  01 bb | c3 50 | length | checksum
  443   | 50000 | len    | csum

QUIC Short Header (server -> client, 1-RTT application key):
  40 | 11 12 13 14 15 16 17 18 | 01
  SH | 8-byte DCID (client's)  | PN = 1

Decrypted QUIC payload:
  02 01 00 00 00                -> ACK frame (0x02) acknowledging client 1-RTT PN 1
  0a | 03       | 03     | 00 04 00
  ST | stream 3 | len 3  | HTTP/3 payload (LEN=1, FIN=0 -> control stream stays open)

HTTP/3 control stream bytes:
  [00]                          [04       | 00]
  unidirectional stream type 0   HTTP/3 frame: SETTINGS (0x04), length = 0
  (Control — prefix, not a frame)
```

#### Step 4: Client Request on Stream 0 (`HEADERS` + `DATA`)

The client opens bidirectional stream `0` for this request and writes both HTTP/3 frames (`56 + 15 = 71` bytes, encoded as 2-byte QUIC varint `40 47`) inside a QUIC `STREAM` frame with `FIN=1` (`0x0b`), half-closing the client->server direction of Stream `0`:

```text
QUIC Short Header (client -> server):
  40 | 01 02 03 04 05 06 07 08 | 02
  SH | 8-byte DCID             | PN = 2

Decrypted QUIC STREAM frame header:
  0b | 00       | 40 47
  ST | stream 0 | len = 71 bytes (LEN=1, FIN=1 -> ends request)
```

**1. `HEADERS` frame** (`56` bytes total: 2-byte frame header + `54`-byte QPACK block):

```text
Raw bytes (56 bytes):
  01 36 00 00 d4 d7 c1 50 07 66 6f 6f 2e 63 6f 6d
  5f 20 21 61 70 70 6c 69 63 61 74 69 6f 6e 2f 78
  2d 77 77 77 2d 66 6f 72 6d 2d 75 72 6c 65 6e 63
  6f 64 65 64 54 02 31 33
```

Byte-by-byte breakdown:

| Hex Bytes | Field / QPACK Encoding | Meaning |
|-----------|------------------------|---------|
| `01` | Frame type | `HEADERS` |
| `36` | Frame length | `54` bytes (`0x36`) |
| `00 00` | QPACK prefix (`Required Insert Count = 0`, `Base = 0`) | Static table / literals only |
| `d4` | Static index `20` | `:method: POST` |
| `d7` | Static index `23` | `:scheme: https` |
| `c1` | Static index `1` | `:path: /` |
| `50 07 66 6f 6f 2e 63 6f 6d` | Name ref static `0` (`50`) + len `7` (`07`) + ASCII | `:authority: foo.com` |
| `5f 20 21 61 70 70 6c 69 63 61 74 69 6f 6e 2f 78 2d 77 77 77 2d 66 6f 72 6d 2d 75 72 6c 65 6e 63 6f 64 65 64` | Name ref static `47` (`5f 20`) + len `33` (`21`) + ASCII | `content-type: application/x-www-form-urlencoded` |
| `54 02 31 33` | Name ref static `4` (`54`) + len `2` (`02`) + ASCII | `content-length: 13` |

**2. `DATA` frame** (`15` bytes total: 2-byte frame header + `13`-byte body):

```text
Raw bytes (15 bytes):
  00   | 0d     | 73 61 79 3d 48 69 26 74 6f 3d 4d 6f 6d
  DATA | len 13 | "say=Hi&to=Mom"
```

#### Step 5: Server Response on Stream 0 (`HEADERS`)

The server replies to `192.0.2.1:50000` on the same bidirectional stream `0` with an `18`-byte `HEADERS` frame inside a QUIC 1-RTT Short Header packet (`STREAM` frame `0x0b` with `FIN=1`), closing the server->client direction:

```text
UDP header (8 bytes):
  01 bb | c3 50 | length | checksum
  443   | 50000 | len    | csum

QUIC Short Header (server -> client, 1-RTT application key):
  40 | 11 12 13 14 15 16 17 18 | 02
  SH | 8-byte DCID (client's)  | PN = 2

Decrypted QUIC STREAM frame header:
  0b | 00       | 12
  ST | stream 0 | len = 18 bytes (LEN=1, FIN=1 -> ends response)

Raw HTTP/3 bytes (18 bytes):
  01 10 00 00 d9 5f 26 0a 74 65 78 74 2f 70 6c 61 69 6e
```

Byte-by-byte breakdown:

| Hex Bytes | Field / QPACK Encoding | Meaning |
|-----------|------------------------|---------|
| `01` | Frame type | `HEADERS` |
| `10` | Frame length | `16` bytes (`0x10`) |
| `00 00` | QPACK prefix (`Required Insert Count = 0`, `Base = 0`) | Static table / literals only |
| `d9` | Static index `25` | `:status: 200` |
| `5f 26 0a 74 65 78 74 2f 70 6c 61 69 6e` | Name ref static `53` (`5f 26`) + len `10` (`0a`) + ASCII | `content-type: text/plain` |

With `FIN=1` sent in both directions, **Stream `0` is now closed and finished** (`HTTP/3 200 OK`, `content-type: text/plain`, empty body). The QUIC connection and control streams `2`/`3` remain open, ready for the client's next HTTP request on Stream `4`.

---

## 4. References

- [RFC 768, UDP](https://www.rfc-editor.org/rfc/rfc768)
- [RFC 9000, QUIC](https://www.rfc-editor.org/rfc/rfc9000)
- [RFC 9001, Using TLS to Secure QUIC](https://www.rfc-editor.org/rfc/rfc9001)
- [RFC 9114, HTTP/3](https://www.rfc-editor.org/rfc/rfc9114)
- [RFC 9204, QPACK](https://www.rfc-editor.org/rfc/rfc9204)
- [HTTP](/post/network/http/)
