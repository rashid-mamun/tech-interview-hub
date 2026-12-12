---
sidebar_position: 1
title: 'Network Security'
---

## 128. What are the security goals (CIA, authenticity, accountability, non-repudiation), and which mechanism provides which goal?

Network security-র প্রতিটি mechanism কোনো নির্দিষ্ট **goal** রক্ষা করে। MCQ-তে সবচেয়ে বেশি আসে "কোন mechanism কোন goal দেয়" ধরনের প্রশ্ন, তাই mapping মুখস্থ রাখা জরুরি।

### What are the CIA triad and the extended goals?

| Goal | অর্থ | মূল প্রশ্ন |
|---|---|---|
| **Confidentiality** | শুধু authorized পক্ষ data পড়তে পারবে | "কেউ কি পড়ে ফেলল?" |
| **Integrity** | Data অননুমোদিতভাবে বদলানো হয়নি (বা বদলালে ধরা পড়বে) | "কেউ কি বদলে দিল?" |
| **Availability** | দরকারের সময় service/data পাওয়া যাবে | "Service কি চালু আছে?" |
| **Authenticity / Authentication** | Message বা user আসলেই দাবি করা উৎস থেকে এসেছে | "কে পাঠাল?" |
| **Accountability** | প্রতিটি action একটি নির্দিষ্ট entity-র সঙ্গে trace করা যায় (logging, audit trail) | "কে কী করল?" |
| **Non-repudiation** | Sender পরে অস্বীকার করতে পারবে না যে সে message পাঠিয়েছে/sign করেছে; এবং **তৃতীয় পক্ষের** কাছে তা প্রমাণ করা যায় | "সে কি পরে অস্বীকার করতে পারবে?" |

- Confidentiality-র উল্টো threat: **disclosure** (interception); Integrity → **alteration** (modification); Availability → **destruction/denial** (interruption)। এটাকে **DAD triad** বলা হয়।
- Authentication vs non-repudiation: authentication শুধু **receiver-কে** নিশ্চিত করে কে পাঠিয়েছে; non-repudiation **judge/তৃতীয় পক্ষকে** প্রমাণ দিতে পারে। এই পার্থক্যই মূল।

### Which mechanism provides which goal?

| Goal | Threat / attack | Mechanism |
|---|---|---|
| Confidentiality | Eavesdropping, sniffing, traffic interception | **Encryption** (AES, TLS, IPsec ESP), access control |
| Integrity | Tampering, MITM modification | **Hash** (accidental change ধরতে), **MAC/HMAC**, digital signature |
| Availability | DoS/DDoS, hardware failure | Redundancy, backup, load balancing, rate limiting, DDoS scrubbing |
| Authentication | Spoofing, impersonation | Password, OTP, **MAC/HMAC**, **certificate**, digital signature, Kerberos |
| Accountability | অস্বীকার, insider misuse | Logging, audit trail, unique user ID |
| **Non-repudiation** | Sender-এর অস্বীকার | **Digital signature** (sender-এর private key) + timestamp, audit log |

### Why can a MAC/HMAC not provide non-repudiation?

- HMAC-এ sender ও receiver **একই secret key** ধরে রাখে। তাই একটি valid HMAC দুজনের যে-কেউ তৈরি করতে পারত।
- Bob যদি দাবি করে "Alice এই message পাঠিয়েছে", Alice বলতে পারে "Bob নিজেই key দিয়ে বানিয়েছে" — তৃতীয় পক্ষ পার্থক্য করতে পারে না।
- Digital signature-এ শুধু Alice-এর কাছে **private key** থাকে; public key দিয়ে যে কেউ verify করতে পারে, কিন্তু কেউ forge করতে পারে না। তাই non-repudiation শুধু **asymmetric** signature দেয়।
- Plain hash (SHA-256) একা integrity-ও attacker-এর বিরুদ্ধে দেয় না: attacker message বদলে নতুন hash হিসাব করে বসিয়ে দিতে পারে। Key ছাড়া hash শুধু accidental error ধরে।

**Exam trap:** "Non-repudiation কে দেয়?" — উত্তর **digital signature**। Encryption, hashing, MAC/HMAC বা symmetric key — কোনোটাই নয়। Symmetric encryption দিয়েও non-repudiation সম্ভব নয়, কারণ key দুই পক্ষের কাছেই আছে।

**Exam trap:** Digital signature একসঙ্গে **authentication + integrity + non-repudiation** দেয়, কিন্তু **confidentiality দেয় না** (message plaintext থাকতে পারে)।

---

## 129. What are AAA, authentication factors, and core security principles like least privilege and zero trust?

### What is the difference between identification, authentication, authorization, and accounting?

| ধাপ | প্রশ্ন | উদাহরণ |
|---|---|---|
| **Identification** | "আপনি কে বলে দাবি করছেন?" | Username, employee ID, card swipe |
| **Authentication** | "দাবিটা প্রমাণ করুন" | Password, OTP, fingerprint |
| **Authorization** | "আপনি কী করতে পারবেন?" | File permission, RBAC role, ACL |
| **Accounting** | "আপনি কী করেছেন?" | Login time, command log, bytes used |

- **AAA** = Authentication, Authorization, Accounting। Network device ও VPN access-এ AAA server হিসেবে **RADIUS** বা **TACACS+** ব্যবহৃত হয়।
- ক্রম সবসময়: identification → authentication → authorization → accounting।

### What are authentication factors and MFA?

| Factor | ধরন | উদাহরণ |
|---|---|---|
| Something you **know** | Knowledge | Password, PIN, security question |
| Something you **have** | Possession | Smart card, OTP token, phone (TOTP app), security key (FIDO2) |
| Something you **are** | Inherence | Fingerprint, face, iris, voice |
| Somewhere you are (অতিরিক্ত) | Location | GPS, IP geolocation |
| Something you do (অতিরিক্ত) | Behavior | Typing rhythm, signature dynamics |

- **MFA** = দুই বা ততোধিক **ভিন্ন category**-র factor। **2FA** হলো ঠিক দুটি।
- Biometric-এ দুটি error: **FAR** (False Acceptance Rate, ভুল লোককে ঢুকতে দেওয়া — security risk) ও **FRR** (False Rejection Rate, সঠিক লোককে আটকানো)। যেখানে দুটি সমান সেটি **CER/EER** — যত কম, তত ভালো system।
- SMS OTP সবচেয়ে দুর্বল possession factor (SIM swap, SS7 interception); FIDO2/WebAuthn phishing-resistant।

**Exam trap:** Password + PIN = **single-factor** (দুটোই "know")। Password + OTP from phone = 2FA। Card + PIN (ATM) = 2FA।

### What are least privilege, defense in depth, and zero trust?

- **Least privilege:** প্রতিটি user/process কাজ করার জন্য ন্যূনতম permission পাবে, ন্যূনতম সময়ের জন্য। সম্পর্কিত: **need-to-know**, **separation of duties** (একজন একা critical কাজ শেষ করতে পারবে না)।
- **Defense in depth:** একাধিক স্তরের নিয়ন্ত্রণ (firewall + IDS + endpoint AV + encryption + training) — এক স্তর ব্যর্থ হলেও পরেরটি রক্ষা করে।
- **Zero trust:** "Never trust, always verify" — network-এর ভেতরে থাকলেই trusted ধরা হয় না; প্রতিটি request-এ identity, device posture ও context যাচাই হয়, micro-segmentation ব্যবহৃত হয় (NIST SP 800-207)। পুরোনো "castle-and-moat" perimeter model-এর বিপরীত।
- অন্যান্য: **fail-secure** (ব্যর্থ হলে বন্ধ অবস্থায় থাকা), **security through obscurity** নির্ভরযোগ্য নয়।

**Exam trap:** Authentication ও authorization উল্টো করবেন না — "403 Forbidden" হলো authorization ব্যর্থতা, "401 Unauthorized" আসলে authentication ব্যর্থতা।

---

## 130. What are the basics of cryptography: terms, Kerckhoffs's principle, ciphers, and block modes?

### What are the core terms?

