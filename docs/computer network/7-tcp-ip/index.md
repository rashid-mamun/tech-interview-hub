---
sidebar_position: 1
title: 'TCP/IP'
---

## 61. What is TCP/IP, and why is it fundamental for data transmission?
**TCP/IP** হলো দুটো protocol-এর সমন্বয়:
- **TCP** (Transmission Control Protocol) — data নির্ভরযোগ্যভাবে পাঠানোর নিয়ম
- **IP** (Internet Protocol) — data কোথায় পাঠাবে সেটা ঠিক করার নিয়ম

এই দুটো মিলে internet-এর **backbone** তৈরি করে। আপনার browser থেকে শুরু করে email, video call — সব কিছুই TCP/IP-এর উপর চলে।

### TCP/IP Model — 4টি Layer

![TCP/IP four-layer model diagram](./tcp_ip_four_layers.svg)

প্রতিটা layer-এর আলাদা কাজ আছে — একটা আরেকটার উপর নির্ভর করে।

Note: ছবিতে ARP Internet layer-এ দেখানো হয়েছে (Forouzan-এর মতো); RFC 1122 অনুযায়ী ARP link (Network Access) layer-এর অংশ — exam-এ বইয়ের convention মিলিয়ে উত্তর দিন।

### প্রতিটি Layer কী করে?

#### Layer 1 — Network Access Layer (সবার নিচে)
Physical medium দিয়ে data পাঠানোর কাজ করে।
```text
কাজ: bits → electrical signal / radio wave / light pulse
উদাহরণ: Ethernet cable, Wi-Fi, fiber optic
```

#### Layer 2 — Internet Layer
Data কোন path দিয়ে যাবে সেটা ঠিক করে।
```text
কাজ: IP address দেখে সঠিক destination খোঁজে
IP packet তৈরি করে — source IP + destination IP যোগ করে
Router এই layer-এ কাজ করে
```

#### Layer 3 — Transport Layer
Data নির্ভরযোগ্যভাবে পৌঁছাচ্ছে কিনা নিশ্চিত করে।
```text
TCP: নিশ্চিত delivery, error check, order maintain
UDP: দ্রুত কিন্তু guarantee নেই
Port number এই layer-এ থাকে (80, 443, 22...)
```

#### Layer 4 — Application Layer (সবার উপরে)
User যা দেখে সেই data তৈরি হয় এখানে।
```text
HTTP → webpage
SMTP → email
DNS  → domain name lookup
FTP  → file transfer
```

### TCP কীভাবে Data পাঠায়?

#### ধাপ 1 — Three-Way Handshake (Connection স্থাপন)

```text
Client                    Server
  |                          |
  |——— SYN ————————————————→ |   "আমি connect করতে চাই"
  |                          |
  | ←——— SYN-ACK ————————————|   "ঠিক আছে, আমি প্রস্তুত"
  |                          |
  |——— ACK ————————————————→ |   "চমৎকার, শুরু করি"
  |                          |
  |====== Data Transfer ======|
```

#### ধাপ 2 — Data Segmentation (ভাগ করা)

বড় data একবারে পাঠানো যায় না — TCP সেটা ছোট ছোট **segment**-এ ভাগ করে:

```text
"Hello, how are you doing today?" (31 bytes)
         ↓ TCP ভাগ করে
Segment 1: "Hello, how"     [Seq: 1]   (10 bytes)
Segment 2: " are you do"    [Seq: 11]  (11 bytes)
Segment 3: "ing today?"     [Seq: 22]  (10 bytes)

প্রতিটা segment-এ থাকে:
  → Sequence number (প্রথম byte-এর নম্বর; TCP byte গোনে, segment নয়)
  → Checksum (error detect করার জন্য)
  → Source & destination port
```

#### ধাপ 3 — IP Routing (পথ খোঁজা)

TCP segment-এর উপর IP একটা **header** যোগ করে — এটাই **packet**:

```text
IP Packet:
┌─────────────────────────────────┐
│ Source IP:      192.168.1.5     │
│ Destination IP: 142.250.80.46   │
│ TTL:            64              │
├─────────────────────────────────┤
│       TCP Segment (data)        │
└─────────────────────────────────┘

Router এই destination IP দেখে packet forward করে
প্রতিটা packet আলাদা route নিতে পারে!
```

#### ধাপ 4 — ACK ও Retransmission

```text
Sender:   Segment 1 পাঠালো →
Receiver: পেলো → ACK 11 পাঠালো ← (ACK = পরের প্রত্যাশিত byte)
Sender:   Segment 2 পাঠালো →
Receiver: পেলো না! (lost)
Sender:   Timeout → Segment 2 আবার পাঠালো →
Receiver: এখন পেলো → ACK 22 ←
```

#### ধাপ 5 — Reassembly (জোড়া লাগানো)

```text
Receiver পেলো (out of order):
  Segment 3, Segment 1, Segment 2

Sequence number দেখে সঠিক order-এ সাজায়:
  Segment 1 + Segment 2 + Segment 3
         ↓
  "Hello, how are you doing today?" ✅
```

### একটা Webpage Load হওয়ার পুরো যাত্রা

```text
আপনি browser-এ লিখলেন: google.com

1. DNS lookup:
   google.com → 142.250.80.46 (IP বের করা, সাধারণত UDP 53)

2. TCP Handshake:
   আপনার PC ↔ Google server (SYN/SYN-ACK/ACK)

3. TLS Handshake:
   Encrypted connection তৈরি (HTTPS-এর জন্য)

4. HTTP Request:
   "GET / HTTP/1.1" পাঠানো

5. IP Routing:
   Packet আপনার router → ISP → Google-এর server
   (আসলে DNS query, SYN সহ প্রতিটি ধাপের প্রতিটি packet এভাবেই route হয়)

6. HTTP Response:
   Google HTML পাঠালো → segments হয়ে আসলো

7. TCP Reassembly:
   Segments জোড়া লেগে পুরো HTML তৈরি হলো

8. Browser render:
   আপনি Google দেখতে পেলেন ✅
```

### কেন TCP/IP "Fundamental"?

TCP/IP fundamental কারণ এটা একটা **universal standard** — যেকোনো device, যেকোনো OS, যেকোনো দেশ — সবাই একই নিয়মে কথা বলে।

```text
আপনার Android phone (Bangladesh)
        ↕  TCP/IP
Apple server (USA)
        ↕  TCP/IP
Linux server (Germany)

সবাই একই protocol বোঝে → interoperability ✅
```

TCP/IP ছাড়া প্রতিটা company-র আলাদা protocol থাকতো এবং তারা একে অপরের সাথে কথা বলতে পারতো না — ঠিক যেমন দুজন মানুষ সম্পূর্ণ আলাদা ভাষায় কথা বললে বোঝে না।

> **IP** = ঠিকানা লেখে (কোথায় যাবে)
>
> **TCP** = নিশ্চিত করে পৌঁছে দেয় (ঠিকমতো পৌঁছালো কিনা)
>
> **TCP/IP একসাথে** = internet-এর ডাকবিভাগ — চিঠি ভাগ করে, ঠিকানা লিখে, নিশ্চিত করে পাঠায়, হারিয়ে গেলে আবার পাঠায়।

### What does the IP layer actually do, and how does it relate to TCP?
```text
TCP = ডাকবিভাগের নিয়মকানুন
      (চিঠি নম্বর দাও, হারালে আবার পাঠাও, order ঠিক রাখো)

IP  = ডাকপিয়ন
      (ঠিকানা দেখে, রাস্তা খোঁজে, দরজায় পৌঁছে দেয়)

একা TCP কাজ করতে পারে না — জানে না কোথায় যাবে
একা IP কাজ করতে পারে না — জানে না পৌঁছালো কিনা
একসাথে TCP/IP = সম্পূর্ণ delivery system
```

#### IP Layer-এর মূল 3টি কাজ

![IP layer three main jobs diagram](./ip_layer_three_jobs.svg)

#### কাজ 1: Addressing — প্রতিটি Packet-এ ঠিকানা লেখা

TCP যখন data-কে segments-এ ভাগ করে, IP সেই প্রতিটি segment-এর উপর একটা **header** জুড়ে দেয়:

```text
TCP Segment (শুধু data):
┌──────────────────────────┐
│  Port 443 → Port 52341   │
│  Seq: 1, Data: "Hello"   │
└──────────────────────────┘

IP Header যোগ করার পর (IP Packet):
┌──────────────────────────────────────┐
│ Source IP:       192.168.1.5         │
│ Destination IP:  142.250.80.46       │
│ TTL:             64                  │
│ Protocol:        TCP (6)             │
├──────────────────────────────────────┤
│  TCP Segment ভেতরে আছে (payload)    │
└──────────────────────────────────────┘
```

**TTL (Time To Live)** একটা গুরুত্বপূর্ণ field — প্রতিটি router-এ এটা 1 করে কমে। শূন্য হলে router packet drop করে এবং sender-কে ICMP Time Exceeded পাঠায় (`traceroute` এটাই ব্যবহার করে) — এতে infinite loop বন্ধ হয়।

#### কাজ 2: Routing — সঠিক পথে পাঠানো

![IP routing hop-by-hop diagram](./ip_routing_hop_by_hop.svg)

IP-এর সবচেয়ে গুরুত্বপূর্ণ কাজ হলো packet-কে সঠিক destination-এ পৌঁছে দেওয়া। এটা হয় **hop by hop** — router থেকে router: প্রতিটি router একটাই প্রশ্ন করে: **"এই destination IP-এর জন্য আমার next hop কে?"** — routing table দেখে সিদ্ধান্ত নেয়, তারপর forward করে।

