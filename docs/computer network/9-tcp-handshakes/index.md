---
sidebar_position: 1
title: 'TCP Handshakes'
---

## 77. What is a 3-way handshake in TCP?

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: SYN, seq=x
    S-->>C: SYN-ACK, seq=y, ack=x+1
    C->>S: ACK, ack=y+1
    Note over C,S: Connection established
    C->>S: Application data
```

**3-Way Handshake** হলো TCP প্রোটোকলে এমন একটি প্রক্রিয়া, যার মাধ্যমে ক্লায়েন্ট এবং সার্ভার একে অপরের সাথে ডেটা আদান-প্রদানের আগে একটি লজিক্যাল কানেকশন তৈরি করে।
- ডেটা ট্রান্সফার শুরু করার আগে ক্লায়েন্ট এবং সার্ভারকে অবশ্যই কিছু নিয়ম (যেমন ইনিশিয়াল সিকোয়েন্স নাম্বার, উইন্ডো সাইজ) বিনিময় করতে হয়, আর এ কাজগুলো এই হ্যান্ডশেকের মাধ্যমে করা হয়।

### Why does TCP need exactly 3 steps (not 2 or 4) to establish a connection?

TCP একটি বাই-ডিরেকশনাল (Bidirectional) বা দ্বিমুখী কানেকশন। অর্থাৎ ক্লায়েন্ট টু সার্ভার একটি দিক এবং সার্ভার টু ক্লায়েন্ট আরেকটি দিক।
- **2টি স্টেপ কেন নয়?** 2 স্টেপে ক্লায়েন্ট শুধু বলতে পারে "আমি রেডি (SYN)" এবং সার্ভার বলতে পারে "আমিও রেডি (SYN-ACK)"। কিন্তু ক্লায়েন্ট যে সার্ভারের মেসেজটি পেয়েছে এবং ডেটা পাঠাতে প্রস্তুত, তা সার্ভারের কনফার্ম হওয়া দরকার। তাছাড়া network-এ আটকে থাকা পুরোনো (delayed duplicate) SYN এলে 2-way-এ server ভুল connection খুলে ফেলত; 3rd step-এ client এমন পুরোনো SYN-এর SYN-ACK পেলে RST দিয়ে বাতিল করে (RFC 793/9293-এর মূল যুক্তি)।
- **4টি স্টেপ কেন নয়?** সার্ভার চাইলে তার ডাবল কনফার্মেশন দুটি আলাদা মেসেজে (ACK একটিতে, নিজের SYN আরেকটিতে) পাঠাতে পারতো। কিন্তু পারফরম্যান্স বাড়ানোর জন্য TCP এই দুটি মেসেজকে একসাথে জোড়া দিয়ে একটি প্যাকেট বানিয়ে দেয় (`SYN-ACK`), ফলে স্টেপ 4 থেকে কমে 3-এ নেমে আসে।

### What is a SYN flood attack and how is it mitigated?

```text
Client          Server
  │──── SYN ────▶│  "connection করতে চাই"
  │◀── SYN-ACK ──│  "ঠিক আছে, ready"
  │──── ACK ────▶│  "connected!"
```

Server প্রতিটা **half-open connection** এর জন্য memory তে state রাখে — ACK আসার অপেক্ষায়।

#### SYN Flood Attack কী?

Attacker **হাজার হাজার SYN packet** পাঠায়, কিন্তু কখনো ACK পাঠায় না।

```text
Attacker        Server
  │──── SYN ────▶│  Server memory তে entry!
  │──── SYN ────▶│  আরেকটা entry!
  │──── SYN ────▶│  আরেকটা!
  │──── SYN ────▶│  আরেকটা!
  │   (no ACK)   │
                 │
            ┌────┴────┐
            │ backlog │
            │ queue   │
            │ FULL!   │
            └────┬────┘
                 │
Real Client ──── SYN ────▶ ❌ REJECTED!
              "Sorry, no room!"
```

Server এর **SYN backlog queue** ভরে যায় → legitimate user connect করতে পারে না → **DoS (Denial of Service)!**

#### Attack আরো Dangerous কেন? — Spoofed IPs

```text
Attacker সব SYN এ fake source IP দেয়:

SYN (from 1.2.3.4)   ─▶ Server
SYN (from 5.6.7.8)   ─▶ Server
SYN (from 9.10.11.12)─▶ Server
     ↑
  সব fake! Attacker এর real IP লুকানো।

Server SYN-ACK পাঠায় fake IPs এ →
কেউ ACK দেয় না →
Queue ভরতেই থাকে!
```

#### Server এ কী হয়?

```text
Normal state:
┌─────────────────────────┐
│ SYN Queue               │
│ [conn1][conn2][    ][ ] │  ← খালি জায়গা আছে
└─────────────────────────┘

During SYN Flood:
┌─────────────────────────┐
│ SYN Queue               │
│[syn][syn][syn][syn][syn]│  ← FULL!
│[syn][syn][syn][syn][syn]│
└─────────────────────────┘
         ↓
New connection? ❌ DROP!
CPU usage?      📈 HIGH!
Memory?         📈 EXHAUSTED!
```

#### Mitigation Techniques

#### 1. SYN Cookies — সবচেয়ে Effective!

Server **queue তে কিছু রাখে না** — বরং একটা cryptographic cookie পাঠায়।

```text
Normal Handshake:
Client ──SYN──▶ Server stores state in queue
Client ◀─SYN-ACK── Server

SYN Cookie:
Client ──SYN──▶ Server calculates cookie
                (hash of IP, port, timestamp, secret)
Client ◀─SYN-ACK (cookie as ISN/SEQ number)──

Real client:
Client ──ACK (cookie+1)──▶ Server verifies cookie ✅
                            এখন connection open করো

Fake client:
No ACK ever comes → Server lost nothing! ✅
```

```text
Cookie = Hash(
  src_ip + src_port +
  dst_ip + dst_port +
  timestamp +
  server_secret
)
```

Queue তে কিছু নেই → flood করলেও memory নষ্ট হয় না!

Trade-off: cookie-তে শুধু কয়েকটি MSS মান encode করা যায়; window scale ও SACK option হারায়, যদি না TCP Timestamps-এ সেগুলো encode করা হয়।

---

#### 2. SYN Timeout কমানো

Half-open connection বেশিক্ষণ রাখবো না:

```text
Linux default: tcp_synack_retries = 5
  → SYN-ACK retry 1+2+4+8+16+32 s ≈ 63 seconds  ← অনেক বেশি!
Tuned: sysctl -w net.ipv4.tcp_synack_retries=2
  → প্রায় 1+2+4 = 7 seconds  ← দ্রুত সরিয়ে দাও
(সরাসরি "seconds" দেওয়ার কোনো setting নেই — retry সংখ্যা কমাতে হয়)

