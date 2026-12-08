---
title: "Cryptographic Primitives: Hashing and Encryption"
date: 2026-07-23T12:20:11+08:00
categories:
- computer
- encryption
tags:
- security
- encryption
- cryptography
keywords:
- encryption
---

Networked software relies on several cryptographic building blocks: hashing, password hashing, encryption, key agreement, and key derivation. Each solves a different problem. This post gives a plain overview of these classes, explains how common algorithms work, and shows how protocols like HTTPS combine them.

<!--more-->

---

## 1. Overview

Modern cryptography is not a single algorithm; it is a small set of building blocks that address different security goals—integrity, confidentiality, authentication, and key management:

- **Hashing** produces a fixed-size, one-way fingerprint of data to check integrity. **Password hashing** adapts this idea for user credentials by making each check intentionally slow and salted.
- **Symmetric encryption** uses one shared secret key to encrypt and decrypt data quickly, making it the standard choice for protecting files, storage, and network traffic.
- **Asymmetric (public-key) cryptography** uses a matched public and private key pair. It enables secure communication between parties without a pre-shared secret, as well as digital signatures that verify identity and origin.
- **Key exchange and derivation** allow two parties to establish a fresh shared secret over an untrusted network and turn it into separate session keys.

In practice, modern systems combine these layers rather than relying on one alone. A typical secure connection (such as HTTPS) uses asymmetric cryptography to verify identity and agree on a shared secret, derives temporary session keys from that secret, and hands bulk traffic off to fast symmetric encryption—all backed by cryptographically secure random number generation (see [Random Number Generation in the JDK](../java-random/)).

| Category | Secret required? | Reversible? | Role | Common examples |
|----------|------------------|-------------|------|-----------------|
| Hashing | No | No | Integrity fingerprint | MD5, SHA-2, SHA-3 |
| Password hashing | Salt (stored) | No | Slow credential verification | bcrypt, Argon2id |
| Symmetric encryption | Shared key | Yes | Fast bulk confidentiality | AES, ChaCha20-Poly1305 |
| Asymmetric cryptography | Key pair | Depends on role | Identity, signatures, key exchange | RSA, ECC (ECDSA, ECDHE) |
| Key derivation | Input secret | No | Deriving session keys | HKDF |

---

## 2. Mechanisms

### 2.1 AES (symmetric encryption)

The **Advanced Encryption Standard (AES)** is the global workhorse for keeping bulk data confidential—from HTTPS web traffic to encrypted laptops and cloud storage. It is a **symmetric** cipher, meaning both sender and receiver share the exact same secret key.

Under the hood, AES is a **block cipher**: it scrambles fixed 16-byte (128-bit) chunks of data. Encrypting each chunk independently (**ECB mode**) is unsafe because identical input blocks produce identical output blocks, leaking patterns in structured data. Real systems therefore wrap AES in a **mode of operation** that chains or randomizes blocks using a unique per-message **nonce** (or IV). Today, **AES-GCM** is the standard choice because it provides **AEAD** (Authenticated Encryption with Associated Data): it both hides the plaintext and attaches a tamper-detection tag.

Standardized in FIPS 197 (2001) to replace DES, AES is built on the Rijndael substitution–permutation network (SPN).

| Property | Value |
|----------|-------|
| Block size | 128 bits (16 bytes) |
| Key sizes | 128, 192, or 256 bits (AES-128 / AES-192 / AES-256) |
| Rounds | 10 (AES-128), 12 (AES-192), or 14 (AES-256) |
| Structure | Substitution–permutation network (Rijndael) |

Each 16-byte block is arranged as a \(4 \times 4\) byte state matrix. Key expansion derives one 128-bit round key per round (`K0` through `K10` for AES-128). Encryption begins with an initial `AddRoundKey` (`State ⊕ K0`), runs \(N - 1\) full rounds of four reversible steps, and finishes with a final round that omits `MixColumns`:

1. **SubBytes** — replaces each byte through a fixed 16×16 nonlinear lookup table (the AES S-box, indexed by high and low nibbles) to resist linear and differential cryptanalysis.
2. **ShiftRows** — cyclically shifts rows 0, 1, 2, and 3 left by 0, 1, 2, and 3 bytes.
3. **MixColumns** — mixes the four bytes in each column via matrix multiplication over \(GF(2^8)\) (omitted in the final round so decryption mirrors encryption).
4. **AddRoundKey** — XORs the state matrix with the current round key \(K_r\).

![AES-128 internal encryption procedure and 4x4 state matrix transformations](images/aes-procedure.svg)

#### AES S-box generation

Unlike older ciphers whose substitution tables were hand-picked, every entry in the 16×16 AES S-box is generated deterministically from a two-step formula applied to each input byte \(a \in \{\texttt{0x00}, \dots, \texttt{0xFF}\}\):

1. **Multiplicative inverse in \(GF(2^8)\):** Represent the 8 bits of \(a\) as a degree-\(\le 7\) polynomial \(a(x)\) with coefficients in \(\{0, 1\}\) (where addition and subtraction are both XOR). Multiplying two such polynomials can reach degree 14 and overflow 8 bits, so arithmetic is taken **modulo** the irreducible degree-8 polynomial \(m(x) = x^8 + x^4 + x^3 + x + 1\)—wrapping every result back into 8 bits while guaranteeing every non-zero byte has a unique inverse \(b(x)\) satisfying:
   \[
   a(x) \cdot b(x) \equiv 1 \pmod{x^8 + x^4 + x^3 + x + 1}
   \]
   (For example, for \(a = \texttt{0x02}\), \(a(x) = x\) and \(b = \texttt{0x8D}\) gives \(x(x^7 + x^3 + x^2 + 1) = x^8 + x^4 + x^3 + x \equiv 1 \pmod{m(x)}\).) By convention, \(\texttt{0x00}\) maps to \(\texttt{0x00}\). This step supplies strong nonlinearity.