IP-এর একটা গুরুত্বপূর্ণ বৈশিষ্ট্য হলো এটা **"best effort"** — packet পৌঁছাবে কিনা, কতক্ষণ লাগবে, order ঠিক থাকবে কিনা — এর কোনো guarantee নেই। এটা TCP-এর কাজ।

#### কাজ 3: Fragmentation — বড় Packet ভাঙা

প্রতিটি network link-এর একটা **MTU (Maximum Transmission Unit)** আছে — সর্বোচ্চ কত বড় packet পাঠানো যাবে।

```text
Ethernet MTU = 1500 bytes
আপনার datagram = 4000 bytes (20 B header + 3980 B data) → ধরে না!
(ধরে নেওয়া: 4000 B হলো header সহ পুরো datagram — তাই data 3980 B; UDP chapter-এ 4000 B কে payload ধরা হয়েছে)
প্রতি fragment-এ সর্বোচ্চ data = 1500 − 20 = 1480 bytes

IP ভেঙে ফেলে:
Fragment 1: data bytes 0–1479    (1480 B) [offset: 0,   MF=1]
Fragment 2: data bytes 1480–2959 (1480 B) [offset: 185, MF=1]
Fragment 3: data bytes 2960–3979 (1020 B) [offset: 370, MF=0]

Offset মাপা হয় 8-byte unit-এ: 1480/8 = 185, 2960/8 = 370

MF = More Fragments flag
MF=1 মানে আরো আসছে, MF=0 মানে শেষ fragment
```

Destination-এ IP সব fragment জোড়া লাগিয়ে আবার মূল packet তৈরি করে।

#### TCP আর IP কীভাবে একসাথে কাজ করে

এটাই সবচেয়ে গুরুত্বপূর্ণ অংশ। দুটো layer-এর কাজ সম্পূর্ণ আলাদা কিন্তু একে অপরের পরিপূরক:

```text
আপনি browser-এ "Send" চাপলে:

Application Layer:
  HTTP request তৈরি: "GET /index.html"
         ↓
Transport Layer (TCP):
  Data-কে segments-এ ভাগ করে
  Sequence number দেয়: Seg-1, Seg-2, Seg-3
  Port number যোগ করে: 52341 → 443
         ↓
Internet Layer (IP):
  প্রতিটি segment-এ IP header যোগ করে
  Source: 192.168.1.5, Dest: 142.250.80.46
  Packet তৈরি হয়
         ↓
Network Access Layer:
  Binary bits হয়ে cable/Wi-Fi দিয়ে যায়

─────── Network পার হয়ে ───────

Receiver-এর Network Access Layer:
  Bits → packet
         ↑
IP Layer:
  Header খুলে দেখে — এটা কি আমার জন্য? হ্যাঁ!
  TCP segment বের করে উপরে দেয়
         ↑
TCP Layer:
  Sequence number দেখে order ঠিক করে
  ACK পাঠায়
  পুরো data জোড়া লাগায়
         ↑
Application:
  "GET /index.html" পেলো, response পাঠায়
```

#### IP হলো "Stateless" — এটা কিছু মনে রাখে না

এটা TCP-এর সাথে IP-এর সবচেয়ে বড় পার্থক্য:

| বিষয় | IP | TCP |
|---|---|---|
| **State মনে রাখে?** | না — প্রতিটি packet আলাদা | হ্যাঁ — connection track করে |
| **Delivery guarantee** | নেই | আছে |
| **Order maintain** | নেই | আছে |
| **Error recovery** | নেই | আছে |
| **কাজের ধরন** | Just deliver করার চেষ্টা করো | Reliable connection maintain করো |

```text
IP ভাবে:
  "Packet 1 কোথায় গেছে জানি না, আমার কাজ ছিল forward করা"
  "Packet 2 আলাদা route নিয়েছে — ঠিক আছে"
  "Packet 3 হারিয়ে গেছে — আমার সমস্যা না"

TCP ভাবে:
  "Packet 3 এখনো ACK আসেনি — আবার পাঠাই"
  "Packet 2 আগে এসেছে, Packet 1 পরে — order ঠিক করি"
  "সব পেলাম, application-কে দিই"
```

#### IP Packet-এর ভেতরে আসলে কী থাকে?

```text
IP Header (20 bytes minimum):
┌────────────────────────────────────┐
│ Version (4 bits): IPv4 = 4         │
│ Header Length (4 bits)             │
│ Total Length (16 bits)             │
│ TTL (8 bits): 64, 128...           │
│ Protocol (8 bits): TCP=6, UDP=17   │
│ Header Checksum (16 bits)          │
│ Source IP (32 bits)                │
│ Destination IP (32 bits)           │
├────────────────────────────────────┤
│ Payload = TCP Segment              │
│ (যেখানে actual data আছে)          │
└────────────────────────────────────┘
```

**Protocol field** টা বিশেষ গুরুত্বপূর্ণ — এটা দেখে destination জানে payload-এর ভেতরে কী আছে। `6` মানে TCP, `17` মানে UDP, `1` মানে ICMP (ping)।

> **TCP** বলে: "আমি নিশ্চিত করবো data ঠিকঠাক পৌঁছাবে"
>
> **IP** বলে: "আমি রাস্তা খুঁজে দেবো, বাকিটা আপনার দায়"
>
> দুজন মিলে কাজ করে — TCP-র **reliability** আর IP-র **routing** একসাথে internet-কে কাজ করায়।

### What is the difference between the TCP/IP model and the OSI model?

| বৈশিষ্ট্য | OSI Model | TCP/IP Model |
|---|---|---|
| **উদ্দেশ্য** | এটি একটি থিওরেটিক্যাল গাইডলাইন বা রেফারেন্স মডেল। | এটি বাস্তবে ইন্টারনেটে ব্যবহৃত হওয়া ইমপ্লিমেন্টেশন মডেল। |
| **লেয়ার সংখ্যা** | 7টি লেয়ার থাকে। | 4টি লেয়ার থাকে (Application, Transport, Internet, Network Access)। |
| **উৎপত্তি** | ISO (International Organization for Standardization) তৈরি করেছে। | ARPANET-এর জন্য Department of Defense (DoD) তৈরি করেছে। |

**Exam trap:** TCP/IP model 4 layer (RFC 1122), কিন্তু কিছু textbook 5-layer model দেখায়। IP header-এর Protocol field: 1 = ICMP, 6 = TCP, 17 = UDP। Fragment offset 8-byte unit-এ মাপা হয় এবং reassembly হয় শুধু destination-এ। IPv4 header checksum শুধু header কভার করে।

---

## 62. How does TCP ensure reliable data transfer via packet acknowledgment and retransmission?
TCP হলো একটি Reliable বা অত্যন্ত নির্ভরযোগ্য প্রোটোকল। এটি ঠিকভাবে ডেটা পৌঁছানোর নিশ্চয়তা দিতে দুটি প্রধান পদ্ধতি ব্যবহার করে:
1. **Acknowledgment (ACK):** সেন্ডার (Sender) কোনো ডেটা প্যাকেট পাঠানোর পর রিসিভার (Receiver) সেটি ঠিকঠাক রিসিভ করলে, তার প্রমাণ হিসেবে ফিরতি একটি ছোট মেসেজ পাঠায়, যাকে ACK বলে।
2. **Retransmission:** সেন্ডার প্যাকেট পাঠানোর পর একটি টাইমার (Timer) অন করে রাখে। যদি নির্দিষ্ট সময়ের মধ্যে রিসিভারের কাছ থেকে কোনো ACK না আসে, তখন সেন্ডার ধরে নেয় যে প্যাকেটটি মাঝপথে হারিয়ে গেছে। ফলে সে স্বয়ংক্রিয়ভাবে ওই প্যাকেটটি আবার রিট্রান্সমিট বা পুনরায় পাঠায়।

### How does TCP estimate RTT and set the retransmission timeout (RTO)?

Timer খুব ছোট হলে অপ্রয়োজনীয় retransmission হয়, খুব বড় হলে loss ধরতে দেরি হয়। তাই TCP মাপা RTT থেকে RTO হিসাব করে (RFC 6298):

- **SampleRTT:** একটি segment পাঠানো থেকে তার ACK আসা পর্যন্ত মাপা সময় (একবারে একটি unACKed segment মাপা হয়)।
- **EstimatedRTT** = (1 − α) · EstimatedRTT + α · SampleRTT, α = 0.125 (EWMA — নতুন sample-এর weight কম)।
- **DevRTT** = (1 − β) · DevRTT + β · |SampleRTT − EstimatedRTT|, β = 0.25 (RTT কতটা ওঠানামা করে)।
- **RTO** = EstimatedRTT + 4 · DevRTT।
- **Initial RTO** = 1 s (RFC 6298); Linux-এ minimum RTO প্রায় 200 ms।

Worked numerical (EstimatedRTT = 100 ms, DevRTT = 10 ms ধরে; RFC 6298 অনুযায়ী DevRTT আগে পুরোনো EstimatedRTT দিয়ে update):

```text
Sample 1: SampleRTT = 120 ms
  DevRTT       = 0.75 × 10 + 0.25 × |120 − 100|     = 12.5 ms
  EstimatedRTT = 0.875 × 100 + 0.125 × 120          = 102.5 ms
  RTO          = 102.5 + 4 × 12.5                    = 152.5 ms

Sample 2: SampleRTT = 80 ms
  DevRTT       = 0.75 × 12.5 + 0.25 × |80 − 102.5|  = 15 ms
  EstimatedRTT = 0.875 × 102.5 + 0.125 × 80         = 99.6875 ms
  RTO          = 99.6875 + 4 × 15                    = 159.6875 ms

Sample 3: SampleRTT = 140 ms
  DevRTT       = 0.75 × 15 + 0.25 × |140 − 99.6875| ≈ 21.33 ms
  EstimatedRTT = 0.875 × 99.6875 + 0.125 × 140      ≈ 104.73 ms
  RTO          ≈ 104.73 + 4 × 21.33                  ≈ 190.04 ms
```

