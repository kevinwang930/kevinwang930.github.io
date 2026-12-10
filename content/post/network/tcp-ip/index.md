---
title: "Common TCP based protocols packet analysis"
date: 2024-07-22T17:00:32+08:00
categories:
- network
- tcp/ip
tags:
- network
- tcp/ip
keywords:
- tcp/ip
- network
#thumbnailImage: //example.com/image.jpg
---
本文介绍常见网络协议的报文
<!--more-->

# OSI model


The open System interconnection model is a conceptual framework that divides network communication functions into seven layers.

![osi](images/osi.png)

## IP 

Internet Protocol packet structure is used for data transmission in computer networks

![ip](images/ip.png)


IP packet fields:

* Version(4 bits) 
* IHL internet header length (4 bits) HE-LEN-bytes = number * 4
* type of service (8 bits) 
* total length (16 bits) total length of ip packet from minimum 20 bytes to maximum 65535 bytes
* identification if the ip package is fragmented then each fragmented packet will use the same 16 bit identification number to identify to which IP packet they belong to
* IP flags(3 bits)
  1. always 0
  2. don't fragment bit
  3. more fragment bit set on all fragmented packets except for the last one.
* fragment offset (13 bits)  specify the position of the fragment in the original fragmented ip packet. all fragment length must be multiply of 8
* time-to0live(8 bits) everytime an ip packet passes through a router, this field is decremented by 1. once it hits 0 , the router will drop the packet and sends an icmp exceeded message to sender.
* protocol(8 bits) which protocol is encapsulated in the IP packet tcp 6 udp 17
* header checksum (16 bits) header checksum
* source address(32 bits)
* destination address (32 bits)
* ip option variable length

## TCP

Transmission Control Protocol is a communications standard that enables application programs and computing devices to exchange message over a network. It is designed to send packets across the internet and ensure the successful delivery of data and messages over networks.

![tcp](images/tcp.png)
* Source Port (16 bits)
* Destination Port (16 bits)
* Sequence Number (32 bits) ensures the data is received in proper order by ordered segmenting and reassembling them at the receiving end.
* Acknowledgement Number (32 bits) if ACK flag is set then the value of this field is the next sequence number that the sander of ACK is expecting. 
* Data offset (4 bits) specify the size of TCP header in 32-bit words.
* reserved(4 bits)
* flag(8 bits)
  1. congestion window reduced (CWR)
  2. ECN-Echo
  3. URG urgent pointer field 
  4. ACK Acknowledgement field
  5. PSH Push function. Asks to push the buffered data to the receiving application.
  6. RST reset the connection.
  7. SYN Synchronize sequence numbers.
  8. FIN last packet from sender
* Window Size (16 bits) the size of the receive window, which specifies the number of window size units that the sender of this segment is currently willing to receive
* CheckSum(16 bits) error checking of tcp header
* Urgent pointer(16 bits) if the URG is set, then this field is an offset from the sequence number indicating the last urgent data byte.
* Options (Variable 0-320 bits, in units of 32 bits)
  1. maximum segment size (4 bytes) 
  2. window scale (3 bytes)

### TCP connection

TCP is connection-oriented and full-duplex: both endpoints synchronize sequence numbers before exchanging data (3-way handshake) and close each direction independently when finished (4-way close). Both `SYN` and `FIN` consume **1 sequence number** even when carrying 0 payload bytes, so every control transition can be reliably acknowledged.

#### Opening Handshake (3-Way Handshake)

![tcp-handshake](images/tcp-handshake.png)

Why three packets instead of two? Both sides must exchange their own **Initial Sequence Number (ISN)** and confirm that the peer received it (while negotiating options like `MSS` and `Window Scale`). With only two packets, the server would not know whether its own ISN reached the client.

**Worked example:** Client `192.0.2.1:50000` (`0xc350`, `ISN = 1000`) connects to Server `192.0.2.2:443` (`0x01bb`, `ISN = 5000`), negotiating `MSS = 1460` (`0x05b4`):

```plantuml
@startuml
participant "Client\n(192.0.2.1:50000)" as C
participant "Server\n(192.0.2.2:443)" as S

note over S : LISTEN
C -> S ++ #D6EAF8 : 1. SYN (seq=1000, ack=0, MSS=1460)
note over C : SYN_SENT
note over S : SYN_RCVD
S -> C ++ #D5F5E3 : 2. SYN+ACK (seq=5000, ack=1001, MSS=1460)
deactivate S
C -> S : 3. ACK (seq=1001, ack=5001)
deactivate C
note over C, S : ESTABLISHED (both directions ready for data)
@enduml
```