- **Plaintext (P/M):** মূল পাঠযোগ্য data। **Ciphertext (C):** encrypt করা অপাঠ্য data।
- **Key (K):** algorithm-কে parameter দেয়; key ছাড়া decrypt অসম্ভব হওয়ার কথা।
- **Cipher:** encryption/decryption algorithm। **Cryptanalysis:** key ছাড়া cipher ভাঙার বিদ্যা। **Cryptology** = cryptography + cryptanalysis।
- **Keyspace:** সম্ভাব্য key-এর সংখ্যা; n-bit key হলে `2^n`। Brute force-এ গড়ে অর্ধেক keyspace পরীক্ষা করতে হয়।
- **Kerckhoffs's principle:** System-এর নিরাপত্তা শুধু **key-এর গোপনীয়তার** ওপর নির্ভর করবে; algorithm প্রকাশ্য হলেও নিরাপদ থাকতে হবে। Shannon-এর রূপ: "the enemy knows the system"। তাই AES, RSA সব public algorithm।
- **Confusion** (key ও ciphertext-এর সম্পর্ক জটিল করা — substitution/S-box) ও **diffusion** (একটি plaintext bit বহু ciphertext bit-এ ছড়ানো — permutation) — Shannon-এর দুটি নীতি।

### What is substitution vs transposition? (Caesar worked example)

| | Substitution | Transposition |
|---|---|---|
| কী করে | প্রতিটি অক্ষর অন্য অক্ষর দিয়ে **প্রতিস্থাপন** | অক্ষর একই থাকে, **অবস্থান বদলায়** |
| Letter frequency | বদলায় (mono-alphabetic-এ pattern থেকে যায়) | অপরিবর্তিত |
| উদাহরণ | Caesar, Vigenère, Playfair, mono-alphabetic | Rail fence, columnar transposition |

Caesar cipher: `C = (P + k) mod 26`, decrypt `P = (C - k) mod 26`, যেখানে A=0 … Z=25।

```text
Key k = 3, Plaintext = HELLO
H(7)+3 = 10 -> K
E(4)+3 = 7  -> H
L(11)+3 = 14 -> O
L(11)+3 = 14 -> O
O(14)+3 = 17 -> R
Ciphertext = KHOOR
Keyspace = 25 useful keys -> brute force trivial; frequency analysis-ও কাজ করে
```

- **ROT13** = Caesar with k=13 (encrypt ও decrypt একই operation)।
- **One-time pad (Vernam):** key message-এর সমান লম্বা, সত্যিকার random, একবারই ব্যবহার → তাত্ত্বিকভাবে **perfectly secure**; কিন্তু key distribution অবাস্তব।

### What is the difference between stream and block ciphers?

| | Stream cipher | Block cipher |
|---|---|---|
| Unit | Bit/byte একটা করে (keystream XOR plaintext) | Fixed-size block (64/128 bit) |
| গতি | দ্রুত, hardware-এ সহজ, error propagation কম | তুলনামূলক ধীর, padding লাগতে পারে |
| উদাহরণ | RC4 (broken), ChaCha20, A5/1 (GSM) | DES, 3DES, AES, Blowfish |
| ঝুঁকি | একই key+nonce আবার ব্যবহার করলে দুটি plaintext-এর XOR ফাঁস | ভুল mode (ECB) বেছে নিলে pattern ফাঁস |

### What are the block cipher modes (ECB, CBC, CTR, GCM)?

| Mode | কাজ | Parallel encrypt? | সমস্যা / বৈশিষ্ট্য |
|---|---|---|---|
| **ECB** | প্রতিটি block স্বাধীনভাবে একই key-তে encrypt | হ্যাঁ | একই plaintext block → একই ciphertext block; pattern দেখা যায় ("ECB penguin")। **ব্যবহার করবেন না** |
| **CBC** | প্রতিটি plaintext block আগের ciphertext block-এর সঙ্গে XOR, প্রথমটি **IV**-এর সঙ্গে | না (decrypt parallel হয়) | Random IV দরকার, padding লাগে, padding oracle attack (POODLE/Lucky13 ধরনের) |
| **CTR** | Nonce+counter encrypt করে keystream, plaintext-এর সঙ্গে XOR | হ্যাঁ | Block cipher-কে stream cipher বানায়; padding লাগে না; nonce reuse মারাত্মক |
| **GCM** | CTR encryption + GHASH authentication tag | হ্যাঁ | **AEAD** — confidentiality + integrity একসঙ্গে; TLS 1.3-এর default (AES-GCM) |

- পুরোনো mode: CFB, OFB (দুটিও block cipher-কে stream-এর মতো চালায়)।

**Exam trap:** ECB-তে IV লাগে না এবং এটিই দুর্বলতম mode। শুধু **GCM** (ও ChaCha20-Poly1305) authentication tag দেয়; CBC বা CTR একা integrity দেয় না।

---

## 131. What are the main symmetric algorithms, and what is the key-distribution problem?

Symmetric (secret-key / private-key) cryptography-তে encryption ও decryption-এ **একই key**। দ্রুত, bulk data-র জন্য উপযুক্ত।

### How do the common symmetric algorithms compare?

| Algorithm | ধরন | Block size | Key size | Rounds | অবস্থা |
|---|---|---|---|---|---|
| **DES** | Block (Feistel) | 64-bit | **56-bit** effective (64 bit-এর মধ্যে 8 parity) | 16 | Broken (brute force, 1998 EFF DES cracker) |
| **3DES (TDEA)** | Block, DES তিনবার (EDE) | 64-bit | 168-bit (3-key; meet-in-the-middle-এর কারণে effective ≈ 112), 2-key = 112 | 48 | Deprecated; NIST 2023-এর পর encryption-এ disallowed |
| **AES (Rijndael)** | Block (SPN, Feistel নয়) | **128-bit** (fixed) | **128 / 192 / 256** | **10 / 12 / 14** | Current standard (FIPS 197, 2001) |
| **RC4** | Stream | — | 40–2048 bit | — | Broken; TLS-এ নিষিদ্ধ (RFC 7465); WEP ও পুরোনো WPA-TKIP এ ব্যবহৃত |
| **ChaCha20** | Stream | — | 256-bit | 20 | Secure; Poly1305-সহ TLS 1.3, WireGuard-এ; AES hardware নেই এমন mobile-এ দ্রুত |
| **Blowfish** | Block (Feistel) | 64-bit | 32–448 bit | 16 | পুরোনো (Schneier); উত্তরসূরি Twofish; bcrypt এর key schedule থেকে তৈরি |
| IDEA | Block | 64-bit | 128-bit | 8.5 | পুরোনো PGP-তে ব্যবহৃত |

- DES keyspace `2^56` ≈ 7.2 × 10^16; AES-128 keyspace `2^128` ≈ 3.4 × 10^38।
- 2DES নিরাপত্তা দ্বিগুণ করে না — **meet-in-the-middle** attack-এ প্রায় `2^57` কাজেই ভাঙে; তাই 3DES এসেছে।

**Exam trap:** AES-এর **block size সবসময় 128 bit**; 192/256 শুধু key size। Rijndael মূল algorithm বড় block সমর্থন করে, কিন্তু AES standard করে না। DES-এর key 64 বলে দেওয়া একটি সাধারণ ভুল option — effective key **56**।

### What is the key-distribution problem? (worked example)

- n জন ব্যবহারকারীর প্রত্যেক জোড়ার জন্য আলাদা secret key লাগলে মোট key = `n(n-1)/2`। প্রতিটি key কোনো secure channel দিয়ে আগে পৌঁছাতে হবে — এটিই **key distribution problem**।
- Asymmetric-এ প্রত্যেকের একটি key pair → মোট `2n` key, এবং public key খোলাখুলি বিতরণ করা যায়।

```text
n = 10  -> symmetric keys = 10*9/2   = 45      ; asymmetric = 20 keys (10 pairs)
n = 100 -> symmetric keys = 100*99/2 = 4950    ; asymmetric = 200 keys
n = 1000 -> symmetric keys = 999*1000/2 = 499500
```