#### Karn's algorithm

- Retransmit করা segment-এর ACK এলে বোঝা যায় না সেটা প্রথম transmission-এর না retransmission-এর — তাই **retransmitted segment থেকে SampleRTT নেওয়া হয় না**।
- Timeout হলে **RTO দ্বিগুণ** হয় (exponential backoff: 1 s → 2 s → 4 s ...); নতুন (non-retransmitted) segment-এর valid ACK এলে আবার formula দিয়ে RTO হিসাব হয়।

**Exam trap:** RTO = EstimatedRTT + 4 · DevRTT (2 · বা 1 · নয়); α = 1/8, β = 1/4। Kurose-এর বইয়ে আগে EstimatedRTT update করে নতুন মান দিয়ে DevRTT হিসাব হয় — প্রশ্নে যে order দেওয়া আছে সেটাই মানতে হবে। Retransmitted segment-এর RTT বাদ (Karn), timeout-এ RTO double।

### What is the sliding window protocol in TCP?

TCP-তে প্রতিটি packet পাঠানোর পর ACK-এর জন্য অপেক্ষা করলে কী হয়?

```text
Stop-and-Wait (naive approach):
Sender:  [Seg 1] ————→
                        ←———— [ACK 1]
         [Seg 2] ————→
                        ←———— [ACK 2]
         [Seg 3] ————→
                        ←———— [ACK 3]

প্রতিবার পাঠিয়ে বসে থাকো — network বেশিরভাগ সময় খালি!
এটা অনেক ধীর ❌
```

Note: এই section-এর "ACK 1, ACK 2" textbook ARQ-এর মতো segment নম্বর দিয়ে লেখা (segment-level)। আসল TCP-তে ACK byte-level: ACK = পরের প্রত্যাশিত byte-এর sequence number।

এই সমস্যার সমাধান হলো **Sliding Window Protocol** — একসাথে অনেকগুলো packet পাঠাও, ACK-এর জন্য বসে থেকো না।

#### Sliding Window-এর মূল Idea

![Sliding window steps diagram](./sliding_window_steps.svg)

#### Window Size কীভাবে কাজ করে

Window size মানে হলো **একবারে কতটুকু unacknowledged data "in flight"-এ থাকতে পারবে**।

```text
Window size = 4 segments:

Sender এই 4টা একসাথে পাঠাতে পারে:
[Seg 1][Seg 2][Seg 3][Seg 4] → → → network-এ উড়ছে

ACK 1 এলো → window সরলো:
[Seg 2][Seg 3][Seg 4][Seg 5] → Seg 5 এখন পাঠানো যাবে

ACK 2 এলো → আবার সরলো:
[Seg 3][Seg 4][Seg 5][Seg 6] → Seg 6 পাঠানো যাবে
```

এই উদাহরণে window fixed (4 segment) ধরা হয়েছে। বাস্তবে TCP window **byte**-এ মাপা হয় এবং min(rwnd, cwnd) অনুযায়ী সারাক্ষণ বদলায়।

#### দুই ধরনের Window

TCP-তে আসলে দুটো আলাদা window কাজ করে — এই দুটো মিলিয়েই actual window size ঠিক হয়:

#### 1. Receive Window (rwnd) — Flow Control
Receiver বলে: "আমার buffer-এ এখন এতটুকু জায়গা আছে, এর বেশি পাঠিও না।"

```text
Receiver-এর buffer: 16KB
ইতিমধ্যে ভরা:       4KB
rwnd = 16 - 4 = 12KB  ← ACK-এর সাথে sender-কে জানায়

Sender সর্বোচ্চ 12KB পাঠাতে পারবে
```

#### 2. Congestion Window (cwnd) — Congestion Control
Sender নিজে নিজে ঠিক করে: "network কতটুকু সামলাতে পারবে?"

```text
Actual window = min(rwnd, cwnd)

rwnd = 12KB (receiver বলেছে)
cwnd = 8KB  (sender মনে করে network এতটুকু নিতে পারবে)
→ Actual window = 8KB
```

#### Congestion Control — Window কীভাবে বাড়ে-কমে

TCP চালু হলে সাথে সাথে বড় window দিয়ে শুরু করে না — ধীরে ধীরে বাড়ায়।

#### Slow Start
```text
শুরুতে cwnd = 1 segment (classic; এখন default সাধারণত 10 MSS, RFC 6928)
প্রতিটি ACK-এ cwnd +1 MSS বাড়ে → ফলে প্রতি RTT-তে cwnd দ্বিগুণ হয়:

Round 1: cwnd = 1  → 1 segment পাঠায়
Round 2: cwnd = 2  → 2 segment পাঠায়
Round 3: cwnd = 4  → 4 segment পাঠায়
Round 4: cwnd = 8  → 8 segment পাঠায়
         (exponential growth!)
```

#### Congestion Avoidance (Threshold পার হলে)
```text
ssthresh = 16 (slow start threshold) পার হলে:
ধীরে বাড়ে — প্রতি round-এ +1:

cwnd = 17, 18, 19... (linear growth)
```

#### Packet Loss হলে
```text
Timeout হলে (Tahoe ও Reno দুটোতেই):
  ssthresh = cwnd / 2
  cwnd = 1 (আবার শুরু থেকে!)

3 duplicate ACK পেলে (Fast Retransmit + Fast Recovery, TCP Reno):
  ssthresh = cwnd / 2
  cwnd = ssthresh (অতটা কমে না)
```

#### cwnd, ssthresh ও AIMD

- **cwnd (congestion window):** sender নিজে network-এর অবস্থা অনুমান করে যতটুকু unACKed data in flight রাখতে পারে।
- **ssthresh (slow start threshold):** cwnd ssthresh-এর নিচে থাকলে slow start (প্রতি RTT-তে দ্বিগুণ); ssthresh-এ পৌঁছালে congestion avoidance (প্রতি RTT-তে +1 MSS)।
- **AIMD (Additive Increase, Multiplicative Decrease):** loss না হলে linear বাড়াও (+1 MSS/RTT), loss হলে গুণ করে কমাও (Reno-তে অর্ধেক)। একাধিক flow একই link share করলে AIMD fairness আনে।
- **Effective window = min(cwnd, rwnd)**।

#### TCP Tahoe vs Reno

| Event | TCP Tahoe | TCP Reno |
|---|---|---|
| Timeout | ssthresh = cwnd/2, cwnd = 1 MSS, slow start | একই |
| 3 duplicate ACK | Fast retransmit, তারপর ssthresh = cwnd/2, cwnd = 1 MSS, slow start | Fast retransmit + **fast recovery**: ssthresh = cwnd/2, cwnd = ssthresh (+3 MSS), তারপর linear |

Worked example (unit = MSS, initial cwnd = 1, ssthresh = 16):

```text
RTT:   1  2  3  4  5   6   7   8   9
cwnd:  1  2  4  8  16  17  18  19  20   (1–5 slow start, 6+ congestion avoidance)

cwnd = 20-এ 3 duplicate ACK:
  Reno:  ssthresh = 10, cwnd = 10 → 11, 12, 13 ... (linear)
  Tahoe: ssthresh = 10, cwnd = 1  → 2, 4, 8, 10, 11 ... (আবার slow start)
cwnd = 20-এ timeout (দুটোতেই): ssthresh = 10, cwnd = 1 → slow start
```

#### Error হলে কী হয় — দুটো Strategy

#### Go-Back-N
```text
Seg 1 → ✅
Seg 2 → ✅
Seg 3 → ❌ হারিয়ে গেছে!
Seg 4 → ✅ (কিন্তু discard — order মানতে হবে)
Seg 5 → ✅ (কিন্তু discard)

Sender-কে Seg 3, 4, 5 আবার পাঠাতে হবে
→ অনেক wasteful কিন্তু simple
```

#### Selective Repeat (TCP এর কাছাকাছি)
```text
Seg 1 → ✅
Seg 2 → ✅
Seg 3 → ❌ হারিয়ে গেছে!
Seg 4 → ✅ buffer-এ রেখে দাও
Seg 5 → ✅ buffer-এ রেখে দাও

শুধু Seg 3 আবার পাঠাও (SACK — Selective ACK)
→ দক্ষ, কম retransmission
```

TCP pure Selective Repeat নয়: TCP-র মূল ACK cumulative (Go-Back-N-এর মতো), কিন্তু receiver সাধারণত out-of-order data buffer করে, এবং **SACK option** (RFC 2018) থাকলে sender শুধু হারানো অংশ পাঠায়। অর্থাৎ TCP একটি hybrid।

#### Stop-and-Wait vs Sliding Window — পার্থক্য

```text
Stop-and-Wait (window=1):
Time: |--Seg1--|--wait--|--Seg2--|--wait--|--Seg3--|
      Network বেশিরভাগ সময় idle

Sliding Window (window=4):
Time: |--Seg1-Seg2-Seg3-Seg4--|--Seg5-Seg6-Seg7-Seg8--|
      Network সবসময় ব্যস্ত → throughput অনেক বেশি
```

#### Bandwidth-Delay Product — Window কতটা বড় হওয়া উচিত?

Optimal window size বের করার একটা সহজ formula আছে:

```text
Bandwidth = 100 Mbps
Round Trip Time (RTT) = 100ms

Optimal window = 100 Mbps × 100ms = 10 Mb = 1.25 MB

মানে network সবসময় ব্যস্ত রাখতে
in-flight-এ সর্বদা 1.25MB data থাকা উচিত।

Window এর চেয়ে ছোট হলে: network খালি থাকে, ধীর
Window এর চেয়ে বড় হলে: congestion, packet loss
```

#### Throughput = window / RTT ও window scaling (worked numerical)

```text
Max throughput ≈ window / RTT

TCP header-এর window field 16 bit → scaling ছাড়া max window = 65,535 bytes
RTT = 100 ms হলে: 65,535 / 0.1 = 655,350 B/s ≈ 5.24 Mbps (link যত দ্রুতই হোক)

উপরের link-এর BDP = 1,250,000 bytes → 65,535 bytes window যথেষ্ট নয়

Window scale option (RFC 7323): window = 16-bit value × 2^shift (shift সর্বোচ্চ 14)
1,250,000 / 65,535 ≈ 19.07 → 2^shift ≥ 19.07 → shift = 5
shift 5: 65,535 × 32 = 2,097,120 bytes ≥ 1.25 MB ✅
shift 4: 65,535 × 16 = 1,048,560 bytes, 1.25 MB-এর কম ❌
```

Window scale option শুধু SYN segment-এ negotiate হয়।

> Sliding Window হলো highway-তে গাড়ি চালানোর মতো।
>
> Stop-and-Wait = একটা গাড়ি পাঠাও, destination-এ পৌঁছানোর confirm পেলে পরেরটা পাঠাও। Highway বেশিরভাগ সময় ফাঁকা।
>
> Sliding Window = 4টা গাড়ি একসাথে পাঠাও। প্রথমটার confirm পেলে 5ম গাড়ি রওনা দাও। Highway সবসময় ভরা, কোনো সময় নষ্ট নেই।

### What is TCP slow start and how does it affect initial connection speed?
**TCP Slow Start** হলো নেটওয়ার্কের কনজেশন (Congestion) বা যানজট এড়ানোর একটি অ্যালগরিদম।
- যখন একটি নতুন TCP কানেকশন শুরু হয়, তখন সেন্ডার জানে না যে নেটওয়ার্কের স্পিড কতটুকু। তাই সে প্রথমে খুব কম পরিমাণ (যেমন একটি) ডাটা প্যাকেট পাঠায়।
- এর ফিডব্যাক ঠিকঠাক এলে সে প্রতি RTT-তে স্পিড দ্বিগুণ করে (2টি, তারপর 4টি, 8টি.. এভাবে)। অর্থাৎ শুরুটা হয় ধীরগতিতে (Slow Start) এবং ধীরে ধীরে স্পিড বাড়ে। এ কারণেই কোনো বড় ফাইল ডাউনলোডের শুরুতে স্পিড কম থাকে এবং কয়েক সেকেন্ড পর তা ফুল স্পিডে ওঠে।

**Exam trap:** TCP sequence number byte গোনে, segment নয়; ACK = পরের প্রত্যাশিত byte। Slow start-এ cwnd প্রতি RTT-তে দ্বিগুণ হয় (প্রতি ACK-এ +1 MSS)। Window scaling ছাড়া max window 65,535 byte। Go-Back-N window সর্বোচ্চ 2^m − 1, Selective Repeat 2^(m−1)। Tahoe-তে fast recovery নেই, Reno-তে আছে।

---

## 63. What is the role of IP in addressing and routing data packets across networks?

```text
আপনি google.com-এ request পাঠালে:
  IP ছাড়া: "কোথায় যাবো?" — কেউ জানে না
  IP দিয়ে: "142.250.80.46-এ যাও" — সুনির্দিষ্ট ঠিকানা

IP হলো internet-এর postal system —
ঠিকানা ছাড়া চিঠি যেমন পৌঁছায় না,
IP ছাড়া packet-ও পৌঁছায় না।
```

### Part 1: Addressing — প্রতিটি Device-এর পরিচয়

#### IP Address-এর গঠন (IPv4)

```text
IP Address: 192  .  168  .   1  .   5
             ↑       ↑       ↑      ↑
           8 bit   8 bit   8 bit  8 bit  = 32 bit মোট

প্রতিটি অংশ: 0–255
মানে: 0.0.0.0 থেকে 255.255.255.255
```

IP address-এর দুটো অংশ থাকে — **Network part** আর **Host part**:

```text
192.168.1.5  with subnet mask 255.255.255.0

Network part: 192.168.1   ← কোন network-এ আছেন
Host part:    .5          ← সেই network-এ কোন device

Analogy:
  192.168.1  = ঢাকার মিরপুর এলাকা
  .5         = মিরপুরের 5 নম্বর বাড়ি
```

#### Public vs Private IP
![public private ip diagram](./public_vs_private_ip.svg)

```text
Private IP ranges (শুধু local network-এ):
  10.0.0.0    – 10.255.255.255
  172.16.0.0  – 172.31.255.255
  192.168.0.0 – 192.168.255.255

Public IP: globally unique — internet-এ দেখা যায়
Private IP: locally unique — শুধু নিজের network-এ
```

### Part 2: Subnetting — Network ভাগ করা

IP address শুধু device চেনায় না — **কোন network-এ আছে** সেটাও বলে। এটা করে **subnet mask** দিয়ে।

```text
IP:          192.168.1.5
Subnet mask: 255.255.255.0  (বা /24 notation-এ)

Binary-এ:
IP:   11000000.10101000.00000001.00000101
Mask: 11111111.11111111.11111111.00000000
                                 ↑
                          এখানের পর থেকে host part

Network: 192.168.1.0
Host:    .5

এই network-এ থাকতে পারে: 192.168.1.1 – 192.168.1.254
মোট: 254টি host
```

### Part 3: Routing — Packet কীভাবে পথ খোঁজে

Routing হলো IP-এর সবচেয়ে জটিল কাজ। একটা packet তার destination-এ পৌঁছানোর আগে অনেক router পার হয়।

#### Routing Table — Router-এর মানচিত্র

প্রতিটি router-এর একটা **routing table** থাকে — এটা দেখে সে সিদ্ধান্ত নেয় packet কোথায় পাঠাবে:

```text
Router-এর Routing Table:
┌─────────────────┬───────────────┬────────────┬───────────┐
│ Destination     │ Subnet Mask   │ Next Hop   │ Interface │
├─────────────────┼───────────────┼────────────┼───────────┤
│ 192.168.1.0     │ /24           │ directly   │ eth0      │
│ 10.0.0.0        │ /8            │ 203.1.1.1  │ eth1      │
│ 172.16.0.0      │ /16           │ 203.1.1.2  │ eth1      │
│ 0.0.0.0         │ /0 (default)  │ 103.45.1.1 │ eth2      │
└─────────────────┴───────────────┴────────────┴───────────┘

Packet আসলো destination: 10.5.3.2
→ 10.0.0.0/8 match করে → 203.1.1.1-এ পাঠাও
```

**Default route (0.0.0.0/0)** = "অন্য কোনো rule না মিললে এখানে পাঠাও" — এটা হলো gateway of last resort।

### Routing-এর পুরো যাত্রা — Hop by Hop
![route journey](./ip_routing_full_journey.svg)

### দুই ধরনের Routing Protocol

Router কীভাবে তার routing table তৈরি করে? দুটো উপায়:

#### Static Routing
```text
Admin নিজে manually route লেখে:
  "192.168.2.0/24 network-এর জন্য 10.0.0.1-এ পাঠাও"

সুবিধা: সহজ, predictable
অসুবিধা: network বদলালে manually update করতে হয়
ব্যবহার: ছোট network, simple topology
```

#### Dynamic Routing
Router গুলো নিজে নিজে অন্য router-এর সাথে কথা বলে route শেখে:

```text
OSPF (Open Shortest Path First):
  একই organization-এর মধ্যে
  প্রতিটি router নিজের link-এর state (LSA) flood করে, সবাই পুরো network map বানায় (link state)
  সবচেয়ে কম cost-এর path বেছে নেয়

BGP (Border Gateway Protocol):
  Internet-এর backbone protocol
  ISP থেকে ISP-এ route শেখায়
  "Dhaka Telecom → BTCL → Global IX → Google"
  বিভিন্ন AS-এর border router গুলো BGP দিয়ে কথা বলে (AS-এর ভেতরে চলে OSPF/IS-IS)
```

### Longest Prefix Match — Router কোন Route বেছে নেয়?

একাধিক route match করলে **সবচেয়ে specific** (longest prefix) route বেছে নেওয়া হয়:

```text
Routing Table:
  10.0.0.0/8     → Router A
  10.5.0.0/16    → Router B
  10.5.3.0/24    → Router C
  0.0.0.0/0      → Router D (default)

Packet destination: 10.5.3.7

Matches:
  10.0.0.0/8   ✅ (8-bit match)
  10.5.0.0/16  ✅ (16-bit match)
  10.5.3.0/24  ✅ (24-bit match) ← সবচেয়ে specific!
  0.0.0.0/0    ✅ (সবসময় match)

Winner: 10.5.3.0/24 → Router C পাঠাও
```

### IP Packet Header — ভেতরে কী থাকে

```text
 0       4       8      16             32 bits
 ┌───────┬───────┬───────────────────────┐
 │Version│  IHL  │  TOS  │ Total Length  │
 ├───────┴───────┼───────┴───────────────┤
 │ Identification│Flags  │ Fragment Offset│
 ├───────────────┼───────┴───────────────┤
 │      TTL      │Protocol│Header Checksum│
 ├───────────────┴────────────────────────┤
 │           Source IP Address            │
 ├────────────────────────────────────────┤
 │        Destination IP Address          │
 ├────────────────────────────────────────┤
 │              Payload (TCP/UDP)         │
 └────────────────────────────────────────┘

গুরুত্বপূর্ণ fields:
  TTL      → loop prevention
  Protocol → 6=TCP, 17=UDP, 1=ICMP
  Src IP   → কোথা থেকে এসেছে
  Dst IP   → কোথায় যাবে
```