2. **Affine transformation over \(GF(2)\):** XOR five circular left rotations of \(b\) with the constant \(\texttt{0x63}\):
   \[
   S(a) = b \oplus \mathrm{rotl}(b,1) \oplus \mathrm{rotl}(b,2) \oplus \mathrm{rotl}(b,3) \oplus \mathrm{rotl}(b,4) \oplus \texttt{0x63}
   \]
   This breaks the clean algebraic structure of inversion and guarantees no fixed points (\(S(a) \neq a\)) or opposite fixed points (\(S(a) \neq \bar{a}\)).

For decryption, the **inverse S-box** simply reverses the two steps: undo the affine transform first, then take the multiplicative inverse in \(GF(2^8)\). In practice, implementations precompute both 256-byte tables once so `SubBytes` is a single table lookup.

![How the AES S-box is generated: GF(2^8) inverse and affine transform with worked example](images/aes-sbox.svg)

**AES-GCM** turns the AES block cipher into an authenticated stream cipher:

- **Confidentiality (CTR mode):** AES encrypts successive `(nonce ‖ counter)` blocks to generate a keystream, which is XORed with the plaintext.
- **Authenticity (GHASH):** Independently, a polynomial authenticator over \(GF(2^{128})\) absorbs any unencrypted associated data (such as packet headers) plus the ciphertext and produces a 128-bit authentication tag. Decryption recomputes the tag and rejects the entire record on any mismatch.
- **Nonce rule:** Never reuse a `(key, nonce)` pair—doing so leaks the XOR of two plaintexts and allows an attacker to forge GHASH tags.

Keys and IVs/nonces must come from a CSPRNG. The CBC diagram below illustrates how a random **IV** chains across 128-bit blocks so identical plaintext blocks never produce identical ciphertext blocks (modern protocols pair this same unique-IV rule with counter mode and authentication in AES-GCM):

![AES CBC mode block chaining with an Initial Vector (IV)](images/aes-symmetric.svg)

```bash
openssl rand -out aes.key 16   # 128-bit key
```

### 2.2 MD5 (hash)

**MD5** (Message-Digest Algorithm 5, designed by Ronald Rivest in 1991) turns any input—whether a short sentence or a gigabyte disk image—into a fixed **128-bit** (32-hex-character) fingerprint. It was designed to be one-way and fast, and for years it was widely used to verify downloads and sign certificates. Today, however, MD5 is **cryptographically broken**: an attacker can intentionally craft two different files that produce the exact same MD5 digest in seconds. You still encounter MD5 as a casual checksum for accidental corruption, but it must not be used for security.

Internally, MD5 uses the Merkle–Damgård construction over **512-bit** blocks:

![MD5 compression overview](images/md5.png)

1. **Padding:** Append a single `1` bit, then `0` bits until the message length is congruent to \(448 \pmod{512}\), and finally append the original message length as a 64-bit little-endian integer.
2. **State initialization:** Maintain four 32-bit registers \((A, B, C, D)\) initialized to fixed constants (`0x67452301`, `0xefcdab89`, `0x98badcfe`, `0x10325476`).
3. **Compression:** Each 512-bit block is split into sixteen 32-bit words and processed through **4 rounds of 16 operations** (64 steps total). Each step mixes one message word, a sine-derived constant, and a round-specific bitwise nonlinear function (\(F, G, H, I\)) into \((A, B, C, D)\) using modular addition and bit rotation.
4. **Output:** After each block, the updated registers are added back to the block’s input state. After the final block, concatenating \((A, B, C, D)\) yields the 128-bit digest.

**Security status.** Because collision attacks are practical, do not use MD5 for certificates, code signing, or adversary-facing integrity. Prefer SHA-256 or stronger for security digests. Password storage needs a slow password hash — bcrypt (§2.8), Argon2id, scrypt, or PBKDF2 — rather than any bare digest.

### 2.3 SHA family (hash)

The **SHA** (**Secure Hash Algorithm**) family is the NIST-standardized suite of cryptographic hash functions that succeeded MD5. Whenever you verify a software download’s `sha256sum`, look at a Git commit hash, or inspect a TLS certificate signature, you are seeing a SHA hash at work. Modern protocols rely on **SHA-2** and **SHA-3**, while the older **SHA-1** is retired for security because practical collision attacks against it have been demonstrated.

Although grouped under one name, the three generations differ substantially in internal design and security margin:

| Family | Digest sizes | Internal construction | Status |
|--------|--------------|-----------------------|--------|
| SHA-1 | 160 bits | Merkle–Damgård (80 rounds on 512-bit blocks) | Deprecated for signatures and certificates; practical collisions exist |
| SHA-2 | 224 / 256 / 384 / 512 bits | Merkle–Damgård with Davies–Meyer compression (64 rounds for SHA-256; 80 rounds on 64-bit words for SHA-512) | Current default for most protocols (`SHA-256`, `SHA-384`, `SHA-512`) |
| SHA-3 | 224 / 256 / 384 / 512 bits | Keccak **sponge** construction (1600-bit permutation; absorb blocks, then squeeze output) | Modern alternative with a completely different design from SHA-2 |

SHA-2 processes padded blocks through bitwise rotations, choices, majority functions, and round constants derived from cube roots of primes; because of its Merkle–Damgård chaining, raw SHA-2 is susceptible to length-extension attacks if misused as `H(key ‖ msg)` (which is why **HMAC** wraps it in two nested passes). SHA-3’s Keccak sponge avoids length-extension attacks by design. **SHA-256** and **SHA-384** are the standard hashes inside HMAC, digital signatures, and HKDF (§2.7).

### 2.4 RSA (public-key cryptosystem)