- সমাধান: **KDC** (Kerberos-এর মতো trusted center, প্রত্যেকের একটি key KDC-র সঙ্গে → n key), **Diffie–Hellman** key exchange, অথবা **hybrid** পদ্ধতি — asymmetric দিয়ে session key আদান-প্রদান, তারপর symmetric দিয়ে data (TLS এভাবেই কাজ করে)।

**Exam trap:** "n জনের জন্য symmetric key কতটি?" → `n(n-1)/2`; asymmetric হলে `2n` key (n pair)। দুটি মিশিয়ে ফেলবেন না।

---

## 132. How does asymmetric cryptography work (RSA, Diffie–Hellman, ECC)?

### What are public and private keys, and which key is used for what?

- প্রত্যেকের একটি **key pair**: public key (সবাই জানে) ও private key (শুধু মালিক)। একটি দিয়ে যা করা হয়, অন্যটি দিয়ে তা উল্টানো যায়।

| উদ্দেশ্য | Sender কোন key ব্যবহার করে | Receiver কোন key ব্যবহার করে | Goal |
|---|---|---|---|
| **Encryption** (Alice → Bob গোপন বার্তা) | **Bob-এর public key** | **Bob-এর private key** দিয়ে decrypt | Confidentiality |
| **Digital signature** (Alice sign করবে) | **Alice-এর private key** দিয়ে sign | **Alice-এর public key** দিয়ে verify | Authentication, integrity, non-repudiation |

- মনে রাখার নিয়ম: **"Encrypt with receiver's public, sign with sender's private."**
- Asymmetric ধীর (symmetric-এর চেয়ে শত-হাজার গুণ), তাই বাস্তবে শুধু key exchange ও signature-এ ব্যবহৃত হয়।

**Exam trap:** Alice নিজের private key দিয়ে "encrypt" করলে confidentiality হয় না — যে কেউ Alice-এর public key দিয়ে খুলতে পারে; এটি আসলে signature। গোপনীয়তার জন্য সবসময় **receiver-এর public key**।

### How does RSA work? (worked example)

ধাপসমূহ:

1. দুটি বড় prime p, q বেছে নিন।
2. `n = p × q` (modulus, public)।
3. `φ(n) = (p-1)(q-1)` (গোপন)।
4. e বেছে নিন যাতে `1 < e < φ(n)` এবং `gcd(e, φ(n)) = 1` (বাস্তবে সাধারণত e = 65537)।
5. d বের করুন যাতে `(d × e) mod φ(n) = 1` (e-এর modular inverse)।
6. Public key = `(e, n)`, private key = `(d, n)`।
7. Encrypt: `C = M^e mod n`; Decrypt: `M = C^d mod n` (শর্ত: `M < n`)।

```text
p = 5, q = 11
n    = 5 * 11        = 55
φ(n) = 4 * 10        = 40
e    = 3             (gcd(3, 40) = 1)
d    = 27            (3 * 27 = 81 = 2*40 + 1  -> 81 mod 40 = 1)
Public key  = (3, 55)
Private key = (27, 55)

Encrypt M = 7:  C = 7^3 mod 55  = 343 mod 55 = 13
Decrypt C = 13: M = 13^27 mod 55 = 7   (node-এ যাচাই করা)

Signature (same keys): S = M^d mod n = 7^27 mod 55 = 28
Verify:                S^e mod n = 28^3 mod 55 = 7  -> matches M
```

- Security ভিত্তি: বড় n-কে p ও q-তে **factorize** করা কঠিন। বর্তমান সুপারিশ: কমপক্ষে **2048-bit** n।
- RSA একটি block-এ শুধু n-এর চেয়ে ছোট message encrypt করতে পারে; বাস্তবে padding (OAEP encryption-এর জন্য, PSS signature-এর জন্য) ছাড়া "textbook RSA" অনিরাপদ।

**Exam trap:** φ(n) = `(p-1)(q-1)`, **p×q নয়**। d হলো e-এর inverse **mod φ(n)**, mod n নয়।

### How does Diffie–Hellman key exchange work? (worked example)

DH কোনো message encrypt করে না; দুই পক্ষ insecure channel-এ public মান বিনিময় করে **একই shared secret** তৈরি করে। নিরাপত্তা ভিত্তি: **discrete logarithm problem**।

```text
Public: prime p = 23, generator g = 5
Alice private a = 6   -> A = g^a mod p = 5^6 mod 23  = 8   (Bob-কে পাঠায়)
Bob   private b = 15  -> B = g^b mod p = 5^15 mod 23 = 19  (Alice-কে পাঠায়)

Alice: s = B^a mod p = 19^6 mod 23 = 2
Bob:   s = A^b mod p = 8^15 mod 23 = 2
Shared secret = 2   (eavesdropper শুধু 23, 5, 8, 19 দেখে)
```

- **MITM দুর্বলতা:** Plain DH-এ কোনো **authentication নেই**। Mallory মাঝখানে বসে Alice-এর সঙ্গে এক key ও Bob-এর সঙ্গে আরেক key তৈরি করতে পারে, দুজনই বুঝবে না। সমাধান: DH মানগুলো **digital signature/certificate** দিয়ে sign করা (TLS-এ server certificate, IPsec IKE-তে PSK/certificate)।
- **Ephemeral DH (DHE/ECDHE):** প্রতি session নতুন key → **Perfect Forward Secrecy (PFS)**: পরে long-term private key চুরি হলেও পুরোনো session decrypt হয় না। TLS 1.3-এ শুধু ephemeral key exchange অনুমোদিত।

**Exam trap:** Diffie–Hellman = **key exchange/agreement**, encryption বা signature নয়, এবং নিজে থেকে authentication দেয় না → MITM সম্ভব।

### What is ECC?

- **Elliptic Curve Cryptography:** elliptic curve discrete logarithm problem-এর ওপর ভিত্তি করে। অনেক ছোট key-তে সমান নিরাপত্তা: **256-bit ECC ≈ 3072-bit RSA**।
- ব্যবহার: **ECDHE** (key exchange), **ECDSA** ও **Ed25519** (signature), X25519। Mobile/IoT-এ কম CPU, কম bandwidth।
- অন্যান্য asymmetric: **DSA** (শুধু signature, encryption নয়), **ElGamal** (DH-ভিত্তিক encryption)।

| Algorithm | Encryption | Signature | Key exchange | Hard problem |
|---|---|---|---|---|
| RSA | হ্যাঁ | হ্যাঁ | হ্যাঁ (key transport) | Integer factorization |
| Diffie–Hellman | না | না | হ্যাঁ | Discrete log |
| DSA | না | হ্যাঁ | না | Discrete log |
| ECC (ECDH/ECDSA) | ECIES দিয়ে | হ্যাঁ | হ্যাঁ | Elliptic curve discrete log |

**Exam trap:** DSA শুধু signature দেয় — "DSA দিয়ে encryption" ভুল option।

---

## 133. What are cryptographic hash functions, password hashing, and how do MAC, HMAC, and digital signatures differ?

### What properties must a cryptographic hash have?

- যেকোনো দৈর্ঘ্যের input → **fixed-length** output (digest)। Deterministic ও দ্রুত।
- **Pre-image resistance (one-way):** hash থেকে input বের করা অসম্ভব।
- **Second pre-image resistance:** দেওয়া message-এর মতো একই hash-এর অন্য message বের করা অসম্ভব।
- **Collision resistance:** যেকোনো দুটি ভিন্ন input একই hash দেয় এমন জোড়া খুঁজে পাওয়া অসম্ভব। **Birthday attack**-এ n-bit hash-এর collision প্রায় `2^(n/2)` চেষ্টায় পাওয়া যায় — তাই 128-bit MD5-এর collision security মাত্র ~`2^64`।
- **Avalanche effect:** input-এ এক bit বদলালে output-এর প্রায় অর্ধেক bit বদলে যায়।
- Hashing **encryption নয়** — key নেই, উল্টানো যায় না।