#### IP "Best Effort" — এর মানে কী?

IP কোনো guarantee দেয় না:

```text
❌ Packet deliver হবেই — guarantee নেই
❌ Order ঠিক থাকবে — নেই
❌ Duplicate হবে না — নেই
❌ কতক্ষণ লাগবে — নেই

✅ চেষ্টা করবে deliver করতে
✅ TTL দিয়ে infinite loop রোধ করবে
✅ Checksum দিয়ে header corruption ধরবে
```

বাকি সব guarantee — order, reliability, error recovery — এগুলো TCP-এর কাজ। IP শুধু packet-কে সঠিক জায়গায় নিয়ে যাওয়ার চেষ্টা করে।

> IP-এর দুটোই কাজ আসলে একটাই লক্ষ্যে:
>
> **Addressing** = "আপনার নাম-ঠিকানা কী?" — প্রতিটি device-কে unique পরিচয় দেওয়া
>
> **Routing** = "সেই ঠিকানায় কীভাবে যাবো?" — hop by hop সঠিক পথ খোঁজা
>
> এই দুটো মিলেই IP পুরো internet-কে একটা connected network বানায় — যেখানে Bangladesh-এর একটা phone America-র একটা server-এর সাথে কথা বলতে পারে।

### What is the difference between static routing and dynamic routing?
```text
Static Routing  = GPS ছাড়া পুরনো map দেখে গাড়ি চালানো
                  রাস্তা বন্ধ হলে নিজেই আটকে যাবে

Dynamic Routing = Real-time GPS (Google Maps)
                  যানজট হলে নিজেই alternative route খোঁজে নেয়
```

#### Static Routing কী?

Network admin **manually** প্রতিটি route লিখে দেয়। Router নিজে থেকে কিছু শেখে না।

```text
Network admin manually configure করে:
ip route 192.168.2.0/24 via 10.0.0.1
ip route 172.16.0.0/16  via 10.0.0.2
ip route 0.0.0.0/0      via 203.1.1.1

Router শুধু এই fixed rules মেনে চলে।
নতুন network যোগ হলে → admin আবার manually লিখবে
কোনো link down হলে → router জানে না, ঐ route-ই try করে
```

#### Dynamic Routing কী?

Router গুলো **নিজেরা নিজেরা কথা বলে** route শেখে এবং network পরিবর্তন হলে automatically update করে।

```text
Router A → Router B-কে বলে: "আমার কাছে 192.168.1.0/24 আছে"
Router B → Router C-কে বলে: "A-এর মাধ্যমে 192.168.1.0/24 যাওয়া যায়"
Router C → শিখলো: "192.168.1.0/24 পেতে হলে B-তে পাঠাও"

কোনো link হঠাৎ down হলে:
Router গুলো নিজেরাই নতুন route খুঁজে নেয় — admin লাগে না
```

![static vs dynamic routing](./static_vs_dynamic_routing.svg)

- **Static Routing:** ডাটা কোন পথে যাবে, তা নেটওয়ার্ক অ্যাডমিনিস্ট্রেটর ম্যানুয়ালি রাউটারে কনফিগার করে দেন। পথ নষ্ট হলে অটোমেটিক অন্য পথ খুঁজে পায় না। ছোট নেটওয়ার্কে ভালো।
- **Dynamic Routing:** রাউটারগুলো নিজেরাই বিভিন্ন প্রোটোকল ব্যবহার করে অটোমেটিক্যালি নেটওয়ার্কের অবস্থা, স্পিড, এবং ট্রাফিক হিসাব করে বেস্ট পথ খুঁজে নেয়। একটি পথ ডাউন হলে সে নিজেই বিকল্প পথ বেছে নেয়। বড় নেটওয়ার্ক বা ইন্টারনেটে এটিই ব্যবহৃত হয়।

### What is OSPF and BGP, and where are they used?

```text
OSPF = একটা organization-এর ভেতরের routing
       (আপনার অফিসের সব router নিজেরা কথা বলে)

BGP  = পৃথিবীর সব organization-এর মধ্যে routing
       (Grameenphone, Google, AT&T একে অপরকে route জানায়)
```

এই পার্থক্যটাকে বলে **IGP vs EGP**:
- **IGP** (Interior Gateway Protocol) → একটা AS-এর ভেতরে → OSPF
- **EGP** (Exterior Gateway Protocol) → AS-এর বাইরে → BGP

**AS (Autonomous System)** মানে একটা organization-এর পুরো network যেটা একজনের control-এ।

---

#### Part 1: OSPF বিস্তারিত
![ospf_link_state_diagram diagram](./ospf_link_state_diagram.svg)

#### OSPF কীভাবে কাজ করে — ধাপে ধাপে

**ধাপ 1: Neighbor Discovery**
```text
Router চালু হলে সে "Hello" packet multicast করে (224.0.0.5, AllSPFRouters):
"আমি Router A, আমার IP 10.0.0.1, কে আছো পাশে?"

প্রতিবেশী router Hello-র reply দেয়:
"আমি Router B — চলো Neighbor হই"

Hello packet প্রতি 10 seconds-এ পাঠায় (broadcast ও point-to-point network-এ default)
40 seconds Hello না পেলে → neighbor dead ধরা হয়
```

**ধাপ 2: LSA Exchange (Link State Advertisement)**
```text
প্রতিটি router তার নিজের link-এর তথ্য পাঠায়:
Router A বলে: "আমার সাথে B আছে (cost 10), C আছে (cost 5)"
Router B বলে: "আমার সাথে A আছে (cost 10), D আছে (cost 3)"

এই তথ্যগুলো সব router-এ flood হয়
→ প্রতিটি router পুরো network-এর map পায়
এই map-কে বলে LSDB (Link State Database)
```

**ধাপ 3: Dijkstra's Algorithm**
```text
প্রতিটি router নিজে LSDB দেখে
Dijkstra চালায় → shortest path tree বের করে
Routing table তৈরি হয়

A থেকে E যাওয়ার সব path:
  A→B→D→E = 10+3+2 = 15
  A→C→D→E = 5+8+2  = 15
  A→B→C→D→E = অনেক বেশি

দুটো tie → load balance করা যায়!
```

**ধাপ 4: Link Failure হলে**
```text
B-D link হঠাৎ down:
  B সাথে সাথে নতুন LSA flood করে:
  "B-D link আর নেই!"

সব router নতুন তথ্য পেলো
নতুন Dijkstra চালালো
নতুন routing table: A→E এর জন্য A→C→D→E
~সেকেন্ডের মধ্যে converge!
```

#### OSPF Area — বড় Network-কে ভাগ করা

```text
বড় network-এ সব router-এ সব LSA flood করলে:
  → অনেক CPU খরচ
  → অনেক bandwidth নষ্ট

সমাধান: Area দিয়ে ভাগ করো

Area 0 (Backbone):  সব Area-র hub
Area 1:             একটা department
Area 2:             আরেকটা department

Area 1-এর LSA শুধু Area 1-এ flood হয়
Area 0 শুধু summary জানে — details না
→ CPU ও bandwidth অনেক কম লাগে
```

---

#### Part 2: BGP বিস্তারিত

BGP হলো internet-এর **language** — যার মাধ্যমে পৃথিবীর সব ISP ও organization একে অপরকে route জানায়।

#### Autonomous System (AS) কী?

```text
AS = একটা organization-এর পুরো network
     যেটা তারা নিজেরা control করে

AS Number (ASN) দিয়ে চেনা যায়:
  Google:      AS15169
  Cloudflare:  AS13335
  BTCL:        AS17494

প্রতিটি AS-এর ভেতরে OSPF/RIP চলে
AS-এর বাইরে BGP চলে
```
![bgp_autonomous_systems diagram](./bgp_autonomous_systems.svg)

#### BGP কীভাবে কাজ করে

**ধাপ 1: TCP Connection স্থাপন**
```text
BGP router প্রথমে TCP port 179-এ connect করে
(OSPF multicast, BGP TCP — এটাই পার্থক্য)

Router A → Router B: TCP SYN (port 179)
Connection হলে → BGP session শুরু
```

**ধাপ 2: Route Advertisement**
```text
Google (AS15169) বলে:
"আমার কাছে 142.250.0.0/16 আছে
AS Path: [15169]"

AT&T (AS7018) শুনলো, নিজের AS যোগ করে forward করলো:
"142.250.0.0/16 পেতে হলে আমার দিয়ে যাও
AS Path: [7018, 15169]"

India Transit (AS4755) আবার forward করলো:
AS Path: [4755, 7018, 15169]

Bangladesh ISP শিখলো:
"Google-এ যেতে হলে: 4755→7018→15169"
```

**ধাপ 3: AS Path Loop Prevention**
```text
BGP loop detect করে AS Path দিয়ে:

Router নিজের AS number পথে দেখলে:
"এই route আমার কাছ থেকেই এসেছে — loop!"
→ Route বাতিল করে

এটি BGP-র নিজস্ব loop prevention (AS_PATH দেখে);
IP-র TTL বা OSPF-এর সাথে এর সম্পর্ক নেই
```

#### BGP Best Path Selection

BGP shortest path দেখে না — অনেক কিছু দেখে:

```text
BGP decision process (উপর থেকে নিচে):

1. Weight (Cisco specific)     → বেশি = ভালো
2. Local Preference            → বেশি = ভালো
3. Locally originated?         → নিজের route = ভালো
4. AS Path length              → কম hop = ভালো
5. Origin type                 → IGP > EGP > incomplete
6. MED (metric)                → কম = ভালো
7. eBGP over iBGP              → external = ভালো
8. Lowest IGP metric to next hop → কাছের exit = ভালো
9. Oldest eBGP route           → পুরোনো (stable) = ভালো
10. Router ID                  → কম = tiebreaker

Business policy এখানে অনেক গুরুত্বপূর্ণ:
"আমার competitor-এর AS দিয়ে traffic যাবে না"
→ Local Preference কমিয়ে সেই route avoid করা হয়
```

#### কোথায় কোনটা ব্যবহার হয়?

```text
University of Dhaka campus:
  ভেতরে: OSPF
  (সব building-এর router একে অপরের সাথে OSPF)
  বাইরে: BGP
  (BTCL বা GP-এর সাথে BGP peering)

Google-এর network:
  ভেতরে: IS-IS (OSPF-এর alternative, বড় scale-এ ভালো)
  বাইরে: BGP (সব ISP-এর সাথে)

আপনার বাড়ির router:
  ভেতরে: Static route
  বাইরে: ISP-এর দিকে শুধু একটি default route
  (BGP নয়; BGP চলে ISP-এর নিজের border router-এ)
```

> **OSPF** = অফিসের ভেতরের intercom system
> সবাই সবার সাথে কথা বলে, shortest path জানে, কেউ কথা না বললে বুঝে সে চলে গেছে
>
> **BGP** = দেশের মধ্যে diplomatic communication
> প্রতিটি দেশ (AS) নিজের নিয়মে চলে, শুধু border-এ কথা হয়, শুধু shortest না — political policy-ও মানে

- **OSPF (Open Shortest Path First):** এটি একটি ইন্টারনাল (IGP) ডাইনামিক রাউটিং প্রটোকল, যা একটি নির্দিষ্ট প্রতিষ্ঠান বা লোকাল নেটওয়ার্কের ভেতরে (যেমন একটি ভার্সিটি ক্যাম্পাস বা কর্পোরেট অফিস) রাউটারগুলোর মাঝে ডেটা পাঠানোর সবচেয়ে দ্রুততম বা শর্টেস্ট পাথ খুঁজে বের করতে ব্যবহৃত হয়।
- **BGP (Border Gateway Protocol):** এটি এক্সটার্নাল (EGP) রাউটিং প্রটোকল। এটি পুরো ইন্টারনেটের "GPS" সিস্টেম হিসেবে কাজ করে। BGP বিশ্বের বড় বড় ISP এবং ডেটা সেন্টারগুলোর মাঝে ডেটা রাউট করতে কাজ করে। যখন ফেসবুক বা গুগলের গ্লোবাল নেটওয়ার্ক ডাউন হয়, তখন সাধারণত এই BGP error-কেই দায়ী করা হয়।

**Exam trap:** Router longest prefix match দিয়ে route বাছে। TTL কমায় router, host নয়। OSPF = link state (IP protocol 89, Hello multicast), BGP = path vector (TCP 179)। Private range 172.16.0.0/12 শেষ হয় 172.31.255.255-এ।

---

## 64. What are ports and sockets in TCP/IP communication?

```mermaid
flowchart LR
    C[Client socket 10.0.0.5:53000] -->|TCP connection| S[Server socket 203.0.113.10:443]
    S --> P[HTTPS server process]
    C2[Another client 10.0.0.8:53000] --> S
```
ইন্টারনেটে ডাটা ট্রান্সফারের জন্য পোর্ট এবং সকেট অত্যন্ত গুরুত্বপূর্ণ কনসেপ্ট:
- **Port:** আইপি অ্যাড্রেস দিয়ে আপনি একটি বাড়িতে পৌঁছাতে পারবেন, কিন্তু সেই বাড়ির কোন দরজায় যাবেন, তা নির্ধারণ করে পোর্ট। একটি আইপিতে অনেকগুলো পোর্ট (0 থেকে 65,535) থাকে, যা কম্পিউটারের ভেতরের নির্দিষ্ট সার্ভিস বা অ্যাপ্লিকেশনের প্রবেশদ্বার হিসেবে কাজ করে। (যেমন HTTP এর জন্য 80, HTTPS এর জন্য 443)।
- **Socket:** সকেট হলো IP অ্যাড্রেস এবং পোর্ট নাম্বারের সমন্বয় (যেমন `192.168.1.1:80`)। এটি দুটি কম্পিউটারের মধ্যে যোগাযোগ স্থাপনকারী একটি লজিক্যাল শেষ প্রান্ত বা এন্ডপয়েন্ট (Endpoint)।

### What are well-known ports and ephemeral ports?
- **Well-known Ports:** পোর্ট নাম্বার 0 থেকে 1023 পর্যন্ত পোর্টগুলোকে ওয়েল-নোন পোর্ট বলা হয়। এগুলো সিস্টেম বা গ্লোবালি পরিচিত সার্ভিসগুলোর জন্য রিজার্ভ করা থাকে। (যেমন: FTP-21, SSH-22, DNS-53, HTTP-80)।
- **Ephemeral Ports:** এগুলোকে ডায়নামিক বা ক্ষণস্থায়ী পোর্ট বলা হয় (সাধারণত 49152 থেকে 65535 পর্যন্ত)। ক্লায়েন্ট যখন কোনো সার্ভারে রিকোয়েস্ট করে, তখন ক্লায়েন্ট বা ইউজার ডিভাইসের ওএস (OS) ওই সেশনের জন্য সাময়িকভাবে একটি র‍্যান্ডম এফিমেরাল পোর্ট খুলে দেয় এবং কাজ শেষে তা বন্ধ করে দেয়।

### What is a socket and how is one created programmatically?
সকেট হলো একটি প্রোগ্রামিং ইন্টারফেস বা API, যা দিয়ে অপারেটিং সিস্টেম নেটওয়ার্ক কমিউনিকেশন হ্যান্ডেল করে।
- প্রোগ্রামিংয়ে সকেট তৈরি করতে (যেমন পাইথনে) `socket()` ফাংশন কল করতে হয়। এরপর সার্ভারে সেটিকে `bind()` করে নির্দিষ্ট পোর্টে লিসেন (`listen()`) করানো হয় এবং `accept()` দিয়ে প্রতিটি নতুন ক্লায়েন্ট কানেকশন গ্রহণ করা হয় (socket → bind → listen → accept), আর ক্লায়েন্টের ক্ষেত্রে সেটিতে সার্ভারের আইপি ও পোর্ট দিয়ে `connect()` করতে হয়।

### Why do we need ports in TCP/IP communication?
কম্পিউটার একসাথে অনেকগুলো কাজ করে। আপনি একই সাথে ব্রাউজার দিয়ে ওয়েব সার্ফিং করছেন, আবার স্পটিফাইতে গান শুনছেন, আবার গেম খেলছেন। যখন বাইরে থেকে ডাটা কম্পিউটারে আসে, তখন কম্পিউটারকে বুঝতে হবে এই ডেটা কোন অ্যাপ্লিকেশনের জন্য এসেছে। পোর্ট নাম্বারগুলো দেখেই কম্পিউটার সঠিক ডেটাকে সঠিক অ্যাপ্লিকেশনের কাছে পৌঁছে দেয়। পোর্ট না থাকলে ইন্টারনেটে মাল্টিটাস্কিং করা সমস্যা হতো।

### What is the difference between a port and a socket?
- **Port (পোর্ট):** এটি একটি লজিক্যাল নাম্বার, যা কম্পিউটারের একটি নির্দিষ্ট সার্ভিস বা প্রসেসকে আইডেন্টিফাই করে।
- **Socket (সকেট):** সকেট হচ্ছে পুরো কানেকশনের একটা ঠিকানা এবং অবজেক্ট। এটি IP Address এবং Port Number এর মিশ্রণ।

### Can two different processes listen on the same port? Why or why not?
**না**, সাধারণ অবস্থায় দুটি ভিন্ন প্রসেস বা অ্যাপ্লিকেশন একই আইপি অ্যাড্রেস এবং একই পোর্টে লিসেন (listen) করতে পারে না।
- কারণ বাইরে থেকে যখন ওই পোর্টে ডাটা আসবে, তখন অপারেটিং সিস্টেম কনফিউজড হয়ে যাবে যে ডেটাটি কোন প্রসেসকে দেবে।
- তবে কিছু বিশেষ কনফিগারেশনে (যেমন `SO_REUSEPORT` ফ্ল্যাগ ব্যবহার করে মাল্টি-প্রসেসর আর্কিটেকচারে যেমন Nginx এর ওয়ার্কার প্রসেসগুলো) একই পোর্টে লিসেন করানো সম্ভব ট্রাফিক ডিস্ট্রিবিউশনের জন্য।

**Exam trap:** Port 16 bit, তাই সর্বোচ্চ 65535। Well-known 0–1023, registered 1024–49151, dynamic/ephemeral 49152–65535 (IANA)। TCP ও UDP একই port number একসাথে ব্যবহার করতে পারে।

---