```text
TCP header field order (20 bytes + optional 4-byte MSS):
  src   | dst   | seq         | ack         | off/flg | win   | csum | urg   | [options]

1. Client -> Server: SYN (CLOSED -> SYN_SENT, 24 bytes)
  c3 50 | 01 bb | 00 00 03 e8 | 00 00 00 00 | 60 02   | ff ff | csum | 00 00 | 02 04 05 b4
  50000 | 443   | seq = 1000  | ack = 0     | 24B SYN | 65535 | csum | 0     | MSS = 1460

2. Server -> Client: SYN + ACK (LISTEN -> SYN_RCVD, 24 bytes)
  01 bb | c3 50 | 00 00 13 88 | 00 00 03 e9 | 60 12   | ff ff | csum | 00 00 | 02 04 05 b4
  443   | 50000 | seq = 5000  | ack = 1001  | 24B S+A | 65535 | csum | 0     | MSS = 1460

3. Client -> Server: ACK (Client -> ESTABLISHED; Server on receipt -> ESTABLISHED, 20 bytes)
  c3 50 | 01 bb | 00 00 03 e9 | 00 00 13 89 | 50 10   | ff ff | csum | 00 00
  50000 | 443   | seq = 1001  | ack = 5001  | 20B ACK | 65535 | csum | 0
```

* Flags byte (`CWR|ECE|URG|ACK|PSH|RST|SYN|FIN`): `0x02` = `SYN`, `0x12` = `SYN | ACK`, `0x10` = `ACK`.
* Data offset nibble: `0x60` = `6 × 4 = 24` bytes (includes the 4-byte `MSS` option `02 04 05 b4`); `0x50` = `5 × 4 = 20` bytes (no options).

#### TLS 1.3 Handshake (Over `ESTABLISHED` TCP)

For HTTPS (port `443`), once TCP reaches `ESTABLISHED`, TLS 1.3 runs a **1-RTT cryptographic handshake** inside TCP `PSH|ACK` (`0x18`) segments before any application data is sent:

```plantuml
@startuml
participant "Client\n(192.0.2.1:50000)" as C
participant "Server\n(192.0.2.2:443)" as S

note over C, S : TCP ESTABLISHED (seq=1001, ack=5001)
C -> S ++ #D6EAF8 : 1. TLS ClientHello (record 0x16, SNI, key_share: x25519)
S -> C ++ #D5F5E3 : 2a. TLS ServerHello (record 0x16, cipher, key_share: x25519)
note over C, S : Both sides compute ECDHE shared secret -> derive Handshake keys
S -> C : 2b. {EncryptedExtensions, Certificate, CertificateVerify, Finished} (record 0x17)
deactivate S
C -> S : 3. {Finished} (record 0x17, 58 bytes)
deactivate C
note over C, S : Application keys active -> encrypted data flows in TLS 0x17 records
@enduml
```

```text
Every TLS 1.3 record starts with a 5-byte header inside the TCP payload:
  content_type (1B) | legacy_version (2B) | length (2B) | fragment (length bytes)

1. Client -> Server: Plaintext ClientHello (TCP PSH|ACK = 0x18, seq = 1001, ack = 5001)
  TLS Record:
    16 | 03 01 | len | 01 <3B len> <ClientHello>
    HS | TLS10 | len | supported_versions: TLS 1.3, key_share: x25519, SNI: foo.com

2. Server -> Client: Plaintext ServerHello + Encrypted Handshake Flight (TCP PSH|ACK = 0x18)
  TLS Record 1 (plaintext):
    16 | 03 03 | len | 02 <3B len> <ServerHello>
    HS | TLS12 | len | cipher_suite: TLS_AES_128_GCM_SHA256, key_share: x25519
  --> Both sides derive TLS Handshake keys from ECDHE key_share.

  TLS Record 2 (encrypted with server Handshake key; outer type 0x17, inner type 0x16):
    17 | 03 03 | len | <AEAD ciphertext + 16B GCM tag>
    Decrypted payload:
      08 <len> EncryptedExtensions
      0b <len> Certificate (foo.com)
      0f <len> CertificateVerify (signature over handshake transcript)
      14 00 00 20 <32B verify_data> (Finished)
      16 (inner content type = Handshake)

3. Client -> Server: Encrypted Finished (TCP PSH|ACK = 0x18, 58-byte TLS record)
  TLS Record (36B Finished + 1B inner type 0x16 + 16B GCM tag = 53B = 0x0035):
    17 | 03 03 | 00 35 | <53B AEAD ciphertext + tag>
    Decrypted payload:
      14 00 00 20 <32B HMAC-SHA256 verify_data> | 16
      Finished (0x14, 36 bytes)                | inner type = Handshake (0x16)
  --> Both sides derive TLS application traffic keys. Application data now flows in 17 | 03 03 records (inner type 0x17).
```