| Hash | Output | অবস্থা |
|---|---|---|
| **MD5** | **128-bit** | Broken (collision সহজ); শুধু non-security checksum |
| **SHA-1** | **160-bit** | Broken (2017 SHAttered practical collision); certificate-এ নিষিদ্ধ |
| SHA-2 (**SHA-256**, SHA-384, SHA-512) | 224/256/384/512 | Secure, বর্তমানে সবচেয়ে প্রচলিত |
| SHA-3 (Keccak) | 224–512 | Secure, ভিন্ন গঠন (sponge) |

**Exam trap:** MD5 = 128 bit, SHA-1 = 160 bit, SHA-256 = 256 bit। "Hash দিয়ে data decrypt করা যায়" — ভুল; hash one-way।

### What are salt and pepper, and why use bcrypt/Argon2?

- **Salt:** প্রতিটি user-এর জন্য আলাদা random মান, hash-এর আগে password-এর সঙ্গে যোগ করা হয় এবং hash-এর **পাশেই database-এ খোলাখুলি** রাখা হয়। একই password-এর দুই user-এর hash ভিন্ন হয় এবং **rainbow table** অকেজো হয়ে যায়।
- **Pepper:** সব user-এর জন্য একটি গোপন মান, database-এর **বাইরে** রাখা হয় (config/HSM-এ)। শুধু DB leak হলে attacker crack করতে পারে না।
- সাধারণ SHA-256 password-এর জন্য খুব দ্রুত (GPU-তে বিলিয়ন/সেকেন্ড)। Password-এর জন্য **ইচ্ছাকৃতভাবে ধীর** (key stretching) function দরকার:
  - **bcrypt** (Blowfish-ভিত্তিক, cost factor), **scrypt** (memory-hard), **PBKDF2** (iteration), **Argon2id** (Password Hashing Competition 2015 বিজয়ী, memory-hard, বর্তমান প্রথম পছন্দ)।

**Exam trap:** Salt **গোপন নয়** এবং প্রতি user আলাদা; pepper গোপন এবং সবার জন্য এক। Rainbow table-এর বিরুদ্ধে মূল প্রতিরক্ষা salt।

### How do hash, MAC, HMAC, and digital signature compare?

| | Hash | MAC | HMAC | Digital signature |
|---|---|---|---|---|
| Key | নেই | Shared secret (symmetric) | Shared secret (symmetric) | Private key sign, public key verify |
| উদাহরণ | SHA-256 | CBC-MAC, Poly1305, GMAC | HMAC-SHA256 | RSA-PSS, ECDSA, Ed25519 |
| Integrity (attacker-এর বিরুদ্ধে) | না (শুধু accidental) | হ্যাঁ | হ্যাঁ | হ্যাঁ |
| Authentication | না | হ্যাঁ | হ্যাঁ | হ্যাঁ |
| **Non-repudiation** | না | **না** | **না** | **হ্যাঁ** |
| গতি | খুব দ্রুত | দ্রুত | দ্রুত | ধীর |
| গঠন | — | Block cipher বা universal hash | `H((K ⊕ opad) ‖ H((K ⊕ ipad) ‖ M))` | Hash, তারপর private key operation |

- HMAC length-extension attack প্রতিরোধ করে, যা naive `H(key ‖ message)`-এ সম্ভব।
- ব্যবহার: HMAC → JWT (HS256), API request signing, TLS 1.2 record MAC; signature → certificate, code signing, JWT (RS256/ES256)।

**Exam trap:** HMAC-এ "H" মানে hash-based, কিন্তু এটি তবু **symmetric** — তাই non-repudiation দেয় না।

---

## 134. How do digital signatures and PKI (certificates, CA, chain, revocation) work?

### What is the signing and verification flow?

```mermaid
flowchart LR
    M[Message] --> H1[Hash SHA-256]
    H1 --> S[Sign digest with<br/>sender private key]
    S --> SIG[Signature]
    M --> SEND[Send message + signature]
    SIG --> SEND
    SEND --> H2[Receiver hashes message]
    SEND --> V[Verify signature with<br/>sender public key]
    H2 --> CMP{Digests match?}
    V --> CMP
    CMP -->|Yes| OK[Authentic, unmodified,<br/>non-repudiable]
    CMP -->|No| BAD[Reject]
```

1. Sender message-এর hash বের করে (পুরো message নয়, কারণ asymmetric operation ধীর)।
2. Hash-টি নিজের **private key** দিয়ে sign করে → signature।
3. Receiver message-এর hash নিজে হিসাব করে এবং sender-এর **public key** দিয়ে signature verify করে।
4. মিলে গেলে: integrity, authentication ও non-repudiation নিশ্চিত। Confidentiality চাইলে আলাদাভাবে encrypt করতে হবে।

**Exam trap:** Verify করতে **sender-এর public key** লাগে, receiver-এর নয়। Signature-এর আগে message নয়, message-এর **hash** sign করা হয়।

### What is a digital certificate, and what fields does X.509 contain?

Certificate একটি public key-কে একটি identity (domain, ব্যক্তি, প্রতিষ্ঠান)-র সঙ্গে বাঁধে, এবং একটি **CA** তা sign করে নিশ্চয়তা দেয়। Standard: **X.509 v3** (RFC 5280)।

| Field | অর্থ |
|---|---|
| Version | সাধারণত v3 |
| Serial number | CA-র দেওয়া unique নম্বর (revocation-এ ব্যবহৃত) |
| Signature algorithm | যেমন sha256WithRSAEncryption, ecdsa-with-SHA256 |
| **Issuer** | যে CA sign করেছে |
| **Validity** | Not Before / Not After |
| **Subject** | মালিক (CN, O, C …) |
| **Subject public key info** | মালিকের **public key** ও algorithm |
| Extensions | **SAN** (domain list), Key Usage, Extended Key Usage, Basic Constraints (CA কি না), CRL/OCSP URL |
| CA's signature | Issuer-এর private key দিয়ে উপরের সবকিছুর signature |

- Certificate-এ **private key কখনো থাকে না**।
- File format: PEM (Base64, `-----BEGIN CERTIFICATE-----`), DER (binary), PKCS#12 / .pfx (certificate + private key, password-protected)।

### What are CA, RA, the certificate chain, and revocation (CRL/OCSP)?