Queue faster এ clear হয়
Attack এর impact কমে
```

---

#### 3. SYN Queue Size বাড়ানো

```bash
# Linux এ
sysctl -w net.ipv4.tcp_max_syn_backlog=65536
# Default 1024 → 65536 করলে বেশি connection ধরতে পারে
```

Temporary fix — flood বড় হলে এটাও শেষ হবে।

---

#### 4. Rate Limiting

একটা IP থেকে নির্দিষ্ট সময়ে কতটা SYN আসতে পারবে তা limit করুন:

```text
Rule: একটা IP থেকে max 10 SYN/second

iptables example (per source IP — hashlimit):
iptables -A INPUT -p tcp --syn \
  -m hashlimit --hashlimit-name synlimit \
  --hashlimit-mode srcip \
  --hashlimit-upto 10/sec --hashlimit-burst 20 \
  -j ACCEPT
iptables -A INPUT -p tcp --syn -j DROP

বাকি সব DROP! 🚫
(শুধু "-m limit" দিলে limit সব IP মিলিয়ে একটাই — per-IP নয়)
```

**Exam trap:** Server SYN পেয়েই half-open (SYN_RCVD) state রাখে — 3-way handshake SYN flood ঠেকায় না। 3 step-এর মূল কারণ উভয় ISN sync ও পুরোনো duplicate SYN থেকে ভুল connection প্রতিরোধ।

---

## 78. What are the three phases of the 3-way handshake (SYN, SYN-ACK, ACK)?

TCP এর হ্যান্ডশেকের 3টি ধাপ হলো:
1. **SYN (Synchronize):** ক্লায়েন্ট সার্ভারকে একটি প্যাকেট পাঠায়, যার হেডারে SYN ফ্ল্যাগটি On থাকে এবং একটি র‍্যান্ডম ইনিশিয়াল সিকোয়েন্স নাম্বার (ISN) পাঠানো হয়। ক্লায়েন্ট জিজ্ঞেস করে, "সার্ভার, আমি কি কানেকশন শুরু করতে পারি?"
2. **SYN-ACK (Synchronize-Acknowledgment):** সার্ভার রিকোয়েস্ট পেয়ে রাজি হলে উত্তরে একটি প্যাকেট পাঠায়। এতে ACK ফ্ল্যাগ On থেকে বলে "হ্যাঁ, আপনি পারেন" এবং SYN ফ্ল্যাগ On থেকে সার্ভার তার নিজস্ব ISN পাঠায়।
3. **ACK (Acknowledgment):** সবশেষে ক্লায়েন্ট সার্ভারের SYN এর বিপরীতে একটি কনফার্মেশন বা ACK পাঠায়। এটি হওয়ার পর ডেটা ট্রান্সফার শুরু হয়।

### What information is exchanged during the SYN and SYN-ACK steps?

#### TCP Header — আগে চিনে নিই

```text
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
┌─────────────────────────┬─────────────────────────────────────┐
│      Source Port        │         Destination Port            │
├─────────────────────────┴─────────────────────────────────────┤
│                    Sequence Number                            │
├───────────────────────────────────────────────────────────────┤
│                 Acknowledgment Number                         │
├──────────┬─────────────┬──────────────────────────────────────┤
│ Data     │   Flags     │           Window Size                │
│ Offset   │SYN ACK RST..│                                      │
├──────────┴─────────────┼──────────────────────────────────────┤
│         Checksum       │         Urgent Pointer               │
├────────────────────────┴──────────────────────────────────────┤
│                    Options (variable)                         │
└───────────────────────────────────────────────────────────────┘
```

---

#### TCP header fields (table)

| Field | Size | কাজ |
|---|---|---|
| Source Port / Destination Port | 16 + 16 bit | Process identify |
| Sequence Number | 32 bit | Segment-এর প্রথম data byte-এর number (SYN থাকলে ISN) |
| Acknowledgment Number | 32 bit | পরবর্তী যে byte আশা করছে (ACK = 1 হলে valid) |
| Data Offset (HLEN) | 4 bit | Header length, 32-bit word এককে → মান × 4 = bytes (5 → 20 B, 15 → 60 B) |
| Reserved | 4 bit | 0 |
| Flags | 8 bit | CWR, ECE, URG, ACK, PSH, RST, SYN, FIN |
| Window | 16 bit | Receive window (scaling ছাড়া max 65,535 bytes) |
| Checksum | 16 bit | Pseudo-header + header + data; TCP-তে mandatory |
| Urgent Pointer | 16 bit | URG = 1 হলে urgent data-র শেষ |
| Options | 0–40 bytes | MSS, Window Scale, SACK-permitted, SACK, Timestamps |

- **ECE / CWR:** ECN (Explicit Congestion Notification) — router congestion mark করলে receiver ECE echo করে; sender window কমিয়ে CWR দেয়।
- **RST** = connection তৎক্ষণাৎ abort/reject; **PSH** = receiver যেন buffer না করে app-কে দ্রুত দেয়।

**Exam trap:** Data Offset 4 bit, একক 4 bytes → header min 5 × 4 = 20, max 15 × 4 = 60 bytes; options max 40 bytes।

#### Step 1 — SYN Packet (Client → Server)

```text
Client বলছে: "আমি connect করতে চাই!"
```

#### SYN Packet এ কী থাকে

```text
┌────────────────────────────────────────────────┐
│              SYN PACKET                        │
├────────────────────┬───────────────────────────┤
│ Source Port        │  54321 (random ephemeral) │
│ Destination Port   │  443 (HTTPS) / 80 (HTTP)  │
│ Sequence Number    │  ISN = 2917438642 (random)│
│ ACK Number         │  0 (এখনো কিছু পাইনি)     │
│ Flags              │  SYN = 1, ACK = 0         │
│ Window Size        │  65535 bytes              │
│ Options            │  MSS, SACK, Timestamps..  │
└────────────────────┴───────────────────────────┘
```

#### প্রতিটা Field কী বলছে

Sequence Number (ISN — Initial Sequence Number)

```text
ISN = 2917438642  ← randomly generated

কেন random?
→ Security! Predictable হলে attacker
  fake packet inject করতে পারত।

এই number দিয়ে client বলছে:
"আমার data এই number থেকে শুরু হবে"
```

Window Size

```text
Window Size = 65535 bytes

মানে: "আমি একসাথে 65535 bytes নিতে পারব
       ACK দেওয়ার আগেই!"

এটা দিয়ে flow control হয়।
```

Options — সবচেয়ে Important অংশ!

```text
Option 1: MSS (Maximum Segment Size)
─────────────────────────────────────
MSS = 1460 bytes

মানে: "আমাকে এর চেয়ে বড় segment
       পাঠাইও না!"

কোথা থেকে আসে?
MTU (1500) - IP header (20) - TCP header (20) = 1460

Option 2: SACK Permitted
─────────────────────────────────────
"আমি Selective ACK support করি —
 শুধু missing packet চাইতে পারব!"

Option 3: Window Scale
─────────────────────────────────────
Window Scale = 7 (shift factor)