* Because TLS runs **above** TCP, total connection setup takes **2 RTTs** before the first application byte arrives at the server (1 RTT for TCP `SYN`/`SYN-ACK` + 1 RTT for TLS `ClientHello`/`ServerHello`).

#### Closing Handshake (TLS `close_notify` + TCP 4-Way Orderly Close)

![tcp-handoff](images/tcp-handoff.png)

When TLS is in use, the closing side first sends an authenticated TLS **`close_notify`** alert (`01 00`, inner type `0x15` Alert) inside an encrypted `0x17` record **before** sending TCP `FIN`. Because TCP `FIN` is not cryptographically signed, `close_notify` prevents an attacker from silently truncating the TLS byte stream with a forged TCP `FIN` or `RST`.

Why four TCP packets instead of three? Because TCP is **full-duplex**, each send direction closes independently. When the client calls `close()` and sends `FIN`, it only closes the **client -> server** half; the server immediately acknowledges (`CLOSE_WAIT`) and may continue sending remaining data before its own application calls `close()` and sends `FIN`. *(If the server has no pending data and closes immediately, it can combine steps 2 and 3 into a single `FIN + ACK` segment.)*

**Worked example:** Showing TLS `close_notify` followed by the TCP 4-way close (with `seq = 1001`, `ack = 5001` representing the next sequence numbers at close time):

```plantuml
@startuml
participant "Client (Active Close)\n(192.0.2.1:50000)" as C
participant "Server (Passive Close)\n(192.0.2.2:443)" as S

note over C, S : TCP ESTABLISHED + TLS Active
C -> S : 0. TLS close_notify (record 0x17, encrypted alert 01 00, 24 B)
C -> S ++ #F9E79F : 1. FIN+ACK (seq=1001, ack=5001)
note over C : FIN_WAIT_1
note over S : CLOSE_WAIT (server may finish sending data + close_notify)
S -> C : 2. ACK (seq=5001, ack=1002)
note over C : FIN_WAIT_2
S -> C ++ #FAD7A0 : 3. FIN+ACK (seq=5001, ack=1002)
note over S : LAST_ACK
deactivate S
note over C : TIME_WAIT (waits 2 * MSL)
C -> S : 4. ACK (seq=1002, ack=5002)
deactivate C
note over S : CLOSED
note over C : CLOSED (after 2 * MSL)
@enduml
```

```text
0. Client -> Server: TLS close_notify Alert (before TCP FIN, inside TCP PSH|ACK = 0x18)
  TLS Record (2B alert + 1B inner type 0x15 + 16B GCM tag = 19B = 0x0013):
    17 | 03 03 | 00 13 | <19B AEAD ciphertext + tag>
    Decrypted payload: 01 00 (warning, close_notify) | 15 (inner type = Alert)

1. Client -> Server: FIN + ACK (Client: ESTABLISHED -> FIN_WAIT_1; Server -> CLOSE_WAIT)
  c3 50 | 01 bb | 00 00 03 e9 | 00 00 13 89 | 50 11   | ff ff | csum | 00 00
  50000 | 443   | seq = 1001  | ack = 5001  | 20B F+A | 65535 | csum | 0

2. Server -> Client: ACK (Client -> FIN_WAIT_2; Server remains in CLOSE_WAIT)
  01 bb | c3 50 | 00 00 13 89 | 00 00 03 ea | 50 10   | ff ff | csum | 00 00
  443   | 50000 | seq = 5001  | ack = 1002  | 20B ACK | 65535 | csum | 0

3. Server -> Client: FIN + ACK (Server -> LAST_ACK; Client -> TIME_WAIT)
  01 bb | c3 50 | 00 00 13 89 | 00 00 03 ea | 50 11   | ff ff | csum | 00 00
  443   | 50000 | seq = 5001  | ack = 1002  | 20B F+A | 65535 | csum | 0

4. Client -> Server: ACK (Server -> CLOSED; Client -> CLOSED after 2 * MSL)
  c3 50 | 01 bb | 00 00 03 ea | 00 00 13 8a | 50 10   | ff ff | csum | 00 00
  50000 | 443   | seq = 1002  | ack = 5002  | 20B ACK | 65535 | csum | 0
```

