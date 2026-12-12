---
sidebar_position: 1
title: 'Data Link Layer'
---

## 28. What does the Data Link Layer do, and what are its sublayers?

Data Link Layer (DLL, OSI Layer 2) একই link-এ যুক্ত দুইটি adjacent node-এর মধ্যে **hop-to-hop** reliable delivery দেয়। Network Layer থেকে আসা packet-কে **frame**-এ encapsulate করে physical layer-এ পাঠায়। PDU = **frame**।

মূল কাজ:
- **Framing:** bit stream-কে frame-এ ভাগ করা, frame-এর শুরু ও শেষ চিহ্নিত করা।
- **Physical addressing:** header-এ source ও destination MAC address বসানো।
- **Error control:** CRC/FCS দিয়ে error detection; কিছু protocol-এ retransmission (ARQ)।
- **Flow control:** দ্রুত sender যেন ধীর receiver-কে overwhelm না করে।
- **Access control:** shared medium-এ কে কখন transmit করবে (MAC protocol)।

### What are the LLC and MAC sublayers?

| Sublayer | Standard | কাজ |
|---|---|---|
| **LLC** (Logical Link Control), upper | IEEE 802.2 | Network layer-এর সাথে interface, protocol multiplexing, (optional) flow ও error control |
| **MAC** (Media Access Control), lower | IEEE 802.3 (Ethernet), 802.11 (Wi-Fi) | Framing, MAC addressing, channel access (CSMA/CD, CSMA/CA), FCS |

**Exam trap:** MAC address ও channel access দুটোই **MAC sublayer**-এর কাজ, LLC-এর নয়। IEEE 802 model শুধু OSI-এর Layer 1 ও Layer 2 cover করে।

### What are the framing methods?

| Method | কীভাবে কাজ করে | সমস্যা / ব্যবহার |
|---|---|---|
| **Character count** | Header-এ frame-এর মোট byte সংখ্যা থাকে | Count field corrupt হলে receiver sync হারায়; বাস্তবে একা ব্যবহার হয় না |
| **Byte (character) stuffing** | শুরু-শেষে FLAG byte; data-তে FLAG বা ESC থাকলে আগে ESC byte বসানো হয় | Byte-oriented; PPP (flag 0x7E, escape 0x7D) |
| **Bit stuffing** | Flag `01111110`; data-তে পরপর পাঁচটি 1-এর পর sender একটি 0 ঢোকায় | Bit-oriented; HDLC |
| **Physical layer coding violation** | Encoding-এ invalid symbol দিয়ে boundary চিহ্নিত | 4B/5B ইত্যাদিতে |

### How does bit stuffing work? (worked example)

Rule: sender data অংশে পরপর **পাঁচটি 1** পেলেই পরে একটি **0** stuff করে (পরের bit যাই হোক)। Receiver পাঁচটি 1-এর পর 0 পেলে সেটি সরিয়ে ফেলে; 1 পেলে (অর্থাৎ ছয়টি 1) সেটি flag।

```text
Original data : 0 11111 11111 11 00          (011111111111100)
Stuffed data  : 0 11111 0 11111 0 11 00      (01111101111101100)
On the wire   : 01111110 | 01111101111101100 | 01111110
                  flag          payload          flag
```

Data-তে হুবহু flag `01111110` থাকলে stuffing-এর পর হয় `011111010`, ফলে receiver ভুল করে frame শেষ ধরবে না।

**Exam trap:** Stuffing হয় **পাঁচটি** 1-এর পর, ছয়টির পর নয়। পাঁচটি 1-এর পরের bit 0 হলেও stuffing হয়। Byte stuffing-এ ESC byte stuff হয়, bit stuffing-এ একটি 0 bit।

## 29. How are errors detected at the data link layer?

Error type: **single-bit error** (একটি bit উল্টে যায়) ও **burst error** (একাধিক পাশাপাশি bit; burst length = প্রথম থেকে শেষ corrupted bit পর্যন্ত)। Serial transmission-এ burst error বেশি সাধারণ।

### What do single parity and 2D parity detect?

- **Single (1D) parity:** data-র সাথে 1 bit যোগ করে মোট 1-এর সংখ্যা even (even parity) বা odd (odd parity) করা হয়।
  - সব **odd-সংখ্যক** bit error detect করে; even-সংখ্যক (2, 4…) error ধরতে পারে না।
  - Correction করতে পারে না।
- **2D parity:** data-কে row-column আকারে সাজিয়ে প্রতিটি row ও column-এর parity।
  - সব 1, 2, 3-bit error detect করে; **single-bit error locate ও correct** করতে পারে (row ও column parity মিলে position)।
  - কিছু 4-bit error (আয়তক্ষেত্রের চার কোণে) ধরতে পারে না।

```text
Even parity, data 1011001 (four 1s)  -> parity bit 0 -> 10110010
Even parity, data 1101011 (five 1s)  -> parity bit 1 -> 11010111
```

**Exam trap:** Simple parity **2-bit error ধরতে পারে না**। 2D parity single-bit error **correct** করতে পারে, যা 1D parity পারে না।

### What is the Internet checksum?

Data-কে 16-bit word-এ ভাগ করে **one's complement sum** নিয়ে তার complement পাঠানো হয়; IPv4 header, TCP, UDP এটি ব্যবহার করে। Layer 2 সাধারণত checksum নয়, CRC ব্যবহার করে। (বিস্তারিত: Internet Protocols chapter)