- **CA (Certificate Authority):** certificate issue ও sign করে (যেমন Let's Encrypt, DigiCert)।
- **RA (Registration Authority):** আবেদনকারীর পরিচয় যাচাই করে CA-কে জানায়; RA নিজে **sign করে না**।
- **Chain of trust:** Root CA (self-signed, OS/browser trust store-এ আগে থেকে থাকে, সাধারণত offline) → Intermediate CA → Leaf/end-entity certificate (server)। Client chain ধরে প্রতিটি signature root পর্যন্ত verify করে।
- **CSR (Certificate Signing Request):** applicant public key + subject তথ্য পাঠায়; private key নিজের কাছে রাখে।
- Validation level: DV (domain), OV (organization), EV (extended)।
- **Revocation** (private key চুরি হলে মেয়াদের আগেই বাতিল):
  - **CRL:** CA-র প্রকাশিত বাতিল serial number-এর তালিকা; বড় ও দেরিতে update হয়।
  - **OCSP:** একটি certificate-এর অবস্থা real-time জিজ্ঞাসা (good/revoked/unknown)।
  - **OCSP stapling:** server নিজেই signed OCSP response handshake-এ দিয়ে দেয় → privacy ও গতি বাড়ে।
- **Self-signed certificate:** issuer = subject, নিজের private key দিয়ে sign। Encryption ঠিকই হয়, কিন্তু কোনো তৃতীয় পক্ষ পরিচয়ের নিশ্চয়তা দেয় না → browser warning দেয়। Internal/testing-এ ব্যবহৃত। সব Root CA certificate-ও self-signed।
- **Web of trust (PGP):** কেন্দ্রীয় CA ছাড়া ব্যবহারকারীরা একে অপরের key sign করে — PKI-এর বিকল্প।
- TLS handshake-এ certificate কীভাবে ব্যবহৃত হয় (বিস্তারিত: HTTP & HTTPS chapter)।

**Exam trap:** Certificate issue ও sign করে **CA**, পরিচয় যাচাই করে **RA**। Revoked certificate জানার উপায় **CRL/OCSP** — expiry date নয়।

---

## 135. What are the common network attacks, how do they work, and how are they defended?

### What is the difference between passive and active attacks?

| | Passive | Active |
|---|---|---|
| কাজ | শুধু দেখে/শোনে, data বদলায় না | Data বদলায়, তৈরি করে বা service বন্ধ করে |
| উদাহরণ | Eavesdropping, **traffic analysis** | Masquerade, replay, modification, DoS, MITM |
| আক্রান্ত goal | Confidentiality | Integrity, authenticity, availability |
| শনাক্তকরণ | কঠিন (কোনো চিহ্ন থাকে না) | তুলনামূলক সহজ |
| কৌশল | **Prevention** (encryption) | **Detection + recovery** |

**Exam trap:** Traffic analysis **passive** attack — encryption থাকলেও কে কার সঙ্গে কতটা কথা বলছে তা ফাঁস হয়।

### What are the main interception and spoofing attacks?

| Attack | Mechanism | Defense |
|---|---|---|
| **Eavesdropping / sniffing** | NIC promiscuous mode-এ (Wireshark, tcpdump) অন্যের traffic ধরা; hub বা mirror port-এ সহজ | Encryption (TLS, SSH, IPsec), switched network, VLAN |
| **MITM** | Attacker দুই পক্ষের মাঝে বসে relay ও বদল করে | Certificate validation, mutual auth, HSTS, certificate pinning |
| **IP spoofing** | Source IP জাল করে packet পাঠানো (DoS ও reflection-এ প্রচলিত) | Ingress/egress filtering (BCP 38), uRPF |
| **ARP poisoning/spoofing** | জাল ARP reply দিয়ে gateway-এর IP-কে attacker-এর MAC-এ map করানো → LAN-এ MITM | **Dynamic ARP Inspection (DAI)**, DHCP snooping, static ARP |
| **MAC flooding** | জাল MAC দিয়ে switch-এর CAM table ভরিয়ে ফেলা → switch hub-এর মতো flood করে | **Port security** (MAC সংখ্যা সীমিত) |
| **DNS spoofing / cache poisoning** | জাল DNS reply দিয়ে ভুল IP-তে পাঠানো | DNSSEC, random source port/TXID (বিস্তারিত: DNS Internals chapter) |
| **Replay** | বৈধ message (যেমন login token) ধরে পরে আবার পাঠানো | **Nonce, timestamp, sequence number**, session token expiry |
| **Session hijacking** | Session cookie/token চুরি করে (XSS, sniffing) বা TCP sequence অনুমান করে session দখল | HTTPS, `HttpOnly`/`Secure` cookie, login-এর পর session ID পরিবর্তন, idle timeout |

### What are DoS and DDoS attacks and their categories?

- **DoS:** একটি উৎস থেকে resource শেষ করে service বন্ধ করা। **DDoS:** অনেক উৎস (সাধারণত **botnet** — malware-আক্রান্ত হাজার হাজার device, C2 server দিয়ে নিয়ন্ত্রিত, যেমন Mirai IoT botnet) থেকে একসঙ্গে।

| Category | লক্ষ্য | মাপ | উদাহরণ |
|---|---|---|---|
| **Volumetric** | Bandwidth শেষ করা | bps | UDP flood, ICMP flood, DNS/NTP amplification |
| **Protocol** | Server/firewall-এর state table | packets per second | **SYN flood** (half-open connection দিয়ে backlog ভরানো; প্রতিরক্ষা SYN cookies — বিস্তারিত: TCP Handshakes chapter), Ping of Death, Smurf |
| **Application layer (L7)** | Web server/app-এর CPU/DB | requests per second | HTTP GET/POST flood, Slowloris (অনেক connection ধীরে ধীরে খোলা রাখা) |

- **Reflection:** Attacker victim-এর IP spoof করে কোনো তৃতীয় server-এ request পাঠায়; reply যায় victim-এর কাছে।
- **Amplification:** ছোট request-এ বড় response দেয় এমন UDP service ব্যবহার — DNS (ANY query), NTP (monlist), Memcached (সবচেয়ে বড় factor, হাজার গুণের বেশি), SSDP। Amplification factor = response size / request size।
- **Smurf:** ICMP echo request broadcast address-এ, source = victim IP → সবাই victim-কে reply দেয়।
- Defense: rate limiting, SYN cookies, CDN/anycast, DDoS scrubbing service, BCP 38 filtering, অব্যবহৃত UDP service বন্ধ, WAF (L7)।

**Exam trap:** DDoS মূলত **availability** আক্রমণ করে, confidentiality নয়। Reflection/amplification প্রায় সবসময় **UDP** ব্যবহার করে, কারণ UDP-তে handshake নেই এবং source IP spoof করা যায়।

### What are social engineering and phishing variants?

- **Social engineering:** প্রযুক্তি নয়, মানুষের বিশ্বাস/ভয়/তাড়াহুড়োকে কাজে লাগানো। কৌশল: pretexting, baiting (USB ফেলে রাখা), tailgating/piggybacking (পেছনে ঢুকে পড়া), shoulder surfing, dumpster diving, quid pro quo।
- **Phishing:** জাল email/website দিয়ে credential বা টাকা আদায়, সাধারণত গণহারে।
  - **Spear phishing:** নির্দিষ্ট ব্যক্তি/প্রতিষ্ঠানকে লক্ষ্য করে, ব্যক্তিগত তথ্যসহ।
  - **Whaling:** উচ্চপদস্থ executive (CEO/CFO) লক্ষ্য।
  - **Vishing:** voice/phone call। **Smishing:** SMS। **Pharming:** DNS/hosts file বিকৃত করে সঠিক URL টাইপ করলেও জাল site-এ পাঠানো।
  - **BEC (Business Email Compromise):** executive সেজে টাকা transfer করানো।
- Defense: user awareness training, SPF/DKIM/DMARC email authentication, MFA (বিশেষত FIDO2), URL filtering।

**Exam trap:** Vishing = **voice**, smishing = **SMS**। Pharming-এ user ভুল link-এ click না করেও প্রতারিত হয় — phishing থেকে এখানেই পার্থক্য।

### What are password attacks, zero-day, and port scanning?

| Attack | কাজ | Defense |
|---|---|---|
| **Brute force** | সব সম্ভাব্য combination চেষ্টা | দীর্ঘ password, account lockout, rate limit, MFA |
| **Dictionary** | সাধারণ শব্দ/leaked password list (rockyou) চেষ্টা | জটিল password, breached-password check |
| **Rainbow table** | আগে থেকে হিসাব করা hash → password table দিয়ে দ্রুত lookup | **Salt** |
| **Credential stuffing** | অন্য site থেকে leak হওয়া username/password জোড়া চেষ্টা | MFA, password reuse না করা |
| **Password spraying** | অনেক account-এ একটি সাধারণ password (lockout এড়াতে) | MFA, anomaly detection |

- Tool: John the Ripper, Hashcat (offline), Hydra (online)।
- **Zero-day:** এমন দুর্বলতা যা vendor জানে না বা যার patch এখনো নেই ("শূন্য দিন" সময় পেয়েছে)। Signature-based tool ধরতে পারে না; anomaly/behavior detection, sandboxing, defense in depth দরকার।
- **Port scanning:** কোন port খোলা ও কোন service চলছে তা জানা — attack-এর reconnaissance ধাপ। Tool: **Nmap**। প্রকার: TCP connect scan (পূর্ণ handshake), **SYN/half-open/stealth scan** (SYN পাঠায়, SYN-ACK পেলে RST), UDP scan, FIN/Xmas/Null scan। Defense: অপ্রয়োজনীয় port বন্ধ, firewall, IDS-এ scan detection।
- **Vulnerability scanner:** Nessus, OpenVAS। **Exploit framework:** Metasploit।

**Exam trap:** Rainbow table ঠেকায় **salt**, brute force ঠেকায় **lockout/rate limiting**। Nmap-এর default (root হিসেবে) scan হলো **SYN scan** (`-sS`)।

---

## 136. What are the types of malware, and how do virus, worm, and trojan differ?

### How do the malware types compare?

| Malware | মূল বৈশিষ্ট্য | ছড়ায় কীভাবে |
|---|---|---|
| **Virus** | অন্য file/program-এর সঙ্গে নিজেকে **যুক্ত** করে; host চালালে সক্রিয় হয় | **User action** দরকার (file খোলা/চালানো) |
| **Worm** | **Standalone**, নিজেই network দিয়ে **self-replicate** করে | User action ছাড়াই, দুর্বলতা exploit করে (WannaCry, Morris worm, Conficker) |
| **Trojan horse** | বৈধ software সেজে থাকে, ভেতরে ক্ষতিকর কাজ | User নিজেই install করে; **নিজে replicate করে না** |
| **Ransomware** | Data encrypt করে (বা চুরি করে) মুক্তিপণ দাবি | Phishing, RDP, worm-like (WannaCry) |
| **Spyware** | গোপনে তথ্য/activity সংগ্রহ | Bundled software, trojan |
| **Adware** | অনাকাঙ্ক্ষিত বিজ্ঞাপন দেখায় | Free software bundle |
| **Rootkit** | Admin/root স্তরে লুকিয়ে থাকে, নিজেকে ও অন্য malware-কে OS থেকে আড়াল করে (kernel, bootkit) | Trojan/exploit-এর পর install |
| **Keylogger** | Keystroke রেকর্ড করে (password চুরি) | Software বা hardware device |
| **Logic bomb** | নির্দিষ্ট **শর্ত/তারিখ** পূরণ হলে সক্রিয় হয় (প্রায়ই insider রাখে) | Legitimate code-এর ভেতরে বসানো |
| **Backdoor** | স্বাভাবিক authentication এড়িয়ে গোপন প্রবেশপথ | Trojan, developer-এর রেখে যাওয়া |
| **Bot / botnet** | Attacker-এর **C2** server থেকে remote-controlled device; অনেকগুলো মিলে botnet | Worm/trojan দিয়ে সংক্রমণ |

- **RAT (Remote Access Trojan):** trojan + backdoor — পূর্ণ remote control।
- **Fileless malware:** disk-এ file না রেখে memory/PowerShell-এ চলে।
- **Polymorphic/metamorphic virus:** প্রতিবার নিজের code রূপ বদলায় → signature detection এড়ায়।
- **Macro virus:** Office document-এর macro-তে থাকে।
- Defense: antivirus/EDR, patching, least privilege, email filtering, application whitelisting, offline backup (ransomware-এর বিরুদ্ধে 3-2-1 backup)।

**Exam trap (classic):** Virus-এর **host file ও user action** লাগে; worm **নিজে নিজে network-এ ছড়ায়**; trojan **ছদ্মবেশী এবং replicate করে না**। "Self-replicating without user intervention" = worm। "Activates on a specific date" = logic bomb (time bomb)।

---

## 137. What are the types of firewalls, at which OSI layer do they work, and what is a DMZ?

Firewall একটি নির্দিষ্ট **rule set** অনুযায়ী trusted ও untrusted network-এর মধ্যে traffic allow/deny করে।

### What are the firewall types and their OSI layers?

| Type | OSI layer | কী দেখে | সুবিধা / অসুবিধা |
|---|---|---|---|
| **Packet filter (stateless)** | L3–L4 (Network/Transport) | প্রতিটি packet আলাদাভাবে: src/dst IP, port, protocol | দ্রুত, সস্তা (router ACL); connection-এর প্রসঙ্গ বোঝে না, spoofing ও fragment দিয়ে ঠকানো যায় |
| **Stateful inspection** | L3–L4 | **State table**-এ connection track করে; ভেতর থেকে শুরু হওয়া connection-এর reply স্বয়ংক্রিয়ভাবে allow | নিরাপদ, বর্তমান standard; payload দেখে না |
| **Circuit-level gateway** | **L5 (Session)** | TCP handshake/session বৈধ কি না; packet content নয় | Internal IP লুকায় (যেমন **SOCKS**); application data যাচাই করে না |
| **Application-level gateway (proxy firewall)** | **L7 (Application)** | পূর্ণ payload, command (HTTP, FTP, SMTP) | সবচেয়ে গভীর পরিদর্শন, logging; ধীর, প্রতিটি protocol-এর জন্য আলাদা proxy |
| **NGFW (Next-Generation)** | L3–L7 | Stateful + **DPI** + application awareness + IPS + user identity + TLS inspection | একটি box-এ অনেক কাজ (Palo Alto, Fortinet); ব্যয়বহুল |
| **WAF (Web Application Firewall)** | L7 (HTTP/HTTPS) | Web request — **SQL injection, XSS**, OWASP Top 10 | শুধু web app রক্ষা করে (ModSecurity, Cloudflare WAF) |

**Exam trap:** Stateless packet filter ও stateful দুটোই মূলত **L3–L4**; পার্থক্য হলো state table। Circuit-level = **Session layer (L5)**। SQL injection ঠেকায় **WAF**, সাধারণ packet filter নয়।

### What is a DMZ, and how do single and dual firewall designs differ?

- **DMZ (Demilitarized Zone / perimeter network):** একটি আলাদা subnet যেখানে public-facing server (web, mail, DNS, reverse proxy) থাকে। Internet থেকে DMZ-এ আসা যায়, কিন্তু DMZ থেকে internal LAN-এ সরাসরি যাওয়া নিষিদ্ধ — DMZ server আক্রান্ত হলেও ভেতরের network রক্ষা পায়।

| Design | গঠন | বৈশিষ্ট্য |
|---|---|---|
| **Single firewall (three-legged)** | একটি firewall-এ তিনটি interface: Internet, DMZ, LAN | সস্তা; firewall-টি single point of failure |
| **Dual firewall (back-to-back / screened subnet)** | Internet → outer firewall → DMZ → inner firewall → LAN | বেশি নিরাপদ; প্রায়ই দুটি ভিন্ন vendor-এর firewall (একটির bug অন্যটিতে থাকবে না) |

- **Bastion host:** DMZ-এ শক্তভাবে hardened, সরাসরি আক্রমণের মুখোমুখি host।

### What are ACL basics and host vs network firewalls?

- **ACL:** rule-এর ক্রমিক তালিকা; উপর থেকে নিচে মেলানো হয়, **প্রথম match-এ থামে**।
- শেষে একটি অদৃশ্য **implicit deny** (deny any) থাকে — কোনো rule না মিললে traffic বাতিল। তাই নির্দিষ্ট rule ওপরে, সাধারণ rule নিচে রাখতে হয়।
- Cisco: **standard ACL** (1–99, শুধু source IP, destination-এর কাছে বসান), **extended ACL** (100–199, src/dst IP, protocol, port; source-এর কাছে বসান)।
- **Host-based firewall:** একটি device-এর ওপর চলে (Windows Defender Firewall, iptables/nftables, ufw) — ভেতরের lateral movement থেকেও রক্ষা। **Network-based firewall:** network-এর সীমানায় আলাদা appliance, পুরো segment রক্ষা করে। Defense in depth-এ দুটোই।

```text
access-list 101 permit tcp any host 203.0.113.10 eq 443
access-list 101 permit tcp any host 203.0.113.10 eq 80
access-list 101 deny   ip any any log      ! explicit deny for logging
! (implicit deny any already exists at the end)
```

**Exam trap:** ACL rule না মিললে default action **deny** (implicit deny), permit নয়। Rule-এর **ক্রম** গুরুত্বপূর্ণ — "deny any" প্রথমে থাকলে পরের সব permit অকেজো।

---

## 138. What are IDS and IPS, how do they detect attacks, and what is a honeypot?

### How do IDS and IPS differ?

| | IDS (Intrusion Detection System) | IPS (Intrusion Prevention System) |
|---|---|---|
| অবস্থান | **Out-of-band / passive** — SPAN/mirror port বা TAP থেকে copy দেখে | **Inline** — traffic এর ভেতর দিয়েই যায় |
| প্রতিক্রিয়া | **Alert/log** করে, নিজে আটকায় না | Packet **drop/block**, connection reset |
| Latency | প্রভাব নেই | সামান্য যোগ হয় |
| ব্যর্থ হলে | Network চলতে থাকে | Fail-open বা fail-close সিদ্ধান্ত লাগে |
| False positive-এর ক্ষতি | অপ্রয়োজনীয় alert | **বৈধ traffic block** হয়ে যায় |

- **NIDS/NIPS:** network segment-এর traffic দেখে। **HIDS/HIPS:** একটি host-এর log, system call, file integrity দেখে (OSSEC, Wazuh, Tripwire)। HIDS encrypted traffic decrypt হওয়ার পরের অবস্থা দেখতে পারে; NIDS পারে না।
- Tool: **Snort** (open-source NIDS/NIPS, Cisco), **Suricata** (multi-threaded, Snort-compatible rule), **Zeek** (আগে Bro, network analysis)।

### What are signature-based and anomaly-based detection?

| | Signature (misuse/knowledge) | Anomaly (behavior/statistical) |
|---|---|---|
| পদ্ধতি | জানা attack pattern-এর database-এর সঙ্গে মেলানো | স্বাভাবিক **baseline** শিখে বিচ্যুতি ধরা |
| Zero-day ধরে | **না** | **হ্যাঁ** (সম্ভাব্য) |
| False positive | কম | **বেশি** |
| রক্ষণাবেক্ষণ | Signature নিয়মিত update | Baseline শেখার সময় লাগে |

- আরেকটি ধরন: **stateful protocol analysis / specification-based** — protocol-এর প্রত্যাশিত আচরণ থেকে বিচ্যুতি।

### What are false positives and false negatives?

| | অর্থ | ঝুঁকি |
|---|---|---|
| True positive | আক্রমণ ছিল, alert হয়েছে | — |
| **False positive** | বৈধ traffic-কে আক্রমণ বলেছে | Alert fatigue, IPS-এ বৈধ user block |
| True negative | আক্রমণ ছিল না, alert হয়নি | — |
| **False negative** | আক্রমণ ছিল, **ধরা পড়েনি** | **সবচেয়ে বিপজ্জনক** |

- **SIEM** (Splunk, QRadar, Wazuh): বিভিন্ন উৎসের log একত্র করে correlation ও alert। **SOAR**: স্বয়ংক্রিয় response।

### What are honeypots and honeynets?

- **Honeypot:** ইচ্ছাকৃতভাবে দুর্বল দেখানো decoy system; কোনো বৈধ ব্যবহার নেই, তাই এতে যেকোনো access-ই সন্দেহজনক। উদ্দেশ্য: attacker-কে বিভ্রান্ত করা ও তাদের কৌশল শেখা। Low-interaction (service emulate) বনাম high-interaction (আসল OS)।
- **Honeynet:** একাধিক honeypot মিলে একটি পুরো decoy network। **Honeytoken:** জাল credential/record যা ব্যবহৃত হলেই alarm।
- আইনি সতর্কতা: honeypot যেন **entrapment** না হয় এবং অন্যদের আক্রমণে ব্যবহৃত না হয়।

**Exam trap:** IDS = **detect + alert** (passive), IPS = **detect + block** (inline)। Anomaly-based zero-day ধরতে পারে কিন্তু false positive বেশি; signature-based উল্টো। সবচেয়ে বিপজ্জনক হলো **false negative**।

---

## 139. What is a VPN, and how does IPsec work (AH, ESP, modes, IKE, SA)?

### What are the VPN types?

VPN public network (Internet)-এর ওপর **encrypted tunnel** তৈরি করে, যেন দূরের device একই private network-এ আছে।

| Type | কার মধ্যে | উদাহরণ |
|---|---|---|
| **Site-to-site** | দুই office-এর gateway/router-এর মধ্যে; user-এর কিছু install লাগে না | Branch ↔ HQ IPsec tunnel |
| **Remote access** | একক user device ↔ company VPN gateway | Laptop-এ VPN client |
| **Full vs split tunnel** | Full: সব traffic VPN দিয়ে; split: শুধু corporate traffic VPN দিয়ে | — |

| | IPsec VPN | SSL/TLS VPN |
|---|---|---|
| Layer | **Network (L3)** | Transport/Application (TLS-এর ওপর) |
| Client | সাধারণত আলাদা client/OS config | Browser (clientless portal) বা হালকা client |
| Port | UDP 500, 4500, IP protocol 50/51 | সাধারণত TCP 443 → firewall সহজে পার হয় |
| ব্যবহার | Site-to-site-এ প্রধান | Remote access-এ জনপ্রিয় |

### What are AH and ESP?

| | **AH (Authentication Header)** | **ESP (Encapsulating Security Payload)** |
|---|---|---|
| IP protocol number | **51** | **50** |
| Confidentiality (encryption) | **না** | **হ্যাঁ** |
| Integrity + data origin auth | হ্যাঁ (outer IP header-এর অপরিবর্তনীয় অংশসহ) | হ্যাঁ (payload; outer IP header বাদে) |
| Anti-replay | হ্যাঁ (sequence number) | হ্যাঁ |
| NAT-এর সঙ্গে | **কাজ করে না** — NAT IP header বদলালে AH integrity check ব্যর্থ | কাজ করে **NAT-T** দিয়ে (ESP-কে UDP 4500-এ wrap) |
| বাস্তব ব্যবহার | প্রায় অপ্রচলিত | প্রায় সব IPsec VPN |

**Exam trap:** AH **কোনো encryption দেয় না** — শুধু integrity ও authentication। "AH provides confidentiality" ভুল option। AH NAT-এর সঙ্গে ভেঙে যায়।

### What are transport and tunnel modes?

```text
Original:        [IP hdr][TCP/UDP][Data]
Transport (ESP): [IP hdr][ESP hdr][TCP/UDP][Data][ESP trailer][ESP auth]
                          |------- encrypted --------|
Tunnel (ESP):    [New IP hdr][ESP hdr][Orig IP hdr][TCP/UDP][Data][ESP trailer][ESP auth]
                                      |------------- encrypted -------------|
```

| | Transport mode | Tunnel mode |
|---|---|---|
| কী রক্ষা পায় | শুধু payload; মূল IP header অক্ষত | **পুরো মূল IP packet**; নতুন outer IP header যোগ হয় |
| ব্যবহার | Host-to-host (end-to-end) | **Gateway-to-gateway (site-to-site VPN)**, remote access |
| মূল src/dst IP লুকানো | না | হ্যাঁ |

### What are IKE and SA?

- **SA (Security Association):** একমুখী (**unidirectional**) চুক্তি — কোন algorithm, key, lifetime। দুইমুখী যোগাযোগে কমপক্ষে **দুটি SA**। প্রতিটি SA শনাক্ত হয় **SPI** (Security Parameter Index) + destination IP + protocol (AH/ESP) দিয়ে। SAD-এ SA, SPD-এ policy রাখা হয়।
- **IKE (Internet Key Exchange):** UDP **500** (NAT থাকলে 4500)। Diffie–Hellman দিয়ে key তৈরি এবং PSK বা certificate দিয়ে peer authentication।
  - **IKEv1:** Phase 1 (ISAKMP SA, Main mode 6 message / Aggressive mode 3 message) → Phase 2 (Quick mode, IPsec SA)।
  - **IKEv2:** সহজতর (প্রাথমিক বিনিময় 4 message), built-in NAT-T, MOBIKE (mobile-এ IP বদলালেও টিকে থাকে)।

**Exam trap:** SA **একমুখী**, তাই দুইমুখী tunnel-এ দুটি SA। IKE port **UDP 500**, NAT-T **UDP 4500**। ESP = protocol **50**, AH = **51** (port নয়, IP protocol number)।

### Which tunneling protocols are used?

| Protocol | Layer / transport | নিরাপত্তা | মন্তব্য |
|---|---|---|---|
| **PPTP** | L2; TCP 1723 + GRE (protocol 47) | **Insecure** (MS-CHAPv2 ভাঙা) | ব্যবহার করবেন না |
| **L2TP/IPsec** | L2TP (UDP 1701) নিজে encryption দেয় না; IPsec দিয়ে মোড়ানো | Secure | L2TP একা = encryption নেই |
| **IPsec (IKEv2)** | L3 | Secure | Mobile-এ ভালো (MOBIKE) |
| **OpenVPN** | TLS-ভিত্তিক; সাধারণত UDP 1194 (বা TCP 443) | Secure | Open-source, flexible |
| **WireGuard** | UDP (প্রচলিত port 51820) | Secure, আধুনিক (ChaCha20-Poly1305, Curve25519) | খুব ছোট codebase, দ্রুত, Linux kernel-এ অন্তর্ভুক্ত |
| GRE | IP protocol 47 | **কোনো encryption নেই** | Multicast/routing protocol tunnel; প্রায়ই GRE over IPsec |

**Exam trap:** **L2TP নিজে encryption দেয় না** — তাই সবসময় L2TP/IPsec। PPTP সবচেয়ে দুর্বল VPN protocol।

---

## 140. Which authentication protocols (Kerberos, RADIUS, TACACS+, LDAP, SSO) and layer-wise security protocols should you know?

### How does Kerberos work?

MIT-তে তৈরি **ticket-based** authentication protocol, **symmetric key** cryptography ব্যবহার করে; Windows Active Directory-র default authentication। Password কখনো network দিয়ে যায় না।

- **KDC (Key Distribution Center)** = **AS (Authentication Server)** + **TGS (Ticket Granting Server)**।
- **TGT (Ticket Granting Ticket):** login-এ একবার পাওয়া যায়, পরে service ticket চাইতে ব্যবহৃত হয় → **SSO**।
- **Port 88** (UDP ও TCP)।
- **Time synchronization** জরুরি: ticket/authenticator-এ timestamp থাকে, replay ঠেকাতে; default সর্বোচ্চ clock skew সাধারণত **5 মিনিট** (তাই NTP লাগে)।
- **Realm:** একটি Kerberos administrative domain।

```mermaid
sequenceDiagram
    participant C as Client
    participant K1 as KDC - AS
    participant K2 as KDC - TGS
    participant S as Service
    C->>K1: 1. AS-REQ (user ID, timestamp)
    K1->>C: 2. AS-REP: TGT + session key<br/>(encrypted with user's key)
    C->>K2: 3. TGS-REQ: TGT + authenticator + service name
    K2->>C: 4. TGS-REP: service ticket + service session key
    C->>S: 5. AP-REQ: service ticket + authenticator
    S->>C: 6. AP-REP (optional mutual auth)
```

- দুর্বলতা: KDC single point of failure; attack — **pass-the-ticket**, **golden ticket** (krbtgt hash চুরি), **Kerberoasting**।

**Exam trap:** Kerberos **symmetric** cryptography ব্যবহার করে (asymmetric নয়), port **88**, এবং clock skew বেশি হলে authentication ব্যর্থ হয়।

### How do RADIUS and TACACS+ compare?

| | **RADIUS** | **TACACS+** |
|---|---|---|
| Transport / port | **UDP** 1812 (auth), 1813 (accounting); পুরোনো 1645/1646 | **TCP 49** |
| Encryption | শুধু **password** encrypt (বাকি packet cleartext) | **পুরো packet body** encrypt |
| AAA | Authentication ও authorization **একসঙ্গে** (combined) | তিনটি A **আলাদা** (separate) |
| Standard | Open IETF standard (RFC 2865) | Cisco-উদ্ভূত (পরে RFC 8907 informational) |
| প্রধান ব্যবহার | **Network access**: Wi-Fi (802.1X/WPA2-Enterprise), VPN, ISP dial-up | **Device administration**: router/switch-এ admin login, **per-command authorization** |

- **Diameter:** RADIUS-এর উত্তরসূরি (TCP/SCTP 3868), 4G/LTE core-এ ব্যবহৃত।

**Exam trap:** RADIUS = **UDP + শুধু password encrypted + combined authN/authZ**; TACACS+ = **TCP 49 + পুরো body encrypted + AAA আলাদা**। এই তিনটি পার্থক্য উল্টে দেওয়া common ভুল option।

### What are LDAP, SSO, OAuth, and OpenID Connect?

- **LDAP:** directory (user, group, device) query ও modify করার protocol — TCP **389**, LDAPS **636**; Active Directory LDAP-সমর্থিত।
- **SSO (Single Sign-On):** একবার login করে বহু application ব্যবহার (Kerberos, SAML, OIDC দিয়ে বাস্তবায়িত)। সুবিধা: কম password; ঝুঁকি: একটি credential ফাঁস হলে সব যায়।
- **SAML:** XML-ভিত্তিক enterprise SSO (IdP ↔ SP)।
- **OAuth 2.0:** **Authorization** framework — third-party app-কে password না দিয়ে সীমিত access token দেওয়া ("Allow this app to read your contacts")।
- **OpenID Connect (OIDC):** OAuth 2.0-এর ওপর **authentication** layer — **ID token (JWT)** দিয়ে user কে তা জানায় ("Sign in with Google")।

**Exam trap:** OAuth = **authorization** (access delegation), OpenID Connect = **authentication** (identity)। "OAuth দিয়ে login" আসলে OIDC।

### Which security protocols operate at which layer?

| Layer | Protocol | কাজ |
|---|---|---|
| Data link (L2) | **WPA2/WPA3**, **802.1X** (port-based NAC, EAP), MACsec (802.1AE) | Wireless/LAN access control ও encryption |
| Network (L3) | **IPsec** (AH/ESP, IKE) | IP packet encryption, VPN |
| Transport (L4) | **TLS/SSL**, **DTLS** (UDP-এর জন্য TLS) | End-to-end channel encryption |
| Application (L7) | **HTTPS** (443), **SSH** (22), **SFTP** (SSH-এর ওপর, 22), FTPS (FTP over TLS, 990), **S/MIME** ও **PGP** (email), **DNSSEC** (DNS response authenticity), Kerberos | Protocol-নির্দিষ্ট সুরক্ষা |

- **S/MIME** X.509 certificate (CA hierarchy) ব্যবহার করে; **PGP/GPG** web of trust।
- **DNSSEC** DNS response-এর **authenticity ও integrity** দেয়, **confidentiality দেয় না** (সেটি DoH/DoT-এর কাজ)।
- **SSL** (SSLv2/v3) ও TLS 1.0/1.1 deprecated; বর্তমানে TLS 1.2 ও 1.3।
- Wireless security (WEP/WPA/WPA2/WPA3, TKIP vs CCMP, enterprise vs personal) — বিস্তারিত: Wireless & Mobile chapter।

**Exam trap:** **SFTP ≠ FTPS** — SFTP চলে SSH-এর ওপর (port 22), FTPS চলে FTP + TLS-এর ওপর। IPsec = **network layer**, TLS = **transport layer**-এর ওপরে (session/presentation হিসেবেও কিছু বইয়ে দেখানো হয়)। DNSSEC encryption করে না।

### What is the Bangladesh legal context?

- **Digital Security Act 2018** বাতিল করে **Cyber Security Act 2023** প্রণয়ন করা হয়; এরপর 2025-এ অন্তর্বর্তী সরকার **Cyber Security Ordinance 2025** জারি করে 2023-এর আইনটি প্রতিস্থাপন করে। সংশ্লিষ্ট সংস্থা: National Cyber Security Agency, এবং সরকারি CERT হিসেবে **BGD e-GOV CIRT**।

**Exam trap:** পুরোনো প্রশ্নে "Digital Security Act" উত্তর হতে পারে (2018); বর্তমান আইন জিজ্ঞাসা করলে প্রশ্নের সাল দেখে উত্তর দিন — DSA 2018 আর কার্যকর নয়।