Real window = 65535 × 2⁷ = 8,388,480 bytes!
(Max shift 14 → 65535 × 2^14 ≈ 1 GB; SYN/SYN-ACK-এর window field নিজে কখনো scale হয় না)

কেন দরকার?
High-speed network এ 65535 bytes
অনেক কম — scale করতে হয়।

Option 4: Timestamps
─────────────────────────────────────
Timestamp value = 1823746

কাজ:
→ RTT calculate করতে
→ Duplicate packet detect করতে
```

---

#### Step 2 — SYN-ACK Packet (Server → Client)

```text
Server বলছে: "ঠিক আছে! আমিও ready,
               এখন আপনার কথা confirm করলাম!"
```

#### SYN-ACK Packet এ কী থাকে

```text
┌────────────────────────────────────────────────┐
│              SYN-ACK PACKET                    │
├────────────────────┬───────────────────────────┤
│ Source Port        │  443                      │
│ Destination Port   │  54321 (client এর port)   │
│ Sequence Number    │  ISN = 837291645 (random) │
│ ACK Number         │  2917438643 (client ISN+1)│
│ Flags              │  SYN = 1, ACK = 1         │
│ Window Size        │  28960 bytes              │
│ Options            │  MSS, SACK, Timestamps..  │
└────────────────────┴───────────────────────────┘
```

#### প্রতিটা Field কী বলছে

Server এর নিজস্ব Sequence Number

```text
Server ISN = 837291645  ← server এর নিজস্ব random 32-bit number

Client এর ISN এর সাথে কোনো সম্পর্ক নেই!
দুজনের আলাদা আলাদা sequence চলবে।
```

ACK Number — সবচেয়ে গুরুত্বপূর্ণ

```text
Client ISN ছিল:    2917438642
ACK Number:        2917438643  ← ISN + 1!

Server বলছে:
"আপনার 2917438642 পেয়েছি ✅
 এখন 2917438643 থেকে পাঠাও!"
```

Server এর Window Size

```text
Server Window = 28960 bytes

Server বলছে:
"আমি একসাথে এতটুকু নিতে পারব"

Client এর চেয়ে কম হতে পারে —
server এর resource এর উপর নির্ভর করে।
```

Server Options — Negotiate করছে

```text
MSS = 1460  ← server-এর নিজের ঘোষণা (negotiate হয় না)
              প্রতিটি sender অপর পক্ষের ঘোষিত MSS-এর বড় segment পাঠায় না।

SACK = ✅   ← দুজনেই support করলে enabled

Window Scale = 6  ← server এর scale factor
```

---

#### Step 3 — ACK (Client → Server)

```text
┌────────────────────────────────────────────────┐
│              ACK PACKET                        │
├────────────────────┬───────────────────────────┤
│ Sequence Number    │  2917438643               │
│ ACK Number         │  837291646 (server ISN+1) │
│ Flags              │  SYN = 0, ACK = 1         │
└────────────────────┴───────────────────────────┘
```

Client বলছে:

```text
"আপনার 837291645 পেয়েছি ✅
 এখন 837291646 থেকে পাঠাও!"
```

---

#### পুরো Exchange — একসাথে দেখি

```text
CLIENT                          SERVER
  │                               │
  │  SYN                          │
  │  seq=2917438642               │
  │  win=65535                    │
  │  MSS=1460, SACK, WS=7 ───────▶│
  │                               │ "Client ISN মনে রাখলাম"
  │                               │ "আমার ISN generate করলাম"
  │                    SYN-ACK    │
  │                    seq=837291645
  │                    ack=2917438643
  │◀────────────────── win=28960  │
  │                    MSS=1460   │
  │                               │
  │  ACK                          │
  │  seq=2917438643               │
  │  ack=837291646 ──────────────▶│
  │                               │
  │  ══ CONNECTION ESTABLISHED ══ │
```

---

#### কী কী Negotiate / ঘোষণা হলো?

```text
Parameter         Client ঘোষণা      Server ঘোষণা    Final
────────────────────────────────────────────────────────
MSS               1460 bytes        1460 bytes      প্রত্যেকে নিজেরটা ঘোষণা করে ✅
                                                    (negotiate নয়; অপর পক্ষের MSS মেনে পাঠায়)
SACK              Yes               Yes             Enabled ✅
Window Scale      7 (×128)          6 (×64)         দুজনের নিজেরটা ✅
Timestamps        Yes               Yes             Enabled ✅
Initial Seq (C)   2917438642        —               Client এর ✅
Initial Seq (S)   —                 837291645       Server এর ✅
```

---

#### Security Perspective — কেন Random ISN?

```text
Predictable ISN হলে:

Attacker জানে next ISN হবে X+1
Attacker fake ACK পাঠায় X+1 দিয়ে
Server মনে করে legitimate client!
→ Session Hijacking! 😱