**Exam trap:** Ethernet-এর FCS = **CRC-32**, checksum নয়। Checksum দুইটি word-এর ক্রম বদলে গেলে (reordering) ধরতে পারে না, CRC পারে।

### How does CRC work? (worked modulo-2 example)

CRC (Cyclic Redundancy Check) polynomial division-ভিত্তিক। Generator `G(x)`-এর degree r হলে (bit length r+1):
1. Data-র শেষে **r টি 0** যোগ করুন।
2. Generator দিয়ে **modulo-2 division** (XOR, কোনো carry/borrow নেই) করুন।
3. Remainder (r bit) = CRC; এটি original data-র শেষে বসিয়ে পাঠান।
4. Receiver পুরো codeword-কে একই generator দিয়ে ভাগ করে; remainder **0** হলে error নেই।

Data = `100100`, Generator = `1101` (x³ + x² + 1, r = 3):

```text
Dividend = 100100 000   (3 zeros appended)

step  current 4 bits   XOR 1101   result
1     1001             1101       0100
2     1000             1101       0101
3     1010             1101       0111
4     1110             1101       0011
5     0110 (lead 0)    skip       -
6     1100             1101       0001

Remainder (last 3 bits) = 001
Transmitted codeword    = 100100 001 = 100100001
```

Receiver check:
```text
100100001 / 1101  -> remainder 000  => accept
100000001 / 1101  -> remainder 011  (bit flipped) => error detected, discard
```

### Which errors does CRC detect?

- সব single-bit error (G-এ একাধিক term থাকলে)।
- সব double-bit error (G উপযুক্তভাবে বাছাই করলে)।
- সব odd-সংখ্যক error, যদি G-এ (x + 1) factor থাকে।
- Length ≤ r এমন **সব burst error**; length r+1 হলে detect probability 1 − (1/2)^(r−1), তার বেশি হলে 1 − (1/2)^r।
- Common generator: CRC-8, CRC-16, **CRC-32** (Ethernet, Wi-Fi FCS)।

**Exam trap:** Generator-এ n bit থাকলে append করা 0-এর সংখ্যা **n − 1** (degree), n নয়। CRC শুধু **detect** করে, correct করে না; corrupted Ethernet frame নীরবে drop হয়।

## 30. How does Hamming code correct errors?

Hamming code একটি **forward error correction (FEC)** code: receiver retransmission ছাড়াই single-bit error locate করে correct করে।

### How many parity bits are needed?

m data bit ও r parity bit হলে, r bit দিয়ে m + r টি position এবং "no error" অবস্থা আলাদা করতে হবে:

```text
2^r >= m + r + 1

m = 4  -> r = 3  (2^3 = 8 >= 8)     Hamming(7,4)
m = 7  -> r = 4  (2^4 = 16 >= 12)   Hamming(11,7)
m = 8  -> r = 4  (16 >= 13)
m = 16 -> r = 5  (32 >= 22)
m = 32 -> r = 6  (64 >= 39)
```

Parity bit বসে **2-এর power position-এ** (1, 2, 4, 8…)। Parity bit Pk সেই সব position cover করে যাদের binary-তে k-এর bit set:
- P1 → 1, 3, 5, 7…
- P2 → 2, 3, 6, 7…
- P4 → 4, 5, 6, 7…

### Worked example: encode 4-bit data, then correct an error

Data = `1011` → D3 = 1, D5 = 0, D6 = 1, D7 = 1 (even parity):

```text
P1 = D3 xor D5 xor D7 = 1 xor 0 xor 1 = 0
P2 = D3 xor D6 xor D7 = 1 xor 1 xor 1 = 1
P4 = D5 xor D6 xor D7 = 0 xor 1 xor 1 = 0

Position : 1  2  3  4  5  6  7
Bit      : P1 P2 D3 P4 D5 D6 D7
Codeword : 0  1  1  0  0  1  1   -> 0110011
```

Receiver পায় `0110001` (position 6 উল্টে গেছে)। Syndrome হিসাব:

```text
C1 = b1 xor b3 xor b5 xor b7 = 0 xor 1 xor 0 xor 1 = 0
C2 = b2 xor b3 xor b6 xor b7 = 1 xor 1 xor 0 xor 1 = 1
C4 = b4 xor b5 xor b6 xor b7 = 0 xor 0 xor 0 xor 1 = 1

Syndrome C4 C2 C1 = 110 = 6  -> flip bit 6 -> 0110011 (corrected)
```

Syndrome 000 মানে error নেই।

### What is Hamming distance?

দুইটি সমান length codeword-এর মধ্যে ভিন্ন bit-এর সংখ্যা (XOR করে 1 গোনা)। যেমন `10110` ও `11011` → distance 3।

| Minimum distance d_min | Detect | Correct |
|---|---|---|
| সূত্র | d_min − 1 bit | floor((d_min − 1) / 2) bit |
| d_min = 2 (single parity) | 1 | 0 |
| d_min = 3 (Hamming(7,4)) | 2 | 1 |
| d_min = 4 (extended Hamming, SECDED) | 3 | 1 |
| d_min = 5 | 4 | 2 |

- s-bit detect করতে d_min ≥ s + 1; t-bit correct করতে d_min ≥ 2t + 1।