## 65. What are the three-way handshake, packet loss, and routing tables?
TCP তার কানেকশন, ডাটা ট্রান্সফার এবং পাথ সিলেকশনের জন্য কিছু গুরুত্বপূর্ণ মেকানিজম ব্যবহার করে:
- **Three-Way Handshake:** ক্লায়েন্ট এবং সার্ভারের মধ্যে ডেটা আদান প্রদানের আগে তারা একে অপরের সাথে পরিচিত হতে এবং প্যারামিটার ঠিক করতে যে তিনটি মেসেজ (SYN, SYN-ACK, ACK) আদান প্রদান করে, সেটিই থ্রি-ওয়ে হ্যান্ডশেক। এটি TCP-র reliable কানেকশন স্টাবলিশ করে (দুই পক্ষের sequence number synchronize হয়); এটি কোনো security বা encryption দেয় না।
- **Packet Loss:** ইন্টারনেটের রাউটারগুলো যখন অতিরিক্ত ট্রাফিকের কারণে ওভারলোডেড হয়ে যায় তখন তারা কিছু প্যাকেজ বাদ দিয়ে বা ড্রপ করে দেয়। এটিকে প্যাকেট লস বলে, যা TCP ঠিকমতো রিকভার করে নেয়। Congestion ছাড়াও wireless interference বা bit error (checksum fail হলে drop) থেকেও loss হয়।
- **Routing Table:** এটি হলো একটি ম্যাপ বা ডিরেক্টরি, যা প্রতিটি রাউটারের ভেতরে সেভ করা থাকে। রাউটার প্যাকেট রিসিভ করার পর এই টেবিল দেখে সিদ্ধান্ত নেয় যে প্যাকেটটি কোন নির্দিষ্ট পথে বা পোর্টে ফরওয়ার্ড করতে হবে।

### How does TCP detect and handle packet loss?
TCP প্রতিটি পাঠানো প্যাকেটে একটি সিকোয়েন্স নাম্বার (Sequence Number) বসিয়ে দেয়।
- যখন রিসিভার ডেটা রিসিভ করে, সে একটি নির্দিষ্ট সিকোয়েন্স নাম্বারের একনলেজমেন্ট (ACK) ফেরত পাঠায়।
- যদি সেন্ডার নির্দিষ্ট সময়ের মধ্যে (Retransmission Timeout) কোনো প্যাকেটের ACK না পায়, অথবা যদি সে পর পর একই নাম্বারের তিনটা ডুপ্লিকেট ACK (Duplicate ACK) রিসিভ করে, তখন সে বুঝতে পারে যে ওই প্যাকেটটা ড্রপ হয়েছে বা হারিয়ে গেছে।
- তখন সেন্ডার স্বয়ংক্রিয়ভাবে শুধু সেই হারানো প্যাকেটটিকে পুনরায় পাঠিয়ে দেয়: timeout-এর ক্ষেত্রে RTO-ভিত্তিক retransmission, আর 3 duplicate ACK-এর ক্ষেত্রে timeout-এর অপেক্ষা না করে **Fast Retransmit**।

### What is a routing table and how is it built?
**Routing Table** হলো ডেটা ফরওয়ার্ডিং এর ফর্মুলা শিট বা রুলবুক। এতে বিভিন্ন গন্তব্যের IP Network, Subnet Mask এবং লজিক্যাল গেটওয়ের ঠিকানা থাকে।
- এটি তৈরি হতে পারে **ম্যানুয়ালি (Static Routing)**: যেখানে নেটওয়ার্ক এডমিন নিজে হাতে বসে টেবিল ডাটা এন্ট্রি করে দেন।
- অথবা এটি তৈরি হতে পারে **অটোমেটিক্যালি (Dynamic Routing)**: যেখানে OSPF বা BGP এর মতো প্রোটোকলগুলো রাউটারকে শেখায় ওর আশেপাশের ডিভাইসগুলোর আইপি এবং পাথ, আর রাউটার নিজেই নিজের টেবিল বিল্ড এবং আপডেট করে।

**Exam trap:** 3-way handshake security দেয় না; half-open connection-এর কারণে SYN flood attack সম্ভব। Fast retransmit-এর trigger 3 duplicate ACK, timeout নয়।

---

## 66. How do firewalls use TCP/IP to protect networks?

```mermaid
flowchart LR
    Packet[Packet] --> L34{Network firewall<br/>IP, port, protocol, state}
    L34 -->|allowed web traffic| WAF{WAF<br/>HTTP method, path, body}
    L34 -->|denied| Drop[Drop]
    WAF -->|safe request| App[Application]
    WAF -->|SQLi or XSS pattern| Block[Block and log]
```
**Firewall (ফায়ারওয়াল)** হলো একটি নেটওয়ার্ক সিকিউরিটি সিস্টেম, যা incoming (Incoming) এবং outgoing (Outgoing) ট্রাফিক মনিটর এবং নিয়ন্ত্রণ করে।
- ফায়ারওয়াল TCP/IP লেয়ারের তথ্যগুলো (যেমন: সোর্স আইপি, ডেস্টিনেশন আইপি, সোর্স পোর্ট এবং ডেস্টিনেশন পোর্ট নাম্বার) এবং প্রোটোকল টাইপ (TCP/UDP) পড়ে।
- সিস্টেম অ্যাডমিন কিছু রুলস বা পলিসি (Ruleset) ঠিক করে দেন, যার ওপর ভিত্তি করে ফায়ারওয়াল সিদ্ধান্ত নেয় যে প্যাকেজটিকে ঢুকতে দেওয়া হবে (Allow) নাকি ব্লক (Drop/Deny) করে দেওয়া হবে।

### What is the difference between a stateful and stateless firewall?
- **Stateless Firewall:** এই ফায়ারওয়াল প্রতিটি প্যাকেটকে আলাদা আলাদা ভাবে বিচার করে। একটি প্যাকেট আগে কী অবস্থায় ছিল সেটার কোনো হিস্ট্রি বা স্মৃতি সে মনে রাখে না। এটি সাধারণ রুলস বেজড।
- **Stateful Firewall:** এটি প্যাকেটের পাশাপাশি পুরো কানেকশনের অবস্থা (State) বা প্রসঙ্গ মনে রাখে। যেমন: আপনি যদি ভেতর থেকে বাইরের কোনো সাইটে রিকোয়েস্ট পাঠান, তবে স্টেটফুল ফায়ারওয়াল মনে রাখবে যে আপনি এই কানেকশনটি শুরু করেছেন, তাই সে ওই সাইট থেকে আসা রিটার্ন বা রেসপন্স ডেটাকে ঢুকতে দেবে। এটি অনেক বেশি স্মার্ট এবং সুরক্ষিত।

### What is a Web Application Firewall (WAF) and how does it differ from a network firewall?
- **Network Firewall:** এটি কাজ করে OSI মডেলের 3য় এবং 4র্থ লেয়ারে (Network এবং Transport)। এর কাজ হলো নির্দিষ্ট আইপি বা পোর্ট ব্লক করা। এটি প্যাকেটের ভেতরে বা অ্যাপ্লিকেশনের ডেটার মধ্যে ঢুকতে পারে না।
- **WAF (Web Application Firewall):** এটি কাজ করে 7ম লেয়ারে (Application Layer)। এটি স্পেশালভাবে ওয়েব অ্যাপের জন্য ডিজাইন করা। এটি HTTP ট্রাফিকের ভিতরের কনটেন্ট বা পেলোড (যেমন SQL ইনজেকশন স্ক্রিপ্ট, XSS ট্যাগ) রিড বা স্ক্যান করতে পারে এবং সন্দেহজনক হ্যাকিং অ্যাটেম্পট ধরতে ও ব্লক করতে পারে।

**Exam trap:** Packet-filtering firewall Layer 3/4-এ, WAF Layer 7-এ। Stateful firewall reply traffic নিজে allow করে, stateless করে না।

---

## 67. What is Network Address Translation (NAT), and how does it work in TCP/IP networks?

```mermaid
sequenceDiagram
    participant H as Host 192.168.1.10:51000
    participant N as NAT 203.0.113.5:40001
    participant S as Server 198.51.100.20:443
    H->>N: Outbound packet
    N->>S: Rewrite source to public IP:port
    S-->>N: Response to 203.0.113.5:40001
    N-->>H: Table lookup and reverse translation
```
**NAT (Network Address Translation)** হলো রাউটারের এমন একটি প্রসেস, যা একটি সিস্টেম বা প্রাইভেট নেটওয়ার্কের অভ্যন্তরীণ আইপি অ্যাড্রেসগুলোকে পাবলিক আইপিতে পরিবর্তন (Translate) করে (static NAT: 1:1, dynamic NAT: pool থেকে, PAT: অনেকগুলো → একটি পাবলিক IP) ইন্টারনেটের সাথে যুক্ত করতে সাহায্য করে।

### What is the difference between SNAT and DNAT?
- **SNAT (Source NAT):** ভেতরের নেটওয়ার্ক (ল্যান) থেকে বাইরের ইন্টারনেটে যাওয়ার সময় সোর্স প্রাইভেট আইপি অ্যাড্রেসটি চেঞ্জ হয়ে রাউটারের পাবলিক আইপিতে রূপান্তরিত হয়। আমরা সাধারণত বাসা বা অফিসে এটাই ব্যবহার করি।
- **DNAT (Destination NAT) বা Port Forwarding:** যখন ইন্টারনেট থেকে কোনো রিকোয়েস্ট লোকাল ল্যানের ভেতরের সার্ভারে আসার দরকার হয়, তখন রাউটার বাইরের রিকোয়েস্টের পাবলিক ডেস্টিনেশন আইপি-কে পরিবর্তন করে ভেতরের প্রাইভেট আইপি ও পোর্টে ফরওয়ার্ড করে দেয়। এটি ওয়েব হোস্টিং ও গেম সার্ভারে লাগে।