Random ISN হলে:
Attacker আন্দাজ করতে পারে না → Safe! ✅
```

---

### What is the role of ISN (Initial Sequence Number) in the handshake?

**ISN (Initial Sequence Number)** হলো একটি র‍্যান্ডমভাবে জেনারেট করা 32-বিটের নাম্বার।
- হ্যান্ডশেকের সময় ক্লায়েন্ট এবং সার্ভার দুজনেই নিজেদের একটি করে ইউনিক ISN তৈরি করে অপরকে জানায়।
- পরবর্তীতে যত ডাটা পাঠানো হয়, সব ডেটার সিকোয়েন্স এই ISN থেকে বাড়ানো হয় (Increment)।
- SYN ও FIN data বহন না করলেও প্রত্যেকে **1টি sequence number consume করে** — তাই SYN-এর ACK = ISN + 1, এবং প্রথম data byte-এর seq = ISN + 1।
- র‍্যান্ডম নাম্বার ব্যবহার করা হয় হ্যাকিং রোধ করার জন্য। যদি সব কানেকশন সবসময় "1" দিয়ে শুরু হতো, তবে হ্যাকাররা সহজেই অনুমান করে ফেক প্যাকেট ঢুকিয়ে দিতে পারতো (Seq Number Prediction Attack)।

**Exam trap:** SYN-ACK-এর ack number = client ISN + 1 (SYN একটি sequence number consume করে)। MSS negotiate হয় না — প্রতিটি পক্ষ নিজে কত বড় segment receive করতে পারবে তা ঘোষণা করে; MSS 1460 = 1500 − 20 (IP) − 20 (TCP)। Window scale শুধু SYN-এ জানানো যায়।

---

## 79. What is the purpose of the 3-way handshake?

এর মূল উদ্দেশ্য হলো:
- ক্লায়েন্ট এবং সার্ভার দুজনেই যে অনলাইনে আছে এবং ডেটা সেন্ড/রিসিভ করতে প্রস্তুত, তা নিশ্চিত করা।
- উভয় পক্ষের রিসিভিং মেমোরি (Buffer) এবং সিকোয়েন্স নাম্বারগুলো সিঙ্ক্রোনাইজ করে নেওয়া যেন পরবর্তীতে ডেটা আদান প্রদানে ভুল না হয়।

### How does the handshake ensure both parties are ready to send and receive?

এটি প্রতিটি পক্ষকে অপর পক্ষের রেডি থাকা সম্পর্কে ডাবল-কনফার্ম করে।
- **ক্লায়েন্ট রেডি কিনা:** ক্লায়েন্টের SYN প্যাকেটের বিপরীতে যখন সার্ভার SYN-ACK পাঠায়, তখন ক্লায়েন্ট বুঝে যায় তার পাঠানো চ্যানেল কাজ করছে।
- **সার্ভার রেডি কিনা:** সার্ভারের পাঠানো SYN-ACK প্যাকেটের বিপরীতে যখন ক্লায়েন্ট ACK পাঠায়, তখন সার্ভার বুঝে যায় তার রিসিভিং এবং রিপ্লাই চ্যানেল দুটিই নিখুঁতভাবে কাজ করছে।

### What is the 4-way handshake used for TCP connection termination?

ডেটা পাঠানো শেষ হলে সুন্দরভাবে বা গ্রেসফুলি কানেকশন ক্লোজ করার জন্য TCP একটি 4 ধাপের হ্যান্ডশেক (4-way Handshake) ব্যবহার করে।
1. ক্লায়েন্ট কাজ শেষ হলে সার্ভারকে একটি **FIN** প্যাকেট পাঠায় ("আমার ডেটা পাঠানো শেষ")।
2. সার্ভার সেই প্যাকেটের একটি **ACK** পাঠায় ("ঠিক আছে, বুঝেছি")।
3. সার্ভারের নিজের কোনো আনফিনিশড কাজ থাকলে সেগুলো শেষ করে এরপর সার্ভার নিজেও একটি **FIN** প্যাকেট পাঠায় ("আমার কাজও শেষ")।
4. সবশেষে, ক্লায়েন্ট সেই প্যাকেটের বিপরীতে একটি **ACK** পাঠায় ("ওকে, বাই")। এই ACK পেয়ে সার্ভার CLOSED হয়; কিন্তু ক্লায়েন্ট (active closer) আরও 2 × MSL সময় **TIME_WAIT** state-এ থাকে, তারপর CLOSED।

#### TCP connection states, TIME_WAIT ও CLOSE_WAIT

```mermaid
stateDiagram-v2
    [*] --> CLOSED
    CLOSED --> LISTEN: passive open (server)
    CLOSED --> SYN_SENT: active open / send SYN
    LISTEN --> SYN_RCVD: recv SYN / send SYN+ACK
    SYN_SENT --> ESTABLISHED: recv SYN+ACK / send ACK
    SYN_SENT --> SYN_RCVD: recv SYN / send SYN+ACK (simultaneous open)
    SYN_RCVD --> ESTABLISHED: recv ACK
    ESTABLISHED --> FIN_WAIT_1: close / send FIN
    ESTABLISHED --> CLOSE_WAIT: recv FIN / send ACK
    FIN_WAIT_1 --> FIN_WAIT_2: recv ACK
    FIN_WAIT_1 --> CLOSING: recv FIN (simultaneous close)
    FIN_WAIT_1 --> TIME_WAIT: recv FIN+ACK / send ACK
    FIN_WAIT_2 --> TIME_WAIT: recv FIN / send ACK
    CLOSING --> TIME_WAIT: recv ACK
    CLOSE_WAIT --> LAST_ACK: close / send FIN
    LAST_ACK --> CLOSED: recv ACK
    TIME_WAIT --> CLOSED: 2MSL timeout
```

| State | অর্থ |
|---|---|
| LISTEN | Server incoming SYN-এর অপেক্ষায় |
| SYN_SENT | Client SYN পাঠিয়েছে |
| SYN_RCVD | Server SYN পেয়ে SYN-ACK পাঠিয়েছে (half-open) |
| ESTABLISHED | Data transfer চলছে |
| FIN_WAIT_1 / FIN_WAIT_2 | Active closer FIN পাঠিয়েছে / সেটির ACK পেয়েছে |
| CLOSE_WAIT | Peer-এর FIN পেয়েছে, কিন্তু local application এখনো `close()` করেনি |
| LAST_ACK | Passive closer নিজের FIN পাঠিয়ে শেষ ACK-এর অপেক্ষায় |
| CLOSING | দুই পক্ষ প্রায় একসাথে FIN পাঠিয়েছে |
| TIME_WAIT | Active closer 2 × MSL অপেক্ষা করছে |

- **TIME_WAIT কেন 2 × MSL:** (1) শেষ ACK হারালে peer FIN আবার পাঠাবে — তখন ACK আবার দেওয়া যায় (নইলে RST যেত); (2) একই 4-tuple-এর পুরোনো delayed segment network থেকে মুছে যাক, যাতে নতুন connection-এ ঢুকে না পড়ে। MSL RFC-তে 2 minute; Linux-এ TIME_WAIT fixed 60 s।
- অনেক TIME_WAIT socket client-এর ephemeral port শেষ করে দিতে পারে → connection pooling / keep-alive।
- Server-এ অনেক **CLOSE_WAIT** মানে সাধারণত application bug — peer বন্ধ করেছে, কিন্তু code socket close করছে না।
- **Half-close:** প্রথম FIN-এর পর শুধু এক দিক বন্ধ; অপর পক্ষ data পাঠাতে থাকতে পারে (`shutdown(SHUT_WR)`)। Server-এর ACK ও FIN একসাথে গেলে teardown 3টি segment-এও হতে পারে।

**Exam trap:** TIME_WAIT-এ যায় **active closer** (যে আগে FIN পাঠায়), duration 2 × MSL। CLOSE_WAIT হলো passive closer-এর state।

**Exam trap:** TCP connection close-এ 4টি segment (FIN, ACK, FIN, ACK) লাগে কারণ connection full-duplex — প্রতিটি দিক আলাদাভাবে বন্ধ হয়।

---

## 80. How is data transmitted after the handshake is complete?

```mermaid
sequenceDiagram
    participant S as Sender
    participant R as Receiver
    S->>R: seq=1, bytes 1-1460
    S->>R: seq=1461, bytes 1461-2920
    R-->>S: cumulative ACK=2921
    S-xR: seq=2921 lost
    S->>R: seq=4381 arrives out of order
    R-->>S: duplicate ACK=2921 (dup 1)
    S->>R: seq=5841
    R-->>S: duplicate ACK=2921 (dup 2)
    S->>R: seq=7301
    R-->>S: duplicate ACK=2921 (dup 3)
    S->>R: fast retransmit seq=2921
    R-->>S: cumulative ACK advances
```

#### Connection Established — এখন কী?

```text
Handshake শেষ। দুজন জানে:
✅ Client ISN = 2917438642
✅ Server ISN = 837291645
✅ MSS = 1460 bytes
✅ Initial window জানা (পরে dynamically বদলায়)
✅ SACK, Timestamps enabled