**Exam trap:** Hamming(7,4) একই সাথে **2-bit detect অথবা 1-bit correct** করতে পারে, দুটো একসাথে নয়। 2-bit error-এ এটি ভুল bit "correct" করে ফেলে। Parity bit-এর position 1, 2, 4, 8; 3 বা 5-এ নয়।

## 31. How do flow control and ARQ protocols work?

**Flow control** sender-এর rate নিয়ন্ত্রণ করে; **ARQ (Automatic Repeat reQuest)** ACK, timeout ও retransmission দিয়ে lost/corrupted frame পুনরুদ্ধার করে। Data link-এ (HDLC, Wi-Fi) এবং transport-এ (TCP) একই ধারণা।

### How do Stop-and-Wait, Go-Back-N and Selective Repeat compare?

| বিষয় | Stop-and-Wait | Go-Back-N (GBN) | Selective Repeat (SR) |
|---|---|---|---|
| Sender window | 1 | N (≤ 2^m − 1) | N (≤ 2^(m−1)) |
| Receiver window | 1 | 1 | N (sender-এর সমান) |
| ACK | প্রতিটি frame-এ | **Cumulative** | **Individual** (per frame) |
| Out-of-order frame | — | Discard | Buffer |
| Frame lost হলে | Timeout-এ সেই frame আবার | Lost frame **ও তার পরের সব** frame আবার | শুধু **lost frame** আবার (NAK থাকলে দ্রুত) |
| Sequence number | 1 bit (0, 1) | m bit | m bit |
| Complexity / bandwidth | Simple, ধীর | Receiver simple, bandwidth নষ্ট | Receiver জটিল (buffer, sort), efficient |

Stop-and-Wait-এ ACK হারালে sender একই frame আবার পাঠায়; sequence number (0/1) দেখে receiver duplicate চিনে discard করে কিন্তু আবার ACK দেয়।

### Why are the window limits 2^m − 1 for GBN and 2^(m−1) for SR?

m = 2 ধরে (sequence 0–3):
- **GBN-এ W = 4 হলে:** sender 0,1,2,3 পাঠাল, receiver সব পেয়ে পরের expected = 0 করল কিন্তু সব ACK হারাল। Sender timeout-এ পুরোনো 0 আবার পাঠাল; receiver এটিকে **নতুন** frame 0 ভেবে নেয় → duplicate গ্রহণ। W = 3 হলে পুরোনো 0 আর নতুন expected 3 আলাদা, সমস্যা নেই।
- **SR-এ W = 3 হলে:** receiver window 0,1,2 গ্রহণ করে এগিয়ে 3,0,1 হয়। ACK হারালে retransmitted পুরোনো 0 নতুন window-এর মধ্যে পড়ে → ভুলভাবে গ্রহণ। Sender ও receiver window overlap না হতে **W ≤ 2^m / 2 = 2^(m−1)** দরকার।

**Exam trap:** m = 3 হলে GBN window = **7**, SR window = **4**। GBN-এর receiver window সবসময় 1। Stop-and-Wait = sender ও receiver window 1 সহ sliding window-এর বিশেষ রূপ।

### How is link efficiency calculated? (worked numerical)

```text
Tt (transmission delay) = frame size / bandwidth
Tp (propagation delay)  = distance / propagation speed
a = Tp / Tt

Stop-and-Wait efficiency  = 1 / (1 + 2a)
Sliding window efficiency = min(1, W / (1 + 2a))
Throughput = efficiency x bandwidth
```

উদাহরণ: bandwidth 1 Mbps, frame 1000 bit, Tp = 10 ms।

```text
Tt = 1000 / 10^6 = 1 ms
a  = 10 / 1 = 10
Stop-and-Wait : 1 / (1 + 20) = 1/21 = 4.76%  -> throughput ~ 47.6 kbps
GBN, m = 3, W = 7 : 7 / 21 = 33.3%
100% efficiency needs W >= 1 + 2a = 21
  -> GBN: 2^m - 1 >= 21 -> m = 5 (W up to 31)
```

**Exam trap:** Efficiency সূত্রে **2a** (round trip), শুধু a নয়। a বড় (দীর্ঘ link, satellite, high bandwidth) হলে Stop-and-Wait খুবই অদক্ষ। প্রয়োজনীয় sequence bit = ceil(log2(1 + 2a)) (GBN-এ window ≤ 2^m − 1 মিলিয়ে যাচাই করুন)।

## 32. What are the multiple access protocols, and how do ALOHA and CSMA work?

Multiple access protocol তিন শ্রেণির: **random access** (ALOHA, CSMA, CSMA/CD, CSMA/CA), **controlled access** (reservation, polling, token passing), **channelization** (FDMA, TDMA, CDMA)।

### Pure ALOHA vs Slotted ALOHA

G = প্রতি frame time-এ গড় attempted frame (offered load), S = throughput।

| বিষয় | Pure ALOHA | Slotted ALOHA |
|---|---|---|
| Transmit কখন | যেকোনো সময় | শুধু slot-এর শুরুতে |
| Vulnerable time | 2 × Tt | Tt |
| Throughput | S = G·e^(−2G) | S = G·e^(−G) |
| Max throughput | G = 0.5-এ **18.4%** (1/2e) | G = 1-এ **36.8%** (1/e) |
| Sync দরকার | না | হ্যাঁ (global clock) |