* Flags `0x11` = `FIN | ACK` (`ACK` is always set on segments after the initial `SYN`). Notice how `FIN` consumes 1 sequence number (`1001 -> ack 1002`, `5001 -> ack 5002`).
* **Why `TIME_WAIT` (`2 × MSL`)?** Two reasons: (1) if the client's final `ACK` (packet 4) is lost, the server retransmits `FIN` and the client is still alive to re-`ACK` it; (2) any delayed old segments from this 4-tuple expire in the network before a new connection can reuse the same ports.

### Conditions under which a TCP connection is terminated

TCP recovers from transient segment loss by retransmission while the connection remains in `ESTABLISHED`. Termination occurs only when (1) either endpoint completes an orderly or abortive close, or (2) the local TCP implementation determines that the peer is no longer reachable within its retransmission or keepalive policy.

A single discarded IP datagram is therefore not equivalent to connection failure. Connection failure is a transport-layer decision based on sustained non-acknowledgement, an explicit control segment (`FIN` / `RST`), or local/remote policy.

#### Recovery that preserves the connection

| Condition | TCP behavior |
|-----------|--------------|
| Isolated loss or reordering | Retransmission and reassembly; connection remains `ESTABLISHED` |
| Transient congestion within retransmission limits | Retransmission with RTO backoff; congestion window may decrease |
| Short path interruption if acknowledgements resume before give-up | Connection may remain `ESTABLISHED` |

#### Explicit termination

| Mechanism | Semantics |
|-----------|-----------|
| `FIN` | Orderly close: each side ceases sending after delivering remaining data according to the closing handshake |
| `RST` | Abortive close: the connection control block is discarded; unacknowledged data is not guaranteed to be delivered |
| Application `close()` or process termination | The local stack emits `FIN` or `RST` according to connection state and whether unread data remains |
| Middlebox-generated `RST` | Observed by the endpoint as a peer reset; the connection is aborted |

#### Path failure elevated to connection abort

The following conditions convert prolonged network disruption into connection termination:

| Cause | Outcome |
|-------|---------|
| Exhaustion of retransmission attempts | After unanswered retransmissions under RTO backoff, the implementation aborts the connection; the application typically observes a timeout or write error (e.g. `ETIMEDOUT`, `EPIPE`) |
| Keepalive failure | With `SO_KEEPALIVE` (or an equivalent probe), unanswered keepalive probes cause the connection to be closed as dead |
| Persistent unreachability (link or routing loss) | Retransmissions fail until the same give-up threshold; some implementations abort earlier on hard ICMP errors |
| Half-open connection after peer crash | The surviving endpoint may remain `ESTABLISHED` until it transmits data or a keepalive and receives no acknowledgement (or receives `RST` if the peer port is closed) |
| Local or intermediary policy | Local limits (e.g. retry caps comparable to Linux `tcp_retries2`), firewall rules, or idle timeouts on NAT or load balancers remove state; subsequent segments fail or elicit `RST` |

```text
IP datagram loss          -> retransmission; connection usually retained
Sustained non-ACK         -> RTO give-up or keepalive failure -> abort
Peer FIN / RST            -> orderly close or abort
```

#### Application-visible consequences

After abort or close completes, further I/O on the socket fails. Data that was buffered locally and never acknowledged is not reliable delivery. A subsequent `connect()` establishes a **new** TCP connection with new sequence-number state; it does not resume the prior session. Application protocols layered on TCP (HTTP, WebSocket, MQTT, Redis RESP, and others) must reconnect and re-establish their own session semantics.

```text
Endpoint A  <--- TCP connection --->  Endpoint B
                      |
            path unusable beyond retry/keepalive budget
                      |
            local abort (or RST received)
                      |
            application I/O error; new handshake required for recovery
```

#### Parameters that govern detection latency