এখন actual data পাঠানো শুরু!
```

---

#### 1. Data Segmentation — বড় Data ভাঙা

Application যা পাঠায় সেটা TCP **segment এ ভাগ করে:**

```text
Application: "Send this 4000-byte HTTP request"

TCP ভাগ করে:
┌─────────────────┐
│   Segment 1     │  1460 bytes (MSS)
├─────────────────┤
│   Segment 2     │  1460 bytes (MSS)
├─────────────────┤
│   Segment 3     │  1080 bytes (বাকি)
└─────────────────┘
```

---

#### 2. Sequence Number — প্রতিটা Byte Track হয়

```text
Client ISN ছিল: 2917438642
Handshake ACK এর পর next seq: 2917438643

Segment 1: seq=2917438643,  data=1460 bytes
Segment 2: seq=2917440103,  data=1460 bytes
            ↑
           2917438643 + 1460 = 2917440103

Segment 3: seq=2917441563,  data=1080 bytes
            ↑
           2917440103 + 1460 = 2917441563
```

Sequence number মানে **"এই segment এর প্রথম byte এর number"**

---

#### 3. ACK — Receiver Confirm করে

প্রতিটা segment পেয়ে receiver **ACK পাঠায়:**

```text
CLIENT                         SERVER
  │                               │
  │──Seg1: seq=100, 1460 bytes───▶│
  │◀─────────────── ACK=1560 ─────│ "1560 থেকে দাও"
  │                               │
  │──Seg2: seq=1560, 1460 bytes──▶│
  │◀─────────────── ACK=3020 ─────│
  │                               │
  │──Seg3: seq=3020, 1080 bytes──▶│
  │◀─────────────── ACK=4100 ─────│ "সব পেয়েছি!"
```

ACK Number মানে **"এই number পর্যন্ত পেয়েছি, এরপর থেকে দাও"**

---

#### 4. Sliding Window — Speed এর জন্য

প্রতিটা segment এর জন্য ACK এর wait করলে অনেক slow হবে।
Window = একসাথে কতটুকু পাঠানো যাবে ACK ছাড়াই:

```text
Window Size = 4 segments ধরি

Without Sliding Window:
──Seg1──▶ ◀──ACK── ──Seg2──▶ ◀──ACK── ──Seg3──▶
😴 প্রতিটার জন্য wait!

With Sliding Window:
──Seg1──▶
──Seg2──▶
──Seg3──▶
──Seg4──▶  ← window full
◀──ACK1──  window slides!
──Seg5──▶  ← নতুন slot খুললো
◀──ACK2──
──Seg6──▶
```

```text
(এখানে Window = 6 segments ধরা হলো)
Sent & ACKed | Sent, awaiting ACK | Can Send | Can't Send yet
─────────────┼────────────────────┼──────────┼───────────────
 [1][2][3]   │    [4][5][6][7]    │  [8][9]  │  [10][11]...
             └─────────── Window ([4]–[9]) ──┘
Window = sent-but-unACKed + এখনই পাঠানো যাবে এমন অংশ
```

---

#### 5. Flow Control — Receiver কে Overwhelm না করা

Receiver তার **current capacity** জানায় window size দিয়ে:

```text
Server: "আমার buffer এ এখন 32000 bytes জায়গা আছে"
        Window = 32000

Client অনেক দ্রুত পাঠাচ্ছে...
Server buffer ভরে যাচ্ছে...

Server: "এখন মাত্র 8000 bytes নিতে পারব!"
        Window = 8000  ← Client slow করে

Server: "Buffer full! থামো!"
        Window = 0  ← Zero Window! Client থামে

Server process করলো, buffer খালি হলো:
        Window = 32000  ← আবার শুরু!
```

```text
Window Size পরিবর্তন:
65535 → 32000 → 8000 → 0 → 32000
  ↑        ↑      ↑    ↑     ↑
Start  Filling  Almost Stop  Resume
```

---

#### 6. Congestion Control — Network কে Overwhelm না করা

Flow control = receiver protect করা
Congestion control = **network protect করা**

#### Slow Start

```text
শুরুতে আস্তে পাঠাও, দ্রুত বাড়াও:

Round 1: 1 segment   (বাস্তবে Linux-এ initial cwnd সাধারণত 10 MSS)
Round 2: 2 segments
Round 3: 4 segments
Round 4: 8 segments  ← exponential growth!
         ↓
Threshold পৌঁছালে → linear growth
```

#### Congestion Detection

```text
Packet loss হলো! (timeout বা 3 duplicate ACK)

3 Dup ACK (Fast Retransmit):
◀── ACK=1461 ──  "Seg1 পেয়েছি"
◀── ACK=1461 ──  "Seg3 এল, Seg2 পাইনি! 1461 চাই" (dup 1)
◀── ACK=1461 ──  "Seg4 এল, এখনো 1461 চাই" (dup 2)
◀── ACK=1461 ──  "Seg5 এল — 3rd dup ACK!" (dup 3)
      ↓
Immediately retransmit Seg2! (timeout এর আগেই)
Window অর্ধেক করো।
```

---

#### 7. Retransmission — হারানো Data ফেরত আনা

```text
Seg1 ✅ → ACK
Seg2 ❌ → Lost!
Seg3 ✅ → পেয়েছি কিন্তু out of order

Server পাঠায়:
◀── ACK=Seg2's seq (3 বার) ── "Seg2 দাও!"

Client:
→ Seg2 retransmit করে ✅

SACK থাকলে আরো smart:
◀── ACK=Seg2, SACK=Seg3 ──
"Seg2 নেই, কিন্তু Seg3 আছে — শুধু Seg2 দাও!"
```

---

#### 8. Full Data Transfer — পুরো Flow

```text
CLIENT                              SERVER
  │                                    │
  │  [Handshake Complete]              │
  │  Window=65535, MSS=1460            │
  │                                    │
  │──Seg1 (seq=1, 1460b)──────────────▶│ Buffer এ রাখলাম
  │──Seg2 (seq=1461, 1460b)───────────▶│ Buffer এ রাখলাম
  │──Seg3 (seq=2921, 1460b)───────────▶│ Buffer এ রাখলাম
  │                          ACK=4381 ─│ "4381 থেকে দাও"
  │──Seg4 (seq=4381, 1460b)───────────▶│
  │──Seg5 (seq=5841, 1460b)───────────▶│
  │                          ACK=7301 ─│ "7301 থেকে দাও"
  │──Seg6 (seq=7301) Lost!             │
  │──Seg7 (seq=8761, 1460b)───────────▶│ Out of order!
  │                          ACK=7301 ─│ dup #1 "Seg6 দাও!"
  │──Seg8 (seq=10221, 1460b)──────────▶│
  │                          ACK=7301 ─│ dup #2
  │──Seg9 (seq=11681, 1460b)──────────▶│
  │                          ACK=7301 ─│ dup #3 → fast retransmit
  │──Seg6 Retransmit (seq=7301)───────▶│ ✅
  │                         ACK=13141 ─│ "সব পেয়েছি!" (Seg6–Seg9)
  │                                    │
  │  [Data Transfer Complete]          │