উদাহরণ: 200 kbps channel-এ max throughput: Pure = 0.184 × 200 ≈ 36.8 kbps; Slotted = 0.368 × 200 ≈ 73.6 kbps।

**Exam trap:** Pure-এর max **G = 0.5**-এ, Slotted-এর **G = 1**-এ। Slotted ALOHA vulnerable time অর্ধেক করে, তাই throughput দ্বিগুণ। ALOHA-র জন্ম University of Hawaii-তে (ALOHAnet)।

### What are the CSMA persistence methods?

CSMA (Carrier Sense Multiple Access) = "listen before talk"। তবু propagation delay-র কারণে collision সম্ভব।

| Method | Channel idle | Channel busy | Trade-off |
|---|---|---|---|
| **1-persistent** | সাথে সাথে পাঠায় (probability 1) | ক্রমাগত sense করে | Collision বেশি; classic Ethernet |
| **Non-persistent** | সাথে সাথে পাঠায় | Random সময় অপেক্ষা করে আবার sense | Collision কম, delay বেশি |
| **p-persistent** | Probability p-তে পাঠায়, 1 − p-তে পরের slot পর্যন্ত defer | পরের slot পর্যন্ত sense | Slotted channel; মাঝামাঝি |

**Exam trap:** "1-persistent" মানে idle পেলে probability **1** দিয়ে পাঠানো, "একবার sense করা" নয়।

### How do polling and token passing work?

- **Reservation:** প্রতি round-এ ছোট reservation slot-এ station আগে জানিয়ে রাখে কে পাঠাবে।
- **Polling:** একটি **primary** station secondary-গুলোকে একে একে poll (জিজ্ঞাসা) করে; select দিয়ে primary data পাঠায়। Collision নেই, কিন্তু primary fail করলে পুরো network বন্ধ (single point of failure) এবং polling overhead।
- **Token passing:** একটি বিশেষ frame **token** ring-এ ঘোরে; যে station-এর কাছে token, শুধু সে transmit করে। Token Ring (IEEE 802.5), FDDI, Token Bus (802.4)। Token হারানো বা duplicate token সামলাতে monitor station লাগে।

**Exam trap:** Token Ring = **802.5**, Token Bus = **802.4**, Ethernet = **802.3**, Wi-Fi = **802.11**। Controlled access-এ collision হয় না।

### FDMA vs TDMA vs CDMA

| বিষয় | FDMA | TDMA | CDMA |
|---|---|---|---|
| ভাগ হয় | Frequency band | Time slot | Code (orthogonal chip sequence) |
| সবাই একই সময়ে? | হ্যাঁ, ভিন্ন band-এ | না, পালাক্রমে | হ্যাঁ, একই band-এ |
| Guard | Guard band | Guard time, sync দরকার | Code orthogonality, power control |
| উদাহরণ | 1G (AMPS), radio | 2G GSM (FDMA + TDMA) | IS-95, 3G (WCDMA) |

CDMA-তে প্রতিটি station-এর chip sequence অন্যগুলোর সাথে orthogonal (inner product 0); receiver কাঙ্ক্ষিত code দিয়ে গুণ করে নিজের data আলাদা করে।

**Exam trap:** GSM শুধু TDMA নয়, **FDMA + TDMA** দুটো একসাথে। CDMA-তে সব user একই সময়ে একই frequency ব্যবহার করে।

## 33. How does CSMA/CD work, and why is Ethernet's minimum frame 64 bytes?

CSMA/CD (Collision Detection) wired, half-duplex shared Ethernet-এ (hub/bus) ব্যবহৃত। Station transmit করার সময় line monitor করে; collision ধরলে থেমে যায়।

```mermaid
flowchart TD
    A[Frame ready] --> B{Channel idle?}
    B -- No --> B
    B -- Yes --> C[Transmit and monitor]
    C --> D{Collision?}
    D -- No --> E[Success]
    D -- Yes --> F[Send 32-bit jam signal]
    F --> G[Attempt k = k + 1]
    G --> H{k > 15?}
    H -- Yes --> I[Abort frame]
    H -- No --> J[Wait K x slot time<br/>K random in 0 to 2^min k,10 - 1]
    J --> B
```

### What is the minimum frame size and why?

Sender-কে নিজের frame পাঠানো **শেষ হওয়ার আগেই** collision জানতে হবে। সবচেয়ে খারাপ ক্ষেত্রে collision signal ফিরে আসতে লাগে 2 × Tp। তাই:

```text
Tt >= 2 x Tp
Minimum frame size = 2 x Tp x bandwidth
```

Classic 10 Mbps Ethernet: max network span (repeaters সহ ~2500 m) ধরে round-trip **slot time = 51.2 µs** (Tp ≈ 25.6 µs):

```text
Lmin = 2 x 25.6 µs x 10 Mbps = 512 bits = 64 bytes
```

তাই Ethernet frame (dest MAC থেকে FCS পর্যন্ত) কমপক্ষে **64 byte**; payload 46 byte-এর কম হলে padding।

আরেকটি উদাহরণ: 1 Gbps, 1 km cable, speed 2 × 10^8 m/s:

```text
Tp = 1000 / (2 x 10^8) = 5 µs
Lmin = 2 x 5 µs x 10^9 = 10000 bits = 1250 bytes
```

Gigabit half-duplex এজন্য **carrier extension** (slot 512 byte) ব্যবহার করত; বাস্তবে full-duplex switched Ethernet-এ collision নেই, তাই CSMA/CD কার্যত অপ্রয়োজনীয়।