Symmetric ciphers like AES require both sides to already share a secret key—but how do you send a secret to a website or stranger you have never met before? **RSA** (Rivest–Shamir–Adleman, 1977) solves this with two mathematically linked keys: a **public key** anyone can use to lock a message (or verify a signature) and a **private key** only the owner holds to unlock it (or create a signature). Its security rests on a simple asymmetry: multiplying two huge prime numbers is instant, whereas factoring their product back into the original primes is astronomically hard.

Because modular arithmetic on multi-thousand-bit numbers is much slower than AES—and can only encrypt small values—real systems use **hybrid encryption**: RSA wraps a short random symmetric key (or signs a short hash), while AES encrypts the actual file or stream.

![RSA encryption, decryption, and signing](images/rsa-encrypt-sign.svg)

#### Notation

| Write | Read as |
|-------|---------|
| \(n = p \times q\) | **Multiply** primes \(p\) and \(q\). The product \(n\) is later called the **modulus**. |
| \(\varphi(n) = (p-1)(q-1)\) | **Euler totient** of \(n\) (a different number from \(n\) itself). Keep \(\varphi\) secret. Example: \(n=55\) ⇒ \(\varphi=4\times 10=40\). |
| \(\gcd(a,b)\) | **Greatest common divisor**: largest positive integer that divides both \(a\) and \(b\). \(\gcd(e,\varphi)=1\) means \(e\) and \(\varphi\) share no common factor (they are coprime). Example: \(\gcd(3,40)=1\). |
| \(a \bmod n\) | Remainder when \(a\) is divided by \(n\). Example: \(64 \bmod 55 = 9\). |
| \(a \equiv b \pmod{n}\) | **Congruence**: \(a\) and \(b\) have the same remainder mod \(n\). Same idea as \(a \bmod n = b \bmod n\). |

So \(c \equiv m^{e} \pmod{n}\) means: compute \(m^{e}\), take remainder mod \(n\), call it \(c\).

#### Mechanism

**Step A — build keys**

Pick secret primes \(p\) and \(q\).

\[
n = p \times q
\]

\[
\varphi = (p-1)(q-1)
\]

(\(\varphi\) is secret and is **not** \(n\).)

Choose public \(e\) with \(\gcd(e, \varphi) = 1\) (common choice: \(e = 65537\)).

Compute private \(d\) so that:

\[
d \cdot e \equiv 1 \pmod{\varphi}
\]

which means:

\[
d = e^{-1} \bmod \varphi
\]

Publish \((n, e)\). Keep \(d\) (and \(p, q, \varphi\)) secret.

**Step B — encrypt and decrypt**

\[
c \equiv m^{e} \pmod{n}
\]

\[
m \equiv c^{d} \pmod{n}
\]

**Step C — why \(m^{\varphi} \equiv 1 \pmod{n}\)**

Assume \(\gcd(m, n) = 1\). Fermat on each prime:

\[
m^{p-1} \equiv 1 \pmod{p}
\]

\[
m^{q-1} \equiv 1 \pmod{q}
\]

Because \(\varphi = (p-1)(q-1)\):

\[
m^{\varphi} = (m^{p-1})^{q-1} \equiv 1 \pmod{p}
\]

\[
m^{\varphi} = (m^{q-1})^{p-1} \equiv 1 \pmod{q}
\]

So both \(p\) and \(q\) divide \(m^{\varphi}-1\), hence \(n\) does:

\[
m^{\varphi} \equiv 1 \pmod{n}
\]

**Step D — why private \(d\) recovers \(m\)**

From Step A, \(d\cdot e \equiv 1 \pmod{\varphi}\), so for some integer \(k\):

\[
e \cdot d = 1 + k \cdot \varphi
\]

Then:

\[
c^{d} \equiv (m^{e})^{d} \pmod{n}
\]

\[
(m^{e})^{d} = m^{e \cdot d} \pmod{n}
\]

\[
m^{e \cdot d} = m^{1 + k \cdot \varphi} \pmod{n}
\]

\[
m^{1 + k \cdot \varphi} = m \cdot (m^{\varphi})^{k} \pmod{n}
\]

\[
m \cdot (m^{\varphi})^{k} \equiv m \cdot 1^{k} \pmod{n}
\]

\[
m \cdot 1^{k} = m
\]

So \(c^{d} \equiv m \pmod{n}\): \(d\) undoes \(e\).

**Where safety sits.** Computing \(c = m^{e} \bmod n\) is easy with the public key. Getting \(m\) back without \(d\), or factoring \(n\) to rebuild \(\varphi\) and \(d\), is hard for large \(n\). Use OAEP/PSS padding in real systems.

#### Example (toy numbers — not secure)

\[
p = 5,\quad q = 11
\]

\[
n = 5 \times 11 = 55
\]

\[
\varphi = (5-1)(11-1) = 40
\]

\[
e = 3,\quad \gcd(3, 40) = 1
\]

\[
d \cdot 3 \equiv 1 \pmod{40} \implies d = 27
\]

\[
m = 4
\]

\[
c = 4^{3} \bmod 55 = 64 \bmod 55 = 9
\]

\[
9^{27} \bmod 55 = 4 = m
\]

#### Signatures

Sign a **hash** of the message with \(d\); verify with \((n, e)\). Signing authenticates; it does not encrypt.

### 2.5 Elliptic-curve cryptography

**Elliptic-curve cryptography (ECC)** does the same public-key jobs as RSA—establishing shared secrets and creating digital signatures—but achieves equivalent security with **much smaller keys and faster computation**. A 256-bit elliptic-curve key provides roughly the same security margin as a 3072-bit RSA key, which is why modern HTTPS, SSH, and messaging apps prefer ECC.