Defaults below are the common **Linux** values (`sysctl` / `tcp(7)`). Other operating systems use different names and defaults.

| Parameter | Linux default | Approximate effect on detection |
|-----------|---------------|----------------------------------|
| `net.ipv4.tcp_retries2` | `15` | Unanswered retransmissions on an established connection before abort. With exponential RTO backoff this is typically on the order of **~13–30 minutes** (depends on the current RTO), not seconds. |
| `net.ipv4.tcp_keepalive_time` | `7200` s (2 h) | **System default** idle time before the first keepalive probe, used when `SO_KEEPALIVE` is on and the application has **not** set `TCP_KEEPIDLE`. Applications may override this per socket (Redis does; see below). |
| `net.ipv4.tcp_keepalive_intvl` | `75` s | System default interval between subsequent keepalive probes (also overridable per socket via `TCP_KEEPINTVL`). |
| `net.ipv4.tcp_keepalive_probes` | `9` | System default probe count before abort (overridable via `TCP_KEEPCNT`). With untouched defaults, worst-case idle detection ≈ `7200 + 75 × 9` = **7875 s (~2 h 11 min)**. |

**Per-socket override (example: Redis).** Redis `tcp-keepalive` (default **300** in `redis.conf`) calls `anetKeepAlive`, which enables `SO_KEEPALIVE` and sets `TCP_KEEPIDLE = 300`, `TCP_KEEPINTVL = 100` (interval/3), `TCP_KEEPCNT = 3` on that fd—explicitly replacing the 7200 s system idle default for Redis client connections. Detection on those sockets is therefore on the order of a few minutes, not two hours. The `anet.c` comment notes that the OS defaults are otherwise too long to be useful.

| NAT / load-balancer idle timeout | Implementation-defined (often **30 s–5 min** for TCP; highly variable) | Mapping removed while the application is idle; the next send fails or receives `RST`. Frequently **shorter** than Linux keepalive defaults, so middleboxes often fail the path before kernel keepalive does. |
| Application-level heartbeat | None in TCP; set by the protocol or client library | Detects failure on the order of the heartbeat interval (seconds to tens of seconds is common), independent of kernel keepalive. |

Keepalive probes are sent only when the socket option is enabled; many applications never enable `SO_KEEPALIVE` and instead rely on their own heartbeat or on the next write hitting retransmission give-up (`tcp_retries2`).

**Conclusion.** Transient network errors are absorbed by retransmission. Connection drop results from sustained non-acknowledgement, explicit `FIN`/`RST`, or operating-system and middlebox policy—not from an individual lost packet.

## WebSocket

WebSocket provides simultaneous two-way communication channel over a single TCP connection. 
WebSocket handshake uses the HTTP Upgrade header to change from the HTTP protocol to the WebSocket protocol.


### Opening handshake

Example Request
```
GET /chat HTTP/1.1
Host: server.example.com
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Key: x3JJHMbDL1EzLkh9GBhXDw==
Sec-WebSocket-Protocol: chat, superchat
Sec-WebSocket-Version: 13
Origin: http://example.com
```

Example Response

```

HTTP/1.1 101 Switching Protocols
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Accept: HSmrc0sMlYUkAGmm5OPpG2HaGWk=
Sec-WebSocket-Protocol: chat

```

### Frame-based message

Client and Server can send data messages(text or binary) and control messages(close, ping, pong) to each other. A message is composed of one or more frames.

Fragmentation allows a message to be split into two or more frames. It enables sending messages with initial data available but complete length unknown. Without fragmentation, the whole message must be sent in one frame, so the complete length is needed before the first byte can be sent, which requires a buffer.


#### Frame Structure
Unfragmented message `FIN = 1` and `opcode` $\neq$ `0`
fragmented message 
1. first frame `FIN = 0` and `opcode` $\neq$ `0`
2. zero or more frames `FIN = 0` and `opcode = 0`
3. final frame `FIN = 1` and `opcode = 0`

![frame](images/frame.png)

#### Opcodes

![opcode](images/opcode.png)








## TLS
Transport Layer Security is a cryptographic protocol designed to provide communications security over a computer network.
TLS works as upgrade and substitution of SSL.



## MQTT

MQTT is a lightweight, publish-subscribe, machine to machine network protocol. originally developed by IBM to monitor oil pipelines.


### Data representation
* Bits 
* Two Byte Integer