### What are binary exponential backoff and the jam signal?

- **Jam signal:** collision ধরলে station **32-bit** jam পাঠায় যাতে সব station collision নিশ্চিতভাবে টের পায়।
- **Binary exponential backoff:** n-তম collision-এর পর 0 থেকে 2^k − 1 (k = min(n, 10)) এর মধ্যে random K বেছে K × slot time (10 Mbps-এ 51.2 µs) অপেক্ষা। **16 বার** চেষ্টা ব্যর্থ হলে frame abort।
- Bandwidth দ্বিগুণ হলে (দূরত্ব একই থাকলে) min frame দ্বিগুণ লাগে; frame size একই রাখলে max distance অর্ধেক হয়।

**Exam trap:** Backoff range 10-এর পর আর বাড়ে না (max 0–1023), কিন্তু attempt চলে 16 পর্যন্ত। CSMA/CD **wireless-এ চলে না** (sender transmit করতে করতে নিজের signal-এর নিচে collision শুনতে পারে না, hidden terminal), সেখানে CSMA/CA।

### What is CSMA/CA?

Collision **Avoidance**: Wi-Fi (802.11)-তে ব্যবহৃত। Idle পেলে IFS (DIFS) অপেক্ষা, তারপর random backoff (contention window), receiver **ACK** পাঠায়; optional **RTS/CTS** hidden terminal সমস্যা কমায়। (বিস্তারিত: Wireless & Mobile chapter)

**Exam trap:** CD = detect **after** collision (wired), CA = avoid **before** collision (wireless)।

## 34. What is the Ethernet frame format?

### What fields does an IEEE 802.3 / Ethernet II frame have?

| Field | Size (byte) | কাজ |
|---|---|---|
| Preamble | 7 | `10101010` pattern, receiver clock sync |
| SFD (Start Frame Delimiter) | 1 | `10101011`, frame শুরু |
| Destination MAC | 6 | Receiver-এর address (আগে আসে, যাতে switch দ্রুত forward করতে পারে) |
| Source MAC | 6 | Sender-এর address |
| Type / Length | 2 | ≥ 0x0600 (1536) হলে EtherType, ≤ 1500 হলে length |
| Payload (data + pad) | 46–1500 | Upper-layer packet; 46-এর কম হলে padding |
| FCS | 4 | CRC-32 |

```text
Min frame = 6 + 6 + 2 + 46 + 4   = 64 bytes
Max frame = 6 + 6 + 2 + 1500 + 4 = 1518 bytes
With 802.1Q VLAN tag (+4)        = 1522 bytes
On the wire also add preamble+SFD (8) and inter-frame gap (12 byte times)
```

- **MTU = 1500 byte** (payload); jumbo frame (vendor-specific, সাধারণত ~9000 byte) standard নয়।
- Common EtherType: 0x0800 = IPv4, 0x0806 = ARP, 0x86DD = IPv6, 0x8100 = 802.1Q VLAN tag।

**Exam trap:** Preamble ও SFD সাধারণত frame size-এর হিসাবে **ধরা হয় না**; 64/1518 হিসাব destination MAC থেকে FCS পর্যন্ত। MTU 1500 মানে payload, frame নয়।

### What is the difference between Ethernet II and IEEE 802.3?

| বিষয় | Ethernet II (DIX) | IEEE 802.3 (with 802.2 LLC) |
|---|---|---|
| 2-byte field | **Type** (EtherType) | **Length** |
| Upper protocol চেনা | EtherType দিয়ে সরাসরি | LLC (DSAP/SSAP) বা SNAP header দিয়ে |
| ব্যবহার | IP traffic-এর প্রায় সবই | STP BPDU, কিছু legacy protocol |

**Exam trap:** আজকের IP traffic প্রায় সবটাই **Ethernet II** frame; value ≥ 1536 দেখে বোঝা যায় এটি Type field।

## 35. What is a MAC address?

MAC (physical/hardware) address = **48 bit** (6 byte), সাধারণত hex-এ লেখা: `00:1A:2B:3C:4D:5E` বা `001A.2B3C.4D5E` (Cisco)। NIC-এ manufacturer burn-in করে (BIA), যদিও software-এ পরিবর্তন (spoof/randomize) করা যায়।

### What is the structure of a MAC address?

- প্রথম 24 bit = **OUI** (Organizationally Unique Identifier), IEEE vendor-কে দেয়।
- শেষ 24 bit = vendor-assigned NIC-specific অংশ।
- প্রথম byte-এর **least significant bit = I/G bit**: 0 = individual (unicast), 1 = group (multicast/broadcast)।
- প্রথম byte-এর **দ্বিতীয় LSB = U/L bit**: 0 = universally administered (OUI-ভিত্তিক), 1 = locally administered।

| Type | উদাহরণ | চেনার উপায় |
|---|---|---|
| Unicast | `00:1A:2B:3C:4D:5E` | প্রথম byte even (I/G = 0) |
| Multicast | `01:00:5E:xx:xx:xx` (IPv4 multicast), `33:33:xx:xx:xx:xx` (IPv6) | প্রথম byte odd (I/G = 1) |
| Broadcast | `FF:FF:FF:FF:FF:FF` | সব 48 bit = 1 |

**Exam trap:** MAC address কয় bit: **48** (IPv4 32, IPv6 128)। প্রথম byte odd হলে multicast। Broadcast frame router পার হয় না।