```

---

#### 9. Connection Teardown — শেষ করা

Data transfer শেষে **4-way handshake:**

```text
CLIENT                    SERVER
  │──── FIN ────────────▶│  "আমার পাঠানো শেষ"
  │◀─── ACK ─────────────│  "ঠিক আছে"
  │◀─── FIN ─────────────│  "আমারও শেষ"
  │──── ACK ────────────▶│  "OK, bye!"
  │                       │
  [Connection Closed]
```

---

#### সব কিছু একসাথে — Layer by Layer

```text
Application
    │  "Send: GET /index.html"
    ▼
TCP Layer
    │  Segment করো → Seq number দাও
    │  Window control করো
    │  ACK track করো
    ▼
IP Layer
    │  Source/Dest IP দাও
    │  Route করো
    ▼
Network
    │  Bits আকারে পাঠাও
    ▼
  Receiver
```

---

#### Key Concepts Summary

| Concept | কাজ |
|---|---|
| **Segmentation** | বড় data কে MSS অনুযায়ী ভাগ করা |
| **Sequence Number** | প্রতিটা byte track করা |
| **ACK** | কতটুকু পেয়েছি confirm করা |
| **Sliding Window** | ACK ছাড়াই multiple segment পাঠানো |
| **Flow Control** | Receiver overwhelm না করা |
| **Congestion Control** | Network overwhelm না করা |
| **Retransmission** | হারানো segment আবার পাঠানো |

---

### What is the TCP receive window and how does it affect throughput?

**TCP Receive Window (RWIN)** হলো সার্ভার বা ক্লায়েন্টের অপারেটিং সিস্টেমের মধ্যে বরাদ্দ করা একটি মেমোরি বাফার (Buffer)।
- এর মাধ্যমে নেটওয়ার্কের ফ্লো বা গতি নিয়ন্ত্রণ করা হয়। রিসিভার সেন্ডারকে প্রতিনিয়ত জানায় যে, "আমার মেমোরিতে এই মুহূর্তে এতগুলো বাইট জমা রাখার জায়গা ফাঁকা আছে"।
- থ্রুপুট বা ডাউনলোডের স্পিড সরাসরি উইন্ডো সাইজের ওপর নির্ভর করে। যদি সার্ভারের উইন্ডো সাইজ খুব ছোট হয়, তবে আপনার ইন্টারনেট লাইন 1 জিপিবিএস স্পিডের হলেও আপনি বেশি স্পিড পাবেন না, কারণ সেন্ডারকে অল্প ডেটা পাঠিয়ে ACK-এর জন্য অপেক্ষা করতে হবে।

### What is Nagle's algorithm and when should it be disabled?

TCP তে যখন খুব ছোট ছোট ডেটা (যেমন 1 বাইটের কিবোর্ড স্ট্রোক) পাঠানো হয়, তখন ওই 1 বাইটের জন্য 40 বাইটের হেডার যুক্ত হয়ে ব্যান্ডউইথ নষ্ট হয়।
- **Nagle's Algorithm (RFC 896):** আগের পাঠানো data-র ACK না আসা পর্যন্ত (অথবা MSS পরিমাণ data না জমা পর্যন্ত) ছোট ছোট মেসেজগুলোকে আটকে রাখে এবং সবগুলো জমিয়ে একবারে একটি প্যাকেট বানিয়ে সেন্ড করে। এটি কোনো fixed timer নয়।
- **কখন বন্ধ করতে হবে:** যেসব interactive, latency-sensitive app-এ ছোট message দ্রুত পাঠানো দরকার (যেমন multiplayer game control message বা SSH terminal), সেখানে batching delay সমস্যা হলে `TCP_NODELAY` বিবেচনা করা হয়। আগে measurement করা উচিত, কারণ ছোট packet বেড়ে যাওয়ার trade-off আছে।
- **Nagle + Delayed ACK interaction:** write–write–read pattern-এ প্রথম ছোট segment চলে যায়; দ্বিতীয়টি Nagle আটকে রাখে ACK-এর অপেক্ষায়, আর receiver delayed ACK-এর কারণে ACK আটকে রাখে আরও data-র অপেক্ষায় → প্রতি request-এ প্রায় 40 ms (Linux) থেকে 200 ms (Windows) অতিরিক্ত stall। সমাধান: `TCP_NODELAY`, অথবা application-এ data এক write-এ জোড়া দেওয়া।

**Exam trap:** `TCP_NODELAY` Nagle বন্ধ করে, delayed ACK নয়। Throughput ≈ Window / RTT: window 65,535 bytes ও RTT 100 ms হলে max ≈ 65,535 × 8 / 0.1 ≈ 5.24 Mbps — link 1 Gbps হলেও। তাই high-latency link-এ window scaling দরকার।

---

## 81. What are reliable connection establishment, sequence numbers, and acknowledgments?

এই তিনটা TCP এর **core reliability engine** — একটা ছাড়া আরেকটা কাজ করে না।

#### 1. Reliable Connection Establishment

#### কেন "Reliable" Establishment দরকার?

Simple এক-দিকের "hello" যথেষ্ট না কারণ:

```text
❓ Client জানে না — Server আদৌ আছে কিনা
❓ Server জানে না — Client সত্যিই ready কিনা
❓ কেউ জানে না — Network কাজ করছে কিনা
❓ কেউ জানে না — দুদিকেই data যাচ্ছে কিনা
```

3-Way Handshake এই সব নিশ্চিত করে।

---

#### 3-Way Handshake — প্রতিটা Step কী Prove করে?

```text
CLIENT                          SERVER
  │                               │
  │──────── SYN ─────────────────▶│
  │                               │
```

SYN এর পরে Client জানে:

```text
✅ আমি পাঠাতে পারি (outbound works)
❓ Server পাচ্ছে কিনা জানি না এখনো
```

```text
  │◀──────── SYN-ACK ─────────────│
  │                               │
```

SYN-ACK পেয়ে Client জানে:

```text
✅ Server আছে এবং alive
✅ Server আমার SYN পেয়েছে
✅ Server পাঠাতে পারে (Server outbound works)
✅ আমি receive করতে পারি (my inbound works)
```

```text
  │──────── ACK ─────────────────▶│
  │                               │
```

ACK পেয়ে Server জানে:

```text
✅ Client আমার SYN-ACK পেয়েছে
✅ Client receive করতে পারে
✅ আমি পাঠাতে পারি (my outbound works)
✅ দুদিকেই communication possible!
```

এখন দুজনেই নিশ্চিত — Full Duplex ready!

---

#### কেন 2-Way যথেষ্ট না?

```text
2-Way হলে (SYN → SYN-ACK):

Client জানে: Server আছে ✅
Server জানে: Client SYN পাঠিয়েছে ✅

কিন্তু Server জানে না:
❌ Client আমার SYN-ACK পেয়েছে কিনা
❌ Client ready কিনা