Instead of multiplying huge primes, ECC defines an “addition” rule for points on a specific curve. Starting from a public base point \(G\), hopping forward \(d\) times to reach a public point \(Q = dG\) is fast, while figuring out the secret hop count \(d\) from \(G\) and \(Q\) is practically impossible. The pictures below use real coordinates for intuition; deployed cryptosystems use the **same group law** over a large finite field \(\mathbb{F}_p\).

#### 2.5.1 Curve and group

A short Weierstrass curve has the form

\[
E:\quad y^{2} = x^{3} + a x + b
\]

with fixed coefficients \(a, b\). Over the reals the set of solutions is a smooth curve (plus a formal **point at infinity** \(\mathcal{O}\)). The figures in this section all use the same example

\[
E:\quad y^{2} = x^{3} + 13.
\]

![Elliptic curve E: y^2 = x^3 + 13](images/elliptic-curve-shape.svg)

Over \(\mathbb{F}_p\) (NIST P-256 / P-384 style), the equation is the same with arithmetic modulo a prime \(p\). Points are pairs \((x, y) \in \mathbb{F}_p^{2}\) on \(E\), together with \(\mathcal{O}\) as the group identity.

**Group law: third point, then flip.** Take any two points \(P\) and \(Q\) on the curve (if \(P = Q\), use the **tangent** at \(P\) instead of a chord). A line meets a cubic in three places, so that line hits the curve again at a unique third point. Reflect that third point across the \(x\)-axis to obtain the sum \(R = P + Q\). Equivalently, if \(P \cdot Q\) denotes the third intersection,

\[
P + Q = -(P \cdot Q).
\]

On the same curve \(E\): the red chord through \(P\) and \(Q\) meets \(E\) a third time; the vertical red segment drops to \(R\) on the lower branch.

![Elliptic-curve point addition on E: chord through P and Q, reflect to R](images/elliptic-curve-add.svg)

The resulting \(+\) is associative and commutative; \(\mathcal{O}\) (the point at infinity) is the identity—vertical lines are said to meet the curve “again” at \(\mathcal{O}\). Implementations never draw lines; they evaluate the same rule with modular formulas on coordinates.

**Scalar multiplication and keys.** For an integer \(k\) and a point \(P\),

\[
k P = \underbrace{P + P + \cdots + P}_{k\ \mathrm{times}},
\]

computed by repeating the group law (often via double-and-add). On the curve:

1. **\(2G = G + G\)** — draw the **tangent** at \(G\); it meets \(E\) again at a third point; flip that point over the \(x\)-axis to get \(2G\).
2. **\(3G = 2G + G\)** — draw the **chord** through \(2G\) and \(G\); again take the third intersection and flip to get \(3G\).
3. Continue: \(4G = 3G + G\), and so on, until \(kG\).

Domain parameters publish a base point \(G\) of large prime order \(n\). The ECC key pair is:

| | Symbol | What it is | Kept secret? |
|--|--------|------------|--------------|
| **Private key** | \(d\) | Random integer in \(\{1,\ldots,n-1\}\) | Yes |
| **Public key** | \(Q = d\, G\) | Point obtained by the scalar walk above | No (published) |
| Base point | \(G\) | Fixed domain parameter | No (public) |

In the figure, orange is the tangent step to \(2G\); purple is the chord step to \(3G\). If the private key were \(d = 3\), the public key would be the point \(Q = 3G\).

![From G to 2G by tangent, then to 3G by adding G](images/elliptic-curve-scalar.svg)

**Hard problem.** Recovering the private key \(d\) from the public pair \((G, Q)\) is the **elliptic-curve discrete logarithm problem (ECDLP)**. For curves with a large prime order and no weak structure, that problem is believed intractable for classical computers at the sizes used in practice (for example 256-bit NIST curves, or Curve25519).

| Curve | Field / form | Typical algorithms |
|-------|--------------|--------------------|
| P-256 (`secp256r1`) | Prime field, short Weierstrass | ECDH, ECDSA |
| P-384 (`secp384r1`) | Prime field, short Weierstrass | ECDH, ECDSA |
| Curve25519 | Prime field, Montgomery | X25519 (ECDH only) |

#### 2.5.2 ECDH and ECDHE (key agreement)

**Elliptic-curve Diffie–Hellman (ECDH)** lets two parties agree on a shared secret over a public wire without ever sending that secret. Each party picks a private secret number, multiplies the public base point \(G\) by it, and sends only the resulting public point. Multiplying the other side’s public point by your own private number lands both sides on the exact same curve point—while an eavesdropper sees only the public points and cannot compute the meeting point.

In the protocol, each party’s **private key** is a secret scalar and the matching **public key** is that scalar times \(G\).

![ECDH: private scalars and public points](images/ecdh-scalar.svg)

1. Domain parameters \((E, G, n)\) are public.
2. Alice’s private key is scalar \(a\); her public key is \(A = a G\).
3. Bob’s private key is scalar \(b\); his public key is \(B = b G\).
4. They exchange only the public keys. Alice computes \(S = a B = (ab)G\); Bob computes \(S = b A = (ba)G\).

An eavesdropper who sees \(A\) and \(B\) but not \(a\) or \(b\) cannot compute \(S\) without solving ECDLP (or a related CDH assumption).

**ECDHE** ("E" for ephemeral) uses **fresh** \(a\) and \(b\) for each run. Compromising a long-term signing key later does not recover past \(S\) values (**forward secrecy**). The shared point (or a coordinate of it) is not used raw as a bulk cipher key; it is passed through a KDF such as **HKDF** (§2.7).

**X25519** is ECDH on **Curve25519** using only the Montgomery \(u\)-coordinate. Private scalars are 32-byte strings that are **clamped** (clear low bits, set a high bit) so every scalar yields a valid, constant-time ladder multiplication. Public keys and the shared secret are 32-byte \(u\)-coordinates. X25519 is key agreement only, not a signature scheme.

#### 2.5.3 ECDSA (signatures)