### MAC address vs IP address

| বিষয় | MAC address | IP address |
|---|---|---|
| Layer | 2 (Data Link) | 3 (Network) |
| Size | 48 bit | 32 bit (IPv4) / 128 bit (IPv6) |
| প্রকৃতি | Flat, physical, NIC-এ burn-in | Hierarchical, logical, configure/DHCP |
| Scope | Local link (hop-to-hop) | End-to-end (internet-wide) |
| প্রতি hop-এ বদলায়? | **হ্যাঁ**, প্রতিটি router নতুন L2 header দেয় | না (NAT ছাড়া) |
| Device | Switch ব্যবহার করে | Router ব্যবহার করে |

**Exam trap:** Packet routing-এর সময় source/destination **MAC প্রতি hop-এ বদলায়**, IP বদলায় না।

## 36. How does ARP work?

ARP (Address Resolution Protocol, RFC 826) একই LAN-এ জানা **IPv4 address থেকে MAC address** বের করে। EtherType 0x0806; ARP message সরাসরি Ethernet frame-এ যায় (IP-এর ভেতরে নয়)।

```mermaid
sequenceDiagram
    participant A as Host A 10.0.0.5
    participant S as Switch
    participant B as Host B 10.0.0.9
    A->>A: Check ARP cache (miss)
    A->>S: ARP Request (broadcast FF:FF:FF:FF:FF:FF)<br/>Who has 10.0.0.9? Tell 10.0.0.5
    S->>B: Flooded to all ports
    B->>B: Learns A's IP-MAC mapping
    B->>A: ARP Reply (unicast)<br/>10.0.0.9 is at BB:BB:..
    A->>A: Store in ARP cache, send frame
```

### How do the ARP request, reply and cache work?

- **Request = broadcast**, **Reply = unicast**।
- **ARP cache:** IP-MAC mapping সাময়িকভাবে রাখা হয় (timeout OS-ভেদে সাধারণত কয়েক মিনিট বা কম)। দেখতে: `arp -a` (Windows/Linux), `ip neigh` (Linux)।
- Destination অন্য subnet-এ হলে host **default gateway-এর MAC** resolve করে, remote host-এর নয়।
- Static ARP entry manually বসানো যায়; spoofing ঠেকায় কিন্তু manage করা কঠিন।

**Exam trap:** ARP-এর কাজ IP → MAC; RARP-এর কাজ MAC → IP। Remote host-এর জন্য ARP হয় gateway-এর জন্য।

### What are Gratuitous ARP, Proxy ARP, RARP and InARP?

| Variant | কাজ |
|---|---|
| **Gratuitous ARP** | Host নিজের IP-র জন্য নিজেই ARP পাঠায় (অনুরোধ ছাড়া): duplicate IP detect, IP/MAC পরিবর্তনের পর অন্যদের cache update, failover (VRRP/HSRP)-এ নতুন MAC ঘোষণা |
| **Proxy ARP** | Router অন্য subnet-এর host-এর হয়ে নিজের MAC দিয়ে reply দেয়; gateway ছাড়া configured host-কে সাহায্য করে |
| **RARP** | MAC → IP; diskless workstation boot-এ। RARP server একই LAN-এ লাগত, শুধু IP দিত (mask/gateway দিত না), তাই প্রথমে **BOOTP** এবং পরে **DHCP** একে প্রতিস্থাপন করে |
| **InARP** (Inverse ARP) | Frame Relay/ATM-এ জানা DLCI/VC থেকে remote-এর IP বের করা |

**Exam trap:** RARP obsolete; DHCP routable relay, subnet mask, gateway, DNS সবই দেয়। Gratuitous ARP-এর reply আশা করা হয় না।

### What is ARP spoofing?

ARP-এ কোনো authentication নেই, তাই attacker ভুয়া ARP reply পাঠিয়ে victim-এর cache-এ gateway-এর IP-র সাথে নিজের MAC বসিয়ে দেয় (**ARP poisoning**)। ফলে traffic attacker দিয়ে যায়: **man-in-the-middle**, sniffing, session hijack বা DoS। প্রতিরোধ: Dynamic ARP Inspection (DAI, DHCP snooping binding table-ভিত্তিক), static ARP entry, port security। (বিস্তারিত: Network Security chapter)

### What does IPv6 use instead of ARP?

IPv6-এ ARP নেই; **NDP** (Neighbor Discovery Protocol, ICMPv6-ভিত্তিক) Neighbor Solicitation/Advertisement দিয়ে একই কাজ করে, broadcast-এর বদলে multicast ব্যবহার করে।

**Exam trap:** IPv6-এ broadcast address-ই নেই; তাই ARP-ও নেই।

## 37. How does a Layer 2 switch forward frames, and why is STP needed?

### How do MAC learning, forwarding, flooding and filtering work?

Switch প্রতিটি frame-এর জন্য:
1. **Learning:** incoming frame-এর **source MAC** ও incoming port MAC table-এ লেখে (aging time সাধারণত 300 s)।
2. **Destination MAC** table-এ খোঁজে:
   - পাওয়া গেলে ও অন্য port-এ → সেই port-এ **forward**।
   - পাওয়া গেলে কিন্তু একই incoming port-এ → **filter** (drop)।
   - না পাওয়া গেলে (unknown unicast), broadcast বা (সাধারণত) multicast → incoming port বাদে সব port-এ **flood**।