তাই Server resources allocate করবে কিনা বুঝতে পারে না!
→ পুরোনো delayed duplicate SYN এলেও server ভুল connection খুলে বসে থাকত
```

3-Way তে Server ACK না পাওয়া পর্যন্ত connection-কে **ESTABLISHED ধরে না** (তবে half-open state ঠিকই রাখে — SYN flood ঠিক এটাকেই লক্ষ্য করে)।

---

#### 2. Sequence Numbers

#### Sequence Number কী?

TCP এ প্রতিটা **byte এর একটা unique number আছে।**

```text
Data: "Hello World" = 11 bytes

ISN = 1000 (ধরি)

H  e  l  l  o     W  o  r  l  d
↑  ↑  ↑  ↑  ↑  ↑  ↑  ↑  ↑  ↑  ↑
1001 1002 1003 1004 1005 1006 1007 1008 1009 1010 1011
```

Segment এর Sequence Number = **সেই segment এর প্রথম byte এর number**

---

#### ISN (Initial Sequence Number) — কেন Random?

```text
Predictable ISN (e.g., always 0):

Connection 1: seq 0,1,2,3...1000
Connection 2: seq 0,1,2,3...

পুরনো connection এর stale packet
নতুন connection এ ঢুকে যেতে পারে!

Attacker জানে next seq = X+1
Fake packet inject করতে পারে!

Random ISN:
Connection 1: seq 2917438642...
Connection 2: seq 3871625431...

Attacker আন্দাজ করতে পারবে না ✅
Stale packet match করবে না ✅
```

---

#### Sequence Number এর কাজ — 4টা

কাজ 1: Data Ordering

```text
Network এ আসলো:  Seg3, Seg1, Seg4, Seg2
                  (out of order!)

Sequence number দিয়ে সাজাই:
Seg1(seq=1) → Seg2(seq=1461) → Seg3(seq=2921) → Seg4(seq=4381)

Application পায়: সঠিক order এ data ✅
```

কাজ 2: Duplicate Detection

```text
Network এ same segment দুইবার আসলো:
Seg1 (seq=1000) → process করলাম
Seg1 (seq=1000) → আবার আসলো!
                  "seq=1000 আগেই দেখেছি → DROP!" ✅
```

কাজ 3: Loss Detection

```text
পেয়েছি: seq=1, seq=1461, seq=2921
Missing: seq=4381 নেই!

"seq=4381 আসেনি → হারিয়েছে → Retransmit চাই!"
```

কাজ 4: Partial Data Tracking

```text
10000 byte file পাঠাচ্ছি

Received ACK=5001 মানে:
"প্রথম 5000 bytes পেয়েছি (seq 1-5000)
 এখন seq=5001 থেকে দাও"

Exactly কোথায় আছি জানি! ✅
```

---

#### Sequence Number Wrap-Around

```text
32-bit sequence number → max = 4,294,967,295

তারপর?  → 0 তে ফিরে আসে! (wrap around)

High-speed network এ (10Gbps):
~3.4 seconds এ wrap হয়! (2^32 × 8 bit / 10 Gbps; 1 Gbps-এ ~34 s)

Solution: TCP Timestamps option (PAWS — Protection Against Wrapped Sequences, RFC 7323)
→ wrap-around এর পরেও duplicate detect করা যায়
```

---

#### 3. Acknowledgments (ACK)

#### ACK কীভাবে কাজ করে?

TCP ACK হলো **cumulative** — মানে "এই পর্যন্ত সব পেয়েছি":

```text
ACK = N মানে:
"N-1 পর্যন্ত সব bytes পেয়েছি,
 এখন N নম্বর byte চাই!"
```

```text
Client পাঠালো:
Seg1: seq=1,    data=1460 bytes  (bytes 1-1460)
Seg2: seq=1461, data=1460 bytes  (bytes 1461-2920)
Seg3: seq=2921, data=1460 bytes  (bytes 2921-4380)

Server ACK করলো:
ACK=1461   → "1460 পর্যন্ত পেয়েছি" ✅
ACK=2921   → "2920 পর্যন্ত পেয়েছি" ✅
ACK=4381   → "4380 পর্যন্ত পেয়েছি" ✅
```

---

#### Cumulative ACK এর সমস্যা

```text
পাঠালাম: Seg1, Seg2, Seg3, Seg4, Seg5

পেলো: Seg1 ✅, Seg2 ❌ lost, Seg3 ✅, Seg4 ✅, Seg5 ✅

ACK পাঠাবে:
ACK=1461  → "Seg1 পেয়েছি"
ACK=1461  → "Seg2 নেই! এখনো 1461 চাই"
ACK=1461  → "Seg3,4,5 আছে কিন্তু Seg2 ছাড়া বলতে পারছি না"
ACK=1461  → (3rd duplicate ACK!)

Problem:
Sender জানে না Seg3,4,5 পেয়েছে কিনা!
Seg2 শুধু না, Seg2,3,4,5 সব retransmit করতে হতে পারে!
```

Solution → SACK (Selective ACK):

```text
SACK বলে:
ACK=1461, SACK=2921-7301   (Seg3–Seg5 = bytes 2921–7300)

মানে: "Seg2 নেই, কিন্তু Seg3,4,5 আছে!
       শুধু Seg2 পাঠাও!" ✅

Much more efficient!
```

---

#### Delayed ACK — Optimization

প্রতিটা segment এ ACK না পাঠিয়ে **একটু wait করুন:**

```text
Without Delayed ACK:
Seg1 → ACK
Seg2 → ACK
Seg3 → ACK
(অনেক small ACK packets!)

With Delayed ACK (max 500 ms; Linux সাধারণত ~40 ms, Windows 200 ms):
Seg1 arrives... (ACK অপেক্ষায়)
Seg2 arrives...
→ একটাই ACK=after Seg2 ✅ (প্রতি 2টি full-size segment-এ অন্তত 1টি ACK বাধ্যতামূলক)
(ACK টা data সাথে piggyback করা যায়!)
```

---

#### Piggybacking — ACK + Data একসাথে

```text
শুধু ACK পাঠানো wasteful।
যদি আমারও data পাঠানোর থাকে:

SERVER → CLIENT:
┌────────────────────────────────┐
│ seq=8372, ack=4381             │
│ "আমার response data এখানে"    │
│ + আপনার Seg3 এর ACK ও দিলাম! │
└────────────────────────────────┘