### How does NAT affect peer-to-peer connections and how is it worked around?
**সমস্যা:** P2P (Peer-to-Peer) নেটওয়ার্কে দুটি ডিভাইস সরাসরি যুক্ত হতে চায়। কিন্তু উভয় ডিভাইসই যদি নিজ নিজ বাড়ির NAT রাউটারের পেছনে থাকে (প্রাইভেট আইপিতে), তবে কেউই সরাসরি কাউকে এক্সেস করতে পারে না কারণ ইন্টারনেট প্রাইভেট আইপি চিনতে পারে না এবং ন্যাটের ফায়ারওয়াল আননোন ট্রাফিক ব্লক করে দেয়।
**সমাধান:** এই সমস্যা সমাধানে **NAT Traversal** টেকনিক (যেমন STUN, TURN, এবং ICE) ব্যবহার করা হয়, যেখানে STUN দিয়ে নিজের public IP:port mapping জেনে hole punching করে direct কানেকশন খোলা হয়, তা সম্ভব না হলে মাঝে একটি রিলে (TURN) সার্ভার দিয়ে traffic যায়, আর ICE সব candidate চেষ্টা করে সেরাটা বাছে (port খোলার কাজ করে UPnP/PCP, STUN নয়) (যা WebRTC, VoIP এ প্রচুর ব্যবহৃত হয়)।

### How does NAT allow multiple devices in a home to share a single public IP?
এই বিশেষ ন্যাটের নাম হলো **PAT (Port Address Translation) বা NAT Overload**।
- যখন বাসার মোবাইল, ল্যাপটপ, টিভি ইন্টারনেটে রিকোয়েস্ট পাঠায়, তখন রাউটার সব ডিভাইসের প্রাইভেট আইপি মুছে সেখানে নিজের আইপি বসায়।
- কিন্তু প্রতিটি ডিভাইসের জন্য রাউটার একটি করে আলাদা লজিক্যাল পোর্ট নম্বর (যেমন `IP:5001`, `IP:5002`) তৈরি করে একটি ডিরেক্টরিতে (NAT Table) লিখে রাখে।
- যখন ইন্টারনেট থেকে রেসপন্স ফিরে আসে, তখন রাউটার ওই পোর্ট নম্বর দেখে বুঝতে পারে যে এই ডেটাটি ল্যাপটপের জন্য নাকি মোবাইলের জন্য, আর সে তখন সেটি ঠিক ডিভাইসকে ফরওয়ার্ড করে দেয়।

**Exam trap:** PAT = NAT overload = many-to-one। STUN নিজে relay করে না বা port খোলে না, শুধু public mapping জানায়; relay করে TURN।

---

## 68. How do backend developers handle TCP connection timeouts in API servers?

```mermaid
flowchart TD
    Req[Outbound API request] --> Connect{Connected before connect timeout?}
    Connect -->|no| CE[Connection timeout]
    Connect -->|yes| Read{Data before read timeout?}
    Read -->|no| RE[Read timeout and close]
    Read -->|yes| Done[Process response]
    CE --> Retry[Bounded retry with backoff and jitter]
    RE --> Retry
```
ব্যাকএন্ড সার্ভারে (যেমন Node.js বা Python) অনেক বেশি কনকারেন্ট বা সমান্তরাল রিকোয়েস্ট এলে সার্ভার যেন হ্যাং না হয়, তাই ডেভেলপাররা বিভিন্ন লেয়ারে (Nginx, Application) টাইমআউট (Timeouts) সেট করে রাখেন। কোনো ক্লায়েন্ট যদি শুধু কানেক্ট করে বসে থাকে বা খুব ধীরগতিতে ডেটা সেন্ড করে, সার্ভার ওই নির্দিষ্ট টাইমআউট সময়ের পর কানেকশনটি ড্রপ করে দিয়ে মেমরি রিলিজ করে দেয়।

### What is the difference between a connection timeout and a read timeout?
- **Connection Timeout:** এটি হলো ক্লায়েন্ট এবং সার্ভারের মধ্যে প্রাথমিক TCP কানেকশন বা থ্রি-ওয়ে হ্যান্ডশেক সম্পন্ন হতে সর্বোচ্চ কতটুকু সময় নেবে তার একটি সীমা। এটি ফিজিক্যাল বা রাউটিং ইস্যুর কারণে হতে পারে।
- **Read Timeout:** কানেকশন স্টাবলিশ হওয়ার পর, ক্লায়েন্ট কতক্ষণ সময় নিয়ে ডেটা পাঠাবে বা সার্ভার কতক্ষণ অপেক্ষা করেও ক্লায়েন্টের কাছ থেকে কোনো ডাটা বা রেসপন্স পেল না, তার লিমিট। অর্থাৎ ডেটা আদান-প্রদানে কতক্ষণ বিলম্ব হলে কানেকশনটি বাতিল হবে, সেটিই রিড টাইমআউট।

### How do you configure idle connection timeouts in Nginx or a Node.js server?
- **Nginx এ:** `keepalive_timeout` (ডিফল্ট 75s) দিয়ে নির্ধারণ করা হয় একটি আইডল কানেকশন কতক্ষণ খোলা থাকবে। `client_body_timeout` এবং `send_timeout` দিয়ে রিড ও রাইট টাইমআউট সেট করা যায়।
- **Node.js (Express) এ:** সার্ভারের অবজেক্টে টাইমআউট ভ্যালু সেট করে দেওয়া যায়:
```javascript
const server = app.listen(3000);
server.keepAliveTimeout = 60000; // 60 seconds
server.headersTimeout = 65000; // should be > keepAliveTimeout
```

**Exam trap:** Connection timeout = handshake পর্যায়, read timeout = connection হওয়ার পর data-র অপেক্ষা। Node.js-এর keepAliveTimeout load balancer-এর idle timeout-এর চেয়ে বড় রাখতে হয়।

---

## 69. What is the impact of TCP congestion control on backend performance?

```mermaid
stateDiagram-v2
    [*] --> SlowStart
    SlowStart --> CongestionAvoidance: threshold reached
    SlowStart --> Recovery: loss detected
    CongestionAvoidance --> Recovery: loss or ECN
    Recovery --> CongestionAvoidance: window reduced
    CongestionAvoidance --> SlowStart: timeout
```
**TCP Congestion Control** হলো নেটওয়ার্কে ট্রাফিক জ্যাম কমানোর একটি অ্যালগরিদম। যদি ইন্টারনেটের কোনো রাউটারে অতিরিক্ত ভিড় থাকে, তখন প্যাকেট লস শুরু হয়। এটি দেখে সেন্ডার বা ব্যাকএন্ড সার্ভারের TCP লেয়ার তার ডেটা পাঠানোর স্পিড নিজে থেকে রিকোয়েস্ট ছাড়াই স্লো বা কমিয়ে দেয়।
- **প্রভাব:** এর ফলে ব্যাকএন্ড সার্ভার থেকে ইউজারের ব্রাউজারে রেসপন্স যেতে বেশি সময় লাগে বা বাফারিং হয়। তাই আধুনিক সার্ভারগুলো সঠিক কনজেশন কন্ট্রোল অ্যালগরিদম ব্যবহার করে পারফরম্যান্স বুস্ট করে।

### What are the main TCP congestion control algorithms (CUBIC, BBR)?
- **CUBIC:** এটি লিনাক্স (Linux) ও বেশিরভাগ ওএসের ডিফল্ট অ্যালগরিদম। এটি মূলত প্যাকেট লস (Packet Loss) এর ওপর ভিত্তি করে কাজ করে। যদি একটি প্যাকেটও লস হয়, এটি মনে করে নেটওয়ার্কে জ্যাম আর তাই cwnd প্রায় 30% কমিয়ে দেয় (β = 0.7; Reno-র মতো অর্ধেক নয়)। Loss-এর পর window বাড়ে সময়ের cubic function অনুযায়ী।
- **BBR (Bottleneck Bandwidth and Round-trip propagation time):** এটি গুগলের (Google) তৈরি আধুনিক অ্যালগরিদম। এটি প্যাকেট লস না দেখে বরং সরাসরি নেটওয়ার্কের লাইভ ব্যান্ডউইথ এবং ল্যাটেন্সি মেপে স্পিড নির্ধারণ করে।

### How does TCP BBR improve performance for high-latency connections?
হাই-ল্যাটেন্সি কানেকশনে (যেমন স্যাটেলাইট ইন্টারনেট বা অনেক দূরের সার্ভার) অনেক সময় সাধারণ প্যাকেট লস হতেই পারে, কিন্তু তার মানে এই না যে নেটওয়ার্ক ওভারলোড হয়ে গেছে।
- CUBIC সামান্য প্যাকেট লসেই স্পিড অনেক কমিয়ে দিত, যার কারণে হাই-ল্যাটেন্সি ইউজাররা খুব বাজে অভিজ্ঞতা পেত।
- অন্যদিকে **BBR** (v1) random প্যাকেট লসে প্রায় প্রতিক্রিয়া দেখায় না (BBRv2/v3 loss ও ECN-ও বিবেচনা করে) এবং নেটওয়ার্কের একচুয়াল ক্যাপাসিটি ক্যালকুলেট করে। ফলে এটি স্পিড না কমিয়ে ক্রমাগত সর্বোচ্চ ব্যান্ডউইথ ব্যবহার করে ডাটা পুশ করতে থাকে। এতে হাই-ল্যাটেন্সি বা হাই-লস থাকা সত্ত্বেও পারফরম্যান্স এবং স্পিড উল্লেখযোগ্য হারে বৃদ্ধি পায়।

**Exam trap:** CUBIC loss-based এবং loss-এ cwnd 0.7 গুণ করে (অর্ধেক নয়); BBR model-based (bottleneck bandwidth + min RTT), Google-এর তৈরি।