- MAC table রাখা হয় **CAM** (Content Addressable Memory)-এ, যা content দিয়ে এক cycle-এ lookup করে। (L3 switch ACL/QoS-এর জন্য TCAM ব্যবহার করে।)
- **MAC flooding attack:** ভুয়া source MAC দিয়ে CAM table ভরে দিলে switch hub-এর মতো সব flood করে; প্রতিরোধ: port security।
- Switch-এর প্রতিটি port একটি আলাদা **collision domain**, কিন্তু সব port একই **broadcast domain** (VLAN না থাকলে)।

**Exam trap:** Switch **source** MAC থেকে শেখে, destination MAC থেকে forward সিদ্ধান্ত নেয়। Unknown unicast flood হয়, drop হয় না।

### Why do loops cause broadcast storms?

Redundancy-র জন্য switch-গুলো loop-এ যুক্ত থাকলে broadcast frame অবিরাম ঘোরে (Ethernet header-এ IP-র মতো **TTL নেই**)। ফলে:
- **Broadcast storm:** bandwidth ও CPU শেষ।
- **MAC table instability:** একই MAC ভিন্ন port-এ বারবার শেখা (MAC flapping)।
- **Duplicate frame** delivery।

### How does STP (802.1D) build a loop-free tree?

STP (Spanning Tree Protocol, IEEE 802.1D) কিছু port **block** করে logical loop-free tree বানায়; link fail হলে blocked port খুলে দেয়। Switch-গুলো **BPDU** (Bridge Protocol Data Unit) বিনিময় করে (default প্রতি 2 s hello)।

1. **Root bridge election:** সবচেয়ে **কম Bridge ID** জয়ী। Bridge ID = priority (default **32768**, 4096-এর গুণিতকে বদলানো যায়) + MAC address। Priority সমান হলে কম MAC জেতে।
2. **Root port** (প্রতিটি non-root switch-এ একটি): root পর্যন্ত সর্বনিম্ন path cost (1 Gbps = 4, 100 Mbps = 19, 10 Mbps = 100, 802.1D-1998 short cost)।
3. **Designated port** (প্রতিটি segment-এ একটি): সেই segment থেকে root-এ যাওয়ার সর্বোত্তম port। Root bridge-এর সব port designated।
4. বাকি port **blocking** (non-designated)।

| 802.1D port state | BPDU শোনে | MAC শেখে | Data forward |
|---|---|---|---|
| Blocking | হ্যাঁ | না | না |
| Listening (15 s) | হ্যাঁ | না | না |
| Learning (15 s) | হ্যাঁ | হ্যাঁ | না |
| Forwarding | হ্যাঁ | হ্যাঁ | হ্যাঁ |
| Disabled | না | না | না |

Timer: hello 2 s, forward delay 15 s, max age 20 s → convergence প্রায় **30–50 s**।

### What does RSTP (802.1w) improve?

- Convergence কয়েক second বা তার কম (proposal/agreement handshake)।
- Port state মাত্র তিনটি: **discarding, learning, forwarding**।
- নতুন port role: **alternate** (root port-এর backup) ও **backup** (designated-এর backup); edge port (PortFast-এর মতো) সরাসরি forwarding।
- অন্যান্য: PVST+ (Cisco, per-VLAN), MSTP (802.1s, একাধিক VLAN এক instance-এ)।

**Exam trap:** Root bridge হয় **সর্বনিম্ন** Bridge ID (সর্বোচ্চ নয়)। Default priority 32768। RSTP = **802.1w**, STP = **802.1D**, MSTP = **802.1s**, VLAN tagging = **802.1Q**।

## 38. What is a VLAN and how does 802.1Q tagging work?

VLAN (Virtual LAN) একটি physical switch infrastructure-কে একাধিক logical **broadcast domain**-এ ভাগ করে।

### Why use VLANs?

- Broadcast domain ছোট হয় → broadcast traffic কমে, performance বাড়ে।
- Security: ভিন্ন department (Finance, HR) আলাদা; VLAN-এর মধ্যে যোগাযোগ শুধু router/L3 switch দিয়ে, যেখানে ACL বসানো যায়।
- Flexibility: physical location নির্বিশেষে logical grouping; voice VLAN আলাদা করে QoS।

### What is the difference between access and trunk ports?

| বিষয় | Access port | Trunk port |
|---|---|---|
| VLAN সংখ্যা | একটি VLAN | একাধিক VLAN |
| Tag | Untagged frame | 802.1Q tagged (native VLAN ছাড়া) |
| সংযোগ | End device (PC, printer) | Switch-switch, switch-router, server (virtualization) |

### What does the 802.1Q tag contain?

Source MAC ও Type field-এর মাঝখানে **4-byte** tag বসে, তাই FCS আবার হিসাব হয়।

| Field | Bits | কাজ |
|---|---|---|
| TPID | 16 | 0x8100, tagged frame চিহ্নিত করে |
| PCP (Priority) | 3 | 802.1p CoS, 0–7 |
| DEI (আগে CFI) | 1 | Drop eligible |
| VID (VLAN ID) | 12 | 0–4095 |

```text
2^12 = 4096 IDs; 0 and 4095 reserved -> 4094 usable (1-4094)
VLAN 1 = default VLAN; 1002-1005 reserved on many Cisco switches
Extended range 1006-4094
```