একটা packet এ দুটো কাজ! ✅
```

---

### How does sequence number wrapping work in long-lived connections?

একটি 32-বিটের সিকোয়েন্স নাম্বার ফিল্ড সর্বোচ্চ 4.29 বিলিয়ন বাইট (প্রায় 4 গিগাবাইট) পর্যন্ত ট্র্যাকিং করতে পারে।
- যদি একটি একটানা ভিডিও স্ট্রিমিং সেশন বা লম্বা কানেকশনে 4GB এর বেশি ডেটা পাস হয়, তখন 32-বিটের লিমিট পার হয়ে যায়।
- এই অবস্থায় সিকোয়েন্স নাম্বারটি আবার শূন্য (0) থেকে শুরু (Wrap around) হয়। কিন্তু এতে আগের পুরনো প্যাকেটের সাথে নাম্বার মিলে গিয়ে কনফিউশন তৈরি হতে পারে। তাই "TCP Timestamp" অপশন ব্যবহার করে বোঝা যায় কোনটি পুরনো আর কোনটি নতুন ডেটা।

### What is a duplicate ACK and what does it signal?

**Duplicate ACK** হলো যখন রিসিভার পর পর একই সিকোয়েন্স নাম্বারের একনলেজমেন্ট সেন্ডারকে পাঠাতে থাকে।
- রিসিভার যদি এমন কোনো প্যাকেট পায় যা আউট-অফ-অর্ডার (যেমন 3 এর পর 5 পেয়েছে, 4 পায়নি), তবে রিসিভার নতুন 5 নম্বর প্যাকেটের বদলে বারবার 4 নম্বরের ACK পাঠাতে থাকবে, যার মানে "আমি 4 নম্বর প্যাকেটের অপেক্ষায় আছি"।
- সেন্ডার যখন পর পর 3টি Duplicate ACK রিসিভ করে, সে কনফার্ম হয়ে যায় যে 4 নম্বর প্যাকেটটি ড্রপ হয়েছে এবং সে দেরি না করে সাথে সাথেই সেটি আবার পাঠিয়ে দেয় (Fast Retransmit)।

**Exam trap:** TCP sequence number byte গোনে, segment নয়; ACK number = শেষ পাওয়া byte + 1 (cumulative)। Fast retransmit-এর trigger 3টি **duplicate** ACK (মোট একই ACK 4 বার)। 10 Gbps-এ 32-bit sequence space প্রায় 3.4 s-এ wrap হয় — PAWS (TCP Timestamps) দরকার।

---

## 82. What happens if the TCP 3-way handshake fails?

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: SYN
    S--xC: SYN-ACK lost
    Note over C: SYN retransmission timer expires
    C->>S: SYN retry with backoff
    S-->>C: SYN-ACK
    C->>S: ACK
    Note over C,S: Retry limit exceeded would produce timeout
```

যদি হ্যান্ডশেকের কোনো একটি প্যাকেট (SYN বা SYN-ACK বা ACK) নেটওয়ার্কে ড্রপ বা মিস হয়ে যায়, তবে ক্লায়েন্ট এবং সার্ভার একে অপরের সাথে কানেক্ট হতে পারে না এবং ডেটা ট্রান্সফার শুরু হয় না। ব্রাউজার তখন "Connection Timed Out" বা "Site Cannot Be Reached" এরর শো করে।

#### RST vs timeout — "Connection refused" বনাম hang

| পরিস্থিতি | Client কী পায় | ফল |
|---|---|---|
| Host আছে, কিন্তু port-এ কেউ listen করছে না | **RST** (RST+ACK) | তৎক্ষণাৎ "Connection refused" (`ECONNREFUSED`) |
| Firewall নিঃশব্দে drop করছে / host down | কিছুই না | SYN বারবার retry → দীর্ঘ অপেক্ষার পর "Connection timed out" |
| Firewall reject করছে | RST বা ICMP unreachable | দ্রুত error |
| Route নেই | ICMP Destination Unreachable | "No route to host" / "Network unreachable" |

- Linux-এ client SYN retry: initial RTO 1 s, তারপর 2, 4, 8 ... (default `tcp_syn_retries = 6` → প্রায় 127 s পরে timeout)।

**Exam trap:** "Connection refused" মানে packet host-এ পৌঁছেছে এবং RST ফেরত এসেছে; "timeout" মানে কোনো উত্তরই আসেনি (প্রায়ই firewall drop)।

### What is the TCP SYN-ACK retransmission behavior?

যদি ক্লায়েন্ট একটি SYN রিকোয়েস্ট পাঠায় কিন্তু সার্ভারের পাঠানো SYN-ACK প্যাকেটটি পথিমধ্যে হারিয়ে যায়, তবে ক্লায়েন্ট নির্দিষ্ট সময় (Retransmission Timeout) পর আবার SYN প্যাকেট পাঠায়।
- একইভাবে, যদি সার্ভার SYN-ACK পাঠিয়ে ক্লায়েন্টের ACK না পায়, সার্ভার exponential backoff করে (যেমন 1 সেকেন্ড, 2 সেকেন্ড, 4 সেকেন্ড পর পর) কয়েকবার SYN-ACK প্যাকেটটি রিট্রান্সমিট করতে থাকে।

### How does a server handle a backlog of incomplete handshakes?

অসম্পূর্ণ হ্যান্ডশেক বা যে হ্যান্ডশেকগুলো এখনো স্টাবলিশ হয়নি, তাদের সার্ভার একটি নির্দিষ্ট মেমোরি কিউ (Queue বা Backlog) তে জমা রাখে।
- একে **SYN Backlog** বলা হয়।
- যদি কোনো কারণে প্রচুর অসম্পূর্ণ রিকোয়েস্ট জমে এই ব্যাকলগটি পূর্ণ হয়ে যায়, তখন নতুন কোনো ক্লায়েন্টের লেজিটিমেট কানেকশন রিকোয়েস্ট আসলেও সার্ভার তা সরাসরি ড্রপ করে দেয়।

### What is a "SYN Flood" attack, and how do servers protect against it?

**SYN Flood:** এটি সার্ভারকে ডাউন করার একটি ডিনায়াল অব সার্ভিস (DoS; অনেক source/botnet থেকে হলে DDoS) আক্রমণ। হ্যাকার হাজার হাজার ফেক IP থেকে শুধু SYN প্যাকেট পাঠায়, সার্ভার SYN-ACK পাঠায় কিন্তু হ্যাকাররা কখনো ফাইনাল ACK পাঠায় না। এর ফলে সার্ভারের উপরের ওই "SYN Backlog" খুব দ্রুত পূর্ণ হয়ে যায় এবং সার্ভার কাজ করা বন্ধ করে দেয়।
- **প্রতিরক্ষা:** ফায়ারওয়াল বা অপারেটিং সিস্টেমে **SYN cookies** এনাবল করতে হয়। এটি এমন একটি ক্রিপ্টোগ্রাফিক ট্রিক যেখানে সার্ভার ক্লায়েন্টের ACK না পাওয়া পর্যন্ত সংযোগের জন্য কোনো মেমরি বরাদ্দ করে রাখে না।

**Exam trap:** SYN flood half-open (SYN_RCVD) state লক্ষ্য করে Layer 4-এ; সবচেয়ে কার্যকর OS-level প্রতিরক্ষা SYN cookies (Linux `net.ipv4.tcp_syncookies = 1`)। `listen()`-এর backlog সাধারণত accept queue (সম্পূর্ণ handshake) নিয়ন্ত্রণ করে, half-open SYN queue নয় (`tcp_max_syn_backlog`)।