**ECDSA** (Elliptic Curve Digital Signature Algorithm) lets the holder of a private key stamp a message digest so anyone with the public key can verify that the message came from them and has not been altered. Like RSA signatures, ECDSA proves authenticity and integrity; it does not hide the message.

Concretely, ECDSA signs with the **private key** scalar \(d\) and verifies with the **public key** point \(Q = d G\) on a Weierstrass group (typically P-256 or P-384).

Let \(H(m)\) be a SHA-2 digest of the message, interpreted as an integer modulo \(n\) (the order of \(G\)).

**Sign** (signer knows \(d\)):

1. Choose a fresh secret nonce \(k \in \{1,\ldots,n-1\}\) (must be uniform and never reused).
2. Compute \(R = k G\) and set \(r = R_x \bmod n\). If \(r = 0\), retry with a new \(k\).
3. Compute
   \[
   s \equiv k^{-1}\bigl(H(m) + r\, d\bigr) \pmod{n}.
   \]
   If \(s = 0\), retry.
4. The signature is the pair \((r, s)\).

**Verify** (verifier knows \(Q\)):

1. Reject if \(r\) or \(s\) is not in \(\{1,\ldots,n-1\}\).
2. Compute \(w \equiv s^{-1} \pmod{n}\), then
   \[
   u_{1} \equiv H(m)\, w \pmod{n},
   \qquad
   u_{2} \equiv r\, w \pmod{n}.
   \]
3. Compute point \(X = u_{1} G + u_{2} Q\). Accept iff \(X \ne \mathcal{O}\) and \(X_x \bmod n = r\).

Correctness follows because \(u_{1} G + u_{2} Q = k G\) when \((r,s)\) was produced honestly. Reusing or leaking \(k\) recovers \(d\); \(k\) must come from a CSPRNG (or deterministic derandomization such as RFC 6979). ECDSA authenticates a digest; it does not encrypt.

### 2.6 ChaCha20-Poly1305 (AEAD)

**ChaCha20-Poly1305** is the main modern alternative to AES-GCM for authenticated symmetric encryption (used widely in TLS 1.3, WireGuard, and SSH). While AES-GCM relies on dedicated hardware instructions (`AES-NI`) to run fast and resist timing side channels, ChaCha20-Poly1305 runs fast and in constant time in pure software on any CPU—making it especially attractive on mobile phones and embedded devices without AES hardware acceleration. Just like AES-GCM, it provides both confidentiality (ChaCha20) and tamper detection (Poly1305).

Standardized in RFC 8439, the construction pairs a stream cipher with a one-time MAC:

- **ChaCha20 (encryption):** Operates on a \(4\times 4\) matrix of 32-bit words initialized from a 256-bit key, a 96-bit nonce, a 32-bit block counter, and fixed ASCII constants (`"expand 32-byte k"`). Twenty rounds of **ARX** quarter-rounds (modular addition, bit rotation, XOR) scramble the state; adding the result back to the initial matrix produces a 64-byte keystream block. Plaintext is XORed with the keystream, and decryption is the identical XOR.
- **Poly1305 (authentication):** Evaluates a polynomial over the prime field \(\mathbb{F}_{2^{130}-5}\) using a fresh one-time key derived from ChaCha20 block counter `0`, then adds a secret pad to emit a 16-byte authentication tag covering the associated data and ciphertext.
- **Composition:** Block `0` supplies the Poly1305 one-time key; plaintext encryption starts at block `1` (encrypt-then-MAC). As with AES-GCM, a `(key, nonce)` pair must never be reused.

### 2.7 HKDF (key derivation)

A key agreement handshake like ECDHE produces one raw shared secret, not a neat set of ready-to-use cipher keys. That raw secret may not have completely uniform bit distribution, and a protocol normally needs several independent keys (for example, client write key, server write key, and IVs). **HKDF** (HMAC-based Key Derivation Function, RFC 5869) turns that single secret into cleanly separated keys: it first concentrates the input’s randomness into a uniform master key, then stamps out as many purpose-labeled keys as the protocol needs.

HKDF is intentionally **fast** and assumes **high-entropy** input keying material (such as an ECDH shared secret or random key bytes). A memorized user password is the wrong input: feed passwords to bcrypt (§2.8) or Argon2id instead.

HKDF runs **HMAC** with a hash \(H\) (commonly SHA-256 or SHA-384) in two stages:

1. **Extract:** \(\mathrm{PRK} = \mathrm{HMAC}(\mathit{salt}, \mathit{IKM})\). For ECDH, \(\mathit{IKM}\) is (derived from) the shared secret \(S\); \(\mathit{salt}\) may be a prior secret or zeros. The output \(\mathrm{PRK}\) is a fixed-length pseudorandom key.
2. **Expand:** Iteratively apply HMAC to produce as many output bytes as needed:
   \[
   T_{0} = \varepsilon,\quad
   T_{i} = \mathrm{HMAC}(\mathrm{PRK},\, T_{i-1} \,\|\, \mathit{info} \,\|\, i),\quad
   \mathrm{OKM} = T_{1} \,\|\, T_{2} \,\|\, \cdots
   \]
   truncated to the required length. The \(\mathit{info}\) string binds each derived key to its specific role (domain separation).

### 2.8 bcrypt (password hashing)

When a website checks your password at login, it should **never** store the password in plaintext—nor should it store a plain SHA-256 hash. Regular hashes are engineered to be blazing fast, so if a password table leaks, an attacker with modern GPUs can test billions of guesses per second, and any two users with the same password would produce the same hash.

**bcrypt** (Niels Provos and David Mazières, “A Future-Adaptable Password Scheme,” USENIX 1999) solves both problems:

1. **Per-user salt:** Every password gets a fresh, random 128-bit salt, so identical passwords produce completely different stored strings and precomputed lookup tables (rainbow tables) become useless.
2. **Tunable slowness (`cost`):** Instead of a fixed amount of work (like traditional Unix DES `crypt`, whose 25 rounds became trivial as CPUs sped up), bcrypt lets you dial up a **cost** parameter so each check takes, say, 100–300 milliseconds. A legitimate login feels instantaneous, while an offline brute-force attack slows down by orders of magnitude—and as hardware gets faster over the years, you can raise `cost` without switching algorithms.
3. **One-way verification:** There is no decryption step. At login, the server reads the `salt` and `cost` stored right inside the user’s bcrypt record, runs bcrypt again on the candidate password, and checks whether the resulting hash matches.

![bcrypt password hashing and login verification flow](images/bcrypt.svg)

Under the hood, bcrypt is built on **Blowfish**, a 64-bit block cipher with a 16-round Feistel network whose key setup is naturally expensive.

| Property | Value |
|----------|-------|
| Internal cipher | Blowfish: 64-bit block, 16-round Feistel. EksBlowfish changes only the key schedule |
| Salt | 128 bits, from a CSPRNG, stored beside the hash |
| Cost | Integer from 4 to 31. The schedule body runs \(2^{\mathrm{cost}}\) times |
| Password | Up to **72 bytes**. A NUL byte ends the input early (`strlen`) |
| State | 18-word P-array and four 256-word S-boxes (4 KiB of S-box memory) |
| Tag | 192-bit ciphertext of a fixed string; the modular-crypt record stores 23 of those 24 bytes |
| Record | 60-character modular crypt string, cost and salt included |

#### Step-by-step hashing procedure

**Step 1 — Prepare inputs (`password`, `salt`, `cost`).**
- Encode the password as UTF-8 and cap it at **72 bytes** (in `$2b$`, a terminating NUL byte `0x00` is included when shorter than 72 bytes; any embedded NUL ends the input early in C-string implementations).
- Generate a fresh random **128-bit (16-byte) `salt`** from a CSPRNG.
- Pick a `cost` factor between `4` and `31`, which sets the loop count to \(2^{\mathrm{cost}}\) (for example, `cost = 12` means \(2^{12} = 4\,096\) iterations).

![bcrypt Step 1: preparing password, 128-bit salt halves, and cost factor](images/bcrypt-step1-inputs.svg)

**Step 2 — Initialize the Blowfish state (`InitState`).**
Allocate Blowfish’s internal state: an **18-word P-array** (`P[0..17]`, 72 bytes) and **four 256-word S-boxes** (`S0..S3`, 4 KiB total). Copy the fractional hexadecimal digits of \(\pi\) into `P` and then into `S0..S3` (`P[0] = 0x243F6A88`, `P[1] = 0x85A308D3`, …). These starting values are public and identical for every hash.

![bcrypt Step 2: initializing P-array and four S-boxes from the hex digits of pi](images/bcrypt-step2-initstate.svg)

**Step 3 — First key expansion with both salt and password (`ExpandKey(state, salt, password)`).**
Run one `ExpandKey` pass that mixes `salt` and `password` together right at the start, ensuring no intermediate state can be precomputed before the salt is known. Each `ExpandKey(state, salt, key)` call mutates the entire `(P, S)` state in two sub-steps:

1. **Cyclic XOR into `P`:** XOR the bytes of `key` cyclically across the 18 words (72 bytes) of `P[0..17]`, wrapping back to byte 0 whenever `key` is shorter than 72 bytes.
2. **521 sequential Blowfish encryptions:** Initialize a 64-bit block \(B = 0\) and split the 128-bit `salt` into two 64-bit halves (`salt_L`, `salt_R`). Walk every consecutive pair of 32-bit words in `P` (9 pairs), then in `S0`, `S1`, `S2`, `S3` (512 pairs):
   - XOR \(B\) with `salt_L` on odd steps and `salt_R` on even steps (when `salt = 0`, this XOR is a no-op).
   - Encrypt \(B\) with Blowfish’s 16-round Feistel cipher using the **currently updated** `(P, S)`: split \(B\) into two 32-bit halves \((L, R)\), and in each round \(i\) compute \(L \leftarrow L \oplus P_i\), \(R \leftarrow R \oplus F(L)\) where \(F(a,b,c,d) = \bigl((S_0[a] + S_1[b] \bmod 2^{32}) \oplus S_2[c]\bigr) + S_3[d] \bmod 2^{32}\), then swap \((L, R)\).
   - Write the 64-bit ciphertext over that pair of words in `P` or `S`, and feed the same ciphertext as the next \(B\).

Because every block encryption depends on the words just overwritten by the previous step, all **521 encryptions** must execute strictly in order.

![bcrypt Step 3: inside ExpandKey — cyclic XOR into P-array, 521 sequential Blowfish encryptions, 16-round Feistel network, and F(L) S-box lookups](images/bcrypt-expandkey.svg)

**Step 4 — Expensive key-setup loop (`2^cost` iterations).**
Repeat \(2^{\mathrm{cost}}\) times: expand using `password` (with zero salt), then expand using the 16-byte `salt` as the key (with zero salt). Combined with Steps 2 and 3, this is `EksBlowfishSetup`:

```text
state ← InitState()
state ← ExpandKey(state, salt, password)
repeat 2^cost times:
    state ← ExpandKey(state, 0, password)
    state ← ExpandKey(state, 0, salt)
```

One initial `ExpandKey` plus \(2 \times 2^{\mathrm{cost}}\) loop calls total \(521 \times (1 + 2^{\mathrm{cost}+1})\) Blowfish encryptions.

![bcrypt Step 4: expensive key-setup loop repeating 2^cost times alternating password and salt ExpandKey passes](images/bcrypt-step4-loop.svg)

**Step 5 — Encrypt the constant string 64 times.**
Load the fixed 24-byte ASCII constant `"OrpheanBeholderScryDoubt"` (three 64-bit blocks) and encrypt it **64 times** in Blowfish-ECB mode using the finished `(P, S)` state:

```text
ctext ← "OrpheanBeholderScryDoubt"   // 24 bytes = three 64-bit blocks
repeat 64 times:
    ctext ← EncryptECB(state, ctext)
```

`OrpheanBeholderScryDoubt` is a constant, not user plaintext; ECB here only folds the final key schedule into a 192-bit output tag (the warning against ECB for structured data in §2.1 still applies). This adds \(64 \times 3 = 192\) block encryptions, bringing the total work to:

\[
521 \times \bigl(1 + 2^{\mathrm{cost}+1}\bigr) + 192
\]

Blowfish blocks—\(4\,268\,745\) blocks at `cost = 12` (\(2^{12} = 4\,096\)).

![bcrypt Step 5: encrypting OrpheanBeholderScryDoubt 64 times in Blowfish-ECB mode to produce the 23-byte tag](images/bcrypt-step5-ecb64.svg)

**Step 6 — Encode and assemble the 60-character record.**
OpenBSD `crypt` packs the version, zero-padded two-digit decimal cost, salt, and tag into a **modular crypt** string (the leading `$` separates it from legacy DES `crypt`). bcrypt uses its own 64-character alphabet, `./ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789`, which differs from standard Base64 and omits `=` padding:

- The 16-byte `salt` encodes to **22 characters**.
- The encoder takes the first **23** of the 24 ciphertext bytes (184 bits), encoding to **31 characters**.

![bcrypt Step 6: custom radix-64 encoding of salt and tag and assembly into the 60-character modular crypt record](images/bcrypt-step6-encode.svg)

One run for `correct horse` at cost 12:

```text
$2y$12$UF8zvIK9JTmXuUvm3pqC6uWPgvvSdNIo5eyfFqhvTkE8DBstIOsRC
```

| Field | Characters | This example |
|-------|------------|--------------|
| Version, cost, separators | 7 | `$2y$12$` |
| Salt | 22 | `UF8zvIK9JTmXuUvm3pqC6u` |
| Hash | 31 | `WPgvvSdNIo5eyfFqhvTkE8DBstIOsRC` |

| Prefix | Who emits it | What it marks |
|--------|--------------|---------------|
| `$2a$` | Early OpenBSD | Original identifier. The length is an 8-bit `(strlen(password) + 1)`, so above 255 bytes it wraps: a 260-byte password is taken as \((260 + 1) \bmod 256 = 5\) bytes, not capped at 72 |
| `$2b$` | OpenBSD since 2014 | Length is capped at 72 bytes, then the terminating NUL is included in the key. Prefer this for new hashes |
| `$2y$` | crypt_blowfish (PHP, Apache `htpasswd -B`) | Fix for a bug that mishandled password bytes ≥ `0x80`. Matches `$2b$` on ASCII passwords of at most 72 bytes with no embedded NUL |
| `$2x$` | crypt_blowfish | Hashes produced by that ≥ `0x80` bug. Do not generate |

#### Step-by-step login verification

Because bcrypt is one-way, verification never decrypts the stored hash:

1. **Parse the stored record:** Read `version`, `cost`, `salt` (decode the 22 characters back to 16 bytes), and the 31-character `stored_hash`.
2. **Recompute:** Run Steps 1–6 above using `(candidate_password, salt, cost)` extracted from the record.
3. **Compare in constant time:** Check `computed_hash == stored_hash` using a constant-time comparison (standard library `check` helpers do this) so an early-exit string compare cannot leak prefix matches.
4. **Upgrade on login (optional):** If verification succeeds and the record’s `cost` is below your current policy, re-hash `candidate_password` with a fresh salt at the new `cost` and replace the stored record.

#### Cost, alternatives, and practical limits

Generate the salt with a CSPRNG (`openssl rand`, `SecureRandom`). At 128 bits, two records almost never share a salt, identical passwords do not share a string, and a precomputed table has to be rebuilt for every hash.

OpenBSD accepts a cost from **4** through **31**. The stored cost means old hashes stay valid when the site raises the factor: on the next successful login, recompute at the new cost and replace the record. Pick the largest cost whose latency the login path can afford. The [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) treats cost **10** as a floor for systems that still use bcrypt, asks that a single hash stay under about a second so a burst of logins cannot pin the CPU, and prefers Argon2id for new verifiers.

| Scheme | Floor from that cheat sheet | Memory per guess | Where it fits |
|--------|-----------------------------|------------------|---------------|
| Argon2id | 19 MiB, 2 passes, 1 lane | Tunable, megabytes | Default for a new password database (RFC 9106) |
| scrypt | \(N = 2^{17}\), \(r = 8\), \(p = 1\) | Tunable, megabytes | Memory-hard alternative (RFC 7914) |
| bcrypt | Cost ≥ 10, 72-byte password cap | 4 KiB, fixed | Already-deployed verifiers; wide library support |
| PBKDF2-HMAC-SHA-256 | ≥ 600,000 iterations | One hash state | FIPS 140 deployments that cannot use the others (NIST SP 800-132) |

Those floors move. Re-read the cheat sheet and re-benchmark when you pick a number.

Limits that change behavior, not just speed:

- **72-byte ceiling.** The 1999 paper caps the key at 56 bytes including a terminating NUL, which is Blowfish’s 448-bit maximum. OpenBSD’s implementation, which other libraries copy, XORs the key across the full 72-byte P-array and ignores bytes past 72. A long passphrase and its 72-byte prefix then verify as the same password. Passwords that must be longer than 72 bytes are a reason to use Argon2id. A raw SHA-256 digest fed through a C-string bcrypt stops at the first `0x00` byte of that digest.
- **Embedded NUL.** The OpenBSD API takes a C string, so a zero byte inside the password ends it.
- **4 KiB of state.** Rewriting the S-boxes on every ExpandKey defeated the 1999 tricks that had sped up DES crypt (bitslicing, one shared schedule for many guesses). That state fits in L1 cache. A GPU still runs many bcrypt hashes side by side. Argon2id and scrypt force each guess to occupy megabytes, which is the stronger defense against parallel search.
- **A stolen table is still guessable.** The cost multiplies every guess. It does not make the record harmless to publish. Keep the table off world-readable disks; rate-limit online attempts separately.
- **Compare in constant time.** Check the computed tag against the stored tag with a comparison that does not return on the first differing byte. Library `check` functions do this. An early-out string compare leaks how long the matching prefix is.

A **pepper** is an optional server-side secret mixed into the password before bcrypt and stored outside the password database (configuration or an HSM, not the user table). It does not replace the per-user salt. An attacker who steals the table but not the pepper cannot test guesses. A pepper with no per-user salt still maps equal passwords to equal strings.

```bash
# Apache htpasswd: -B bcrypt, -C cost, -n print the line, -b password on argv.
# argv exposes the password in the process list; a service should call a library.
htpasswd -bnBC 12 user 'correct horse'
# user:$2y$12$UF8zvIK9JTmXuUvm3pqC6uWPgvvSdNIo5eyfFqhvTkE8DBstIOsRC
```

Apache’s build prints `$2y$`. OpenBSD `crypt` prints `$2b$`. For this ASCII password the two identifiers name the same computation.

---

## 3. Protocol mechanisms and practice

### 3.1 HTTPS and TLS

**HTTPS** is HTTP carried inside a **TLS** session. TLS does not invent new ciphers; it **negotiates and composes** the primitives in §2 into four roles: ephemeral key exchange, certificate authentication, AEAD protection of application records, and a hash/KDF for traffic secrets and the handshake transcript.

![HTTPS/TLS algorithm roles](images/https-tls-algorithms.svg)

| Role | Purpose | Algorithms commonly deployed |
|------|---------|------------------------------|
| Key exchange | Shared secret with **forward secrecy** | ECDHE on **X25519**, **P-256**, **P-384** (§2.5.2) |
| Authentication | Bind handshake to a certificate key | Cert keys: **RSA** or **ECDSA**. Signatures: **RSA-PSS** + SHA-256/384, or **ECDSA** + SHA-256/384 (§2.4, §2.5.3) |
| Record AEAD | Encrypt and authenticate HTTP bytes | **AES-128-GCM**, **AES-256-GCM**, **ChaCha20-Poly1305** (§2.1, §2.6) |
| Transcript / KDF | Derive traffic secrets; bind transcript | **HKDF** with **SHA-256** or **SHA-384** (§2.7) |

Hybrid pattern: asymmetric cryptography and ECDHE only in the handshake; bulk HTTP confidentiality is AEAD.

#### Negotiation outcome (TLS 1.3)

| Negotiated item | Typical choice |
|-----------------|----------------|
| Named group | `x25519` or `secp256r1` |
| Certificate / signature | RSA-PSS-SHA256 or ECDSA-P256-SHA256 |
| Cipher suite | `TLS_AES_128_GCM_SHA256` or `TLS_CHACHA20_POLY1305_SHA256` |

TLS 1.3 **cipher suite** names list only AEAD + HKDF hash. Named groups and signature algorithms are separate extensions. TLS 1.2 suite names still concatenate all four roles, for example `TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256`.

#### Still observed on TLS 1.2

- `TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256`
- `TLS_ECDHE_ECDSA_WITH_AES_256_GCM_SHA384`
- `TLS_ECDHE_RSA_WITH_CHACHA20_POLY1305_SHA256`

**ECDHE_*** provides forward secrecy. Suites that encrypt the premaster secret with static RSA alone (`TLS_RSA_WITH_AES_...`) lack forward secrecy and are obsolete on modern clients. CBC suites and RC4 must not be used.

#### Inspection

```bash
# Negotiated TLS version, cipher, and peer certificate algorithms
openssl s_client -connect example.com:443 -servername example.com </dev/null 2>/dev/null \
  | openssl x509 -noout -subject -issuer -dates
```

In the `s_client` handshake trace, look for `Protocol`, `Cipher`, and the certificate `Public Key Algorithm` / signature lines.

### 3.2 SASL

**Simple Authentication and Security Layer (SASL)** is a framework that separates **authentication mechanisms** from application protocols (SMTP, LDAP, XMPP, and others). The application negotiates a mechanism name; the mechanism performs the challenge–response or credential exchange. SASL itself is not a cipher; concrete mechanisms may use hashes, passwords, or GSS-API/Kerberos underneath.

### 3.3 OpenPGP-style signing with RSA

Relative to RSA encryption:

| Operation | Key used | Goal |
|-----------|----------|------|
| Encrypt (confidentiality) | Recipient public \((n, e)\) | Only holder of \(d\) can read |
| Sign (authenticity) | Signer private \(d\) | Anyone with \((n, e)\) can verify |
| Verify | Signer public \((n, e)\) | Accept or reject signature |

### 3.4 Tooling notes

```bash
# 128-bit AES key material (CSPRNG)
openssl rand -out aes.key 16

# SHA-256 digest of a file
openssl dgst -sha256 payload.bin

# Avoid for security digests
# openssl dgst -md5 payload.bin

# HTTPS/TLS: see also openssl s_client in §3.1

# bcrypt password verifier (cost 12). Algorithm and record format: §2.8.
htpasswd -bnBC 12 user 'correct horse'
```

Java applications that need secret bits for AES keys or nonces must use `SecureRandom` (or an equivalent CSPRNG), not `java.util.Random`. Details: [Random Number Generation in the JDK](../java-random/). Password verifiers use bcrypt (§2.8) or Argon2id, not `MessageDigest` over the password.