- পুরোনো Cisco-proprietary trunking: **ISL** (পুরো frame encapsulate করে); এখন 802.1Q standard।
- **Native VLAN:** trunk-এ native VLAN-এর frame **untagged** যায় (default VLAN 1)। দুই প্রান্তে native VLAN mismatch হলে traffic ভুল VLAN-এ ঢোকে। Security best practice: native VLAN অব্যবহৃত VLAN-এ সরানো (VLAN hopping/double-tagging attack ঠেকাতে)।

**Exam trap:** 802.1Q tag **4 byte**, VLAN ID **12 bit**, usable VLAN **4094** (4096 নয়)। Tag যোগ হলে max frame 1518 → 1522।

### How does inter-VLAN routing work?

ভিন্ন VLAN = ভিন্ন subnet; যোগাযোগে Layer 3 device লাগে।
- **Router-on-a-stick:** router-এর একটি physical interface switch-এর trunk port-এ; প্রতিটি VLAN-এর জন্য একটি **sub-interface** (যেমন `Gi0/0.10` with `encapsulation dot1Q 10`), প্রতিটি সেই VLAN-এর gateway। সস্তা কিন্তু একটি link bottleneck।
- **Layer 3 switch:** প্রতিটি VLAN-এর জন্য **SVI** (Switched Virtual Interface, যেমন `interface vlan 10`) gateway হিসেবে; hardware-এ wire-speed routing। Enterprise-এ সবচেয়ে প্রচলিত।
- পুরোনো পদ্ধতি: প্রতিটি VLAN-এর জন্য router-এ আলাদা physical interface (scale করে না)।

**Exam trap:** একই VLAN-এর host-রা switch দিয়েই যোগাযোগ করে; ভিন্ন VLAN হলে L3 device বাধ্যতামূলক, যদিও সব একই physical switch-এ থাকে।

## 39. What are the main WAN data link protocols?

### How does PPP work?

PPP (Point-to-Point Protocol) serial link, DSL (PPPoE), dial-up-এ ব্যবহৃত byte-oriented protocol (HDLC-like framing, flag 0x7E)। তিন অংশ:
- **LCP** (Link Control Protocol): link establish, configure (MRU, authentication protocol, compression), test ও terminate।
- **Authentication** (optional): PAP বা CHAP।
- **NCP** (Network Control Protocol): প্রতিটি network-layer protocol-এর জন্য আলাদা, যেমন **IPCP** (IPv4 address assign), IPV6CP।

Phase: Dead → Establish (LCP) → Authenticate → Network (NCP) → Open → Terminate।

| বিষয় | PAP | CHAP |
|---|---|---|
| Handshake | 2-way | 3-way (challenge → response → success/failure) |
| Password | **Clear text**-এ যায় | যায় না; challenge + secret-এর hash (MD5) পাঠানো হয় |
| Re-authentication | শুধু শুরুতে | Session চলাকালীন periodically |
| কে নিয়ন্ত্রণ করে | Client (remote) | Server (authenticator) challenge দেয় |
| Replay attack | ঝুঁকিপূর্ণ | প্রতিরোধী (random challenge) |

**Exam trap:** PAP = plain text, **2-way**; CHAP = hash, **3-way**। IP address negotiate করে **NCP (IPCP)**, LCP নয়।

### What is HDLC?

HDLC (High-level Data Link Control, ISO) bit-oriented synchronous protocol; flag `01111110` ও **bit stuffing** ব্যবহার করে।
- Frame: Flag | Address | Control | Information | FCS (CRC-16/32) | Flag।
- Frame type: **I-frame** (information, user data + piggybacked ACK), **S-frame** (supervisory: RR, RNR, REJ, SREJ – flow ও error control), **U-frame** (unnumbered: link management)।
- Mode: NRM (Normal Response, primary-secondary), ABM (Asynchronous Balanced, peer-to-peer, সবচেয়ে প্রচলিত)।
- Cisco router-এর serial interface-এ default encapsulation হলো **Cisco HDLC** (proprietary, type field যোগ করা), তাই multi-vendor link-এ PPP ব্যবহার হয়।

**Exam trap:** Standard HDLC-তে protocol type field নেই, তাই multi-protocol support-এর জন্য Cisco নিজস্ব version বানিয়েছে। HDLC = bit stuffing, PPP = byte stuffing।

### What are Frame Relay and ATM (MCQ facts)?

| বিষয় | Frame Relay | ATM |
|---|---|---|
| Unit | Variable-length frame | Fixed **53-byte cell** (5 header + 48 payload) |
| Circuit ID | **DLCI** | **VPI/VCI** |
| Switching | Packet switching, virtual circuit (PVC/SVC) | Cell switching, virtual circuit |
| Error control | Network-এ শুধু detect, recovery end device-এ | Header-এ HEC |
| Congestion | FECN, BECN, DE bit; CIR | QoS class (CBR, VBR, ABR, UBR) |
| বর্তমান | MPLS ও Metro Ethernet দিয়ে প্রতিস্থাপিত | Legacy; কিছু DSL/SONET backbone-এ |

**Exam trap:** ATM cell **53 byte**, payload **48 byte**, header **5 byte**। X.25 → Frame Relay → MPLS, এই ক্রমে বিবর্তন; Frame Relay-এ hop-by-hop error correction নেই (X.25-এ ছিল)।
