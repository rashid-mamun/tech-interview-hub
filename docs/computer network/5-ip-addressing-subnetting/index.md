---
sidebar_position: 1
title: 'IP Addressing & Subnetting'
---

## 40. What is the structure of an IPv4 address?

IPv4 address একটি **32-bit** সংখ্যা, যাকে 8-bit করে চারটি **octet**-এ ভাগ করে **dotted decimal** আকারে লেখা হয় (যেমন `192.168.10.75`)। প্রতিটি octet-এর মান 0–255। মোট address space = 2^32 ≈ 4.29 billion।

### How do you convert between binary and dotted decimal?

প্রতিটি octet আলাদাভাবে convert করুন। Bit position-এর weight: `128 64 32 16 8 4 2 1`।

```text
Decimal → Binary: 192.168.10.75
  192 = 128+64                 = 11000000
  168 = 128+32+8               = 10101000
   10 = 8+2                    = 00001010
   75 = 64+8+2+1               = 01001011
  Result: 11000000.10101000.00001010.01001011

Binary → Decimal: 10101000
  1×128 + 0×64 + 1×32 + 0×16 + 1×8 + 0 + 0 + 0 = 168
```

- Shortcut: octet-এর প্রথম bit 1 হলে মান ≥ 128; প্রথম দুই bit `11` হলে ≥ 192; প্রথম তিন bit `111` হলে ≥ 224।
- Hex-এ: প্রতিটি octet = 2টি hex digit (`192` = `C0`)।

### What are the network part and the host part?

- **Network part (prefix):** কোন network-এ device আছে — একই network-এর সব host-এর জন্য একই। Router শুধু এই অংশ দেখে forward করে।
- **Host part:** ওই network-এর ভেতরে নির্দিষ্ট interface।
- কোথায় ভাগ হবে তা ঠিক করে **subnet mask / prefix length** (যেমন /24 মানে প্রথম 24 bit network)।
- IP address আসলে host-কে নয়, **interface**-কে চিহ্নিত করে — তিনটি NIC-যুক্ত router-এর তিনটি IP থাকে।

**Exam trap:** IPv4 = 32 bit = 4 byte, IPv6 = 128 bit = 16 byte; MAC = 48 bit। "IPv4 address কত bit?" প্রশ্নে 4 (byte) আর 32 (bit) দুটোই option-এ থাকে — unit দেখে উত্তর দিন।

---

## 41. What is classful addressing, and why was it abandoned?

1981 সালের মূল scheme (RFC 791)-এ first octet-এর leading bits দেখে class ঠিক হতো, আর class থেকেই network/host boundary। RFC 791-এ শুধু Class A, B, C ছিল; Class D (multicast) আসে পরে RFC 1112 (1989)-এ, Class E পরে reserved করা হয়।

| Class | Leading bits | First octet | Default mask | Networks | Hosts/network (2^h − 2) | Use |
|---|---|---|---|---|---|---|
| A | `0` | 1–126 (0, 127 reserved) | 255.0.0.0 (/8) | 2^7 = 128 (126 usable) | 2^24 − 2 = 16,777,214 | খুব বড় organization |
| B | `10` | 128–191 | 255.255.0.0 (/16) | 2^14 = 16,384 | 2^16 − 2 = 65,534 | মাঝারি/বড় |
| C | `110` | 192–223 | 255.255.255.0 (/24) | 2^21 = 2,097,152 | 2^8 − 2 = 254 | ছোট LAN |
| D | `1110` | 224–239 | নেই | — | — | Multicast |
| E | `1111` | 240–255 | নেই | — | — | Experimental/reserved |

- Network count-এর exponent = network bits − leading bits: Class A 8−1 = 7, B 16−2 = 14, C 24−3 = 21।
- Class D/E-তে network/host ভাগ নেই, host-কে assign করা হয় না।

### Why was classful addressing abandoned?

- **Wastage:** 2,000 host-এর organization-কে Class C (254) যথেষ্ট নয়, তাই Class B (65,534) দিতে হতো → 63,000+ address নষ্ট।
- **Class B exhaustion:** মাঝারি size-এর block ছিল না, ফলে Class B দ্রুত শেষ হচ্ছিল।
- **Routing table explosion:** অনেক Class C দিলে প্রতিটির জন্য আলাদা route।
- সমাধান: **CIDR (1993, RFC 1519, এখন RFC 4632)** — যেকোনো prefix length, route aggregation। সাথে NAT + private address, এবং দীর্ঘমেয়াদে IPv6।

**Exam trap:** 127.x.x.x loopback-এর জন্য reserved, তাই Class A-র usable range **1–126**; কিন্তু অনেক MCQ-তে "Class A = 0–127" লেখা থাকে (leading bit `0` অনুযায়ী)। প্রশ্নে "range" নাকি "usable" জানতে চেয়েছে দেখুন। আরেকটি trap: 2^24 − 2, 2^16 − 2 — "−2" বাদ দিলে ভুল option।

---

## 42. What are the special and reserved IPv4 addresses?

### Which are the private ranges (RFC 1918)?

| Block | Range | Classful equivalent | Addresses |
|---|---|---|---|
| 10.0.0.0/8 | 10.0.0.0 – 10.255.255.255 | 1 Class A | 16,777,216 |
| 172.16.0.0/12 | 172.16.0.0 – 172.31.255.255 | 16 Class B | 1,048,576 |
| 192.168.0.0/16 | 192.168.0.0 – 192.168.255.255 | 256 Class C | 65,536 |

- Internet-এ route হয় না; বাইরে যেতে NAT লাগে (NAT-এর বিস্তারিত: TCP/IP chapter)।
- NAT-এর তিন ধরন (MCQ): **Static NAT** (1 private ↔ 1 public, স্থায়ী), **Dynamic NAT** (public IP pool থেকে সাময়িক 1:1), **PAT / NAT overload** (অনেক private → 1 public IP, **port number** দিয়ে আলাদা করা; বাসার router এটাই করে)।

### What do loopback, APIPA, 0.0.0.0 and the broadcast addresses mean?

| Address | Meaning |
|---|---|
| 127.0.0.0/8 (সাধারণত 127.0.0.1) | **Loopback** — packet NIC ছেড়ে বের হয় না; নিজের TCP/IP stack test |
| 169.254.0.0/16 | **APIPA / link-local** — DHCP server না পেলে Windows নিজেই এখান থেকে address নেয় (RFC 3927) |
| 0.0.0.0 | Source হিসেবে "এই host, এখনো address নেই" (DHCP Discover); server-এ "সব interface-এ listen"; routing-এ 0.0.0.0/0 = default route |
| 255.255.255.255 | **Limited broadcast** — শুধু local segment; router কখনো forward করে না |
| Host bits সব 1 (যেমন 192.168.1.255 for /24) | **Directed broadcast** — নির্দিষ্ট network-এর সব host; router default-এ forward করে না (Smurf attack ঠেকাতে, RFC 2644) |
| Host bits সব 0 (যেমন 192.168.1.0/24) | **Network address** — host-কে দেওয়া যায় না |

### What are CGNAT, multicast and documentation ranges?

| Block | Purpose |
|---|---|
| 100.64.0.0/10 (100.64.0.0 – 100.127.255.255) | **CGNAT shared address space** (RFC 6598) — ISP ও customer router-এর মাঝে; RFC 1918-এর সাথে clash এড়াতে |
| 224.0.0.0/4 (224–239) | **Multicast** (পুরনো Class D); 224.0.0.0/24 link-local control (224.0.0.1 all hosts, 224.0.0.2 all routers) |
| 192.0.2.0/24, 198.51.100.0/24, 203.0.113.0/24 | **Documentation** (TEST-NET-1/2/3, RFC 5737) — বই/উদাহরণে ব্যবহার |
| 198.18.0.0/15 | Benchmark testing |
| 240.0.0.0/4 | Reserved (পুরনো Class E) |

- Windows-এ `ipconfig` যদি 169.254.x.x দেখায় → DHCP server-এ পৌঁছানো যায়নি — troubleshooting MCQ-এর classic উত্তর।

**Exam trap:** 172.16/12-এর শেষ **172.31.255.255** — 172.32.x.x public। আর 100.64/10 private (RFC 1918) নয়; এটা আলাদা "shared" space। Limited broadcast (255.255.255.255) vs directed broadcast (network-এর শেষ address) গুলিয়ে ফেলা খুব সাধারণ ভুল।

---

## 43. What is a subnet mask, and how does CIDR notation work?

**Subnet mask** একটি 32-bit pattern: যত bit network-এর, সেখানে 1, বাকি 0। 1-গুলো সবসময় বাম দিকে contiguous। **CIDR prefix** `/n` = mask-এ কয়টি 1 আছে।

```text
/26 = 11111111.11111111.11111111.11000000 = 255.255.255.192
```

### How do you find the network address with bitwise AND?

Network address = IP **AND** mask (host bits শূন্য হয়ে যায়)। Broadcast = network **OR** (NOT mask)।

```text
IP   192.168.10.75  = 11000000.10101000.00001010.01001011
Mask 255.255.255.192= 11111111.11111111.11111111.11000000
AND                 = 11000000.10101000.00001010.01000000 = 192.168.10.64
```

- Host নিজের mask দিয়ে destination-এর network বের করে: মিললে সরাসরি (ARP করে) পাঠায়, না মিললে default gateway-তে।

### How do you count subnets and hosts, and why subtract 2?

- Subnet সংখ্যা = **2^s** (s = borrowed bits, অর্থাৎ নতুন prefix − পুরনো prefix)।
- Usable host = **2^h − 2** (h = host bits = 32 − prefix)।
- −2 কারণ: host bits সব 0 = **network address**, সব 1 = **broadcast address** — কোনোটাই interface-কে দেওয়া যায় না।
- উদাহরণ: 192.168.1.0/24 থেকে /27 → s = 3 → 8 subnet, h = 5 → 30 host each।
- **ব্যতিক্রম:**
  - **/31** (RFC 3021) — point-to-point link-এ 2টি address-ই host হিসেবে ব্যবহার হয় (network/broadcast লাগে না); /30-এর তুলনায় 50% address বাঁচে।
  - **/32** — single host route (loopback interface, firewall rule, host route)।
- পুরনো বইয়ে subnet সংখ্যা **2^s − 2** (subnet-zero ও all-ones subnet বাদ)। আধুনিক practice (RFC 1878, Cisco IOS 12.0+ এ `ip subnet-zero` default) = **2^s**।

### What is the /24 to /32 cheat table?

| Prefix | Mask | Last octet (binary) | Block size | Addresses | Usable hosts |
|---|---|---|---|---|---|
| /24 | 255.255.255.0 | 00000000 | 256 | 256 | 254 |
| /25 | 255.255.255.128 | 10000000 | 128 | 128 | 126 |
| /26 | 255.255.255.192 | 11000000 | 64 | 64 | 62 |
| /27 | 255.255.255.224 | 11100000 | 32 | 32 | 30 |
| /28 | 255.255.255.240 | 11110000 | 16 | 16 | 14 |
| /29 | 255.255.255.248 | 11111000 | 8 | 8 | 6 |
| /30 | 255.255.255.252 | 11111100 | 4 | 4 | 2 |
| /31 | 255.255.255.254 | 11111110 | 2 | 2 | 2 (P2P only) |
| /32 | 255.255.255.255 | 11111111 | 1 | 1 | 1 (host route) |

- একই pattern অন্য octet-এ: /16–/23 third octet-এ (যেমন /20 = 255.255.240.0, block 16), /8–/15 second octet-এ।

**Exam trap:** "Addresses" আর "usable hosts" আলাদা — /26-এ 64 address কিন্তু 62 host। আর 255.255.255.0-কে "Class C mask" বলা যায়, কিন্তু 10.1.1.0/24 class A network-এর subnet — mask দেখে class ঠিক হয় না, first octet দেখে হয়।

---

## 44. How do you solve subnetting numericals?

### What is the magic number (block-size) method?

1. যে octet-এ mask 255 বা 0 নয়, সেটি **interesting octet**।
2. **Block size (magic number) = 256 − mask-এর ওই octet-এর মান।**
3. Subnet শুরু হয় block size-এর গুণিতকে: 0, B, 2B, …
4. IP-এর interesting octet যে গুণিতকের নিচে পড়ে সেটিই network; পরের গুণিতক − 1 = broadcast।

### (a) For 192.168.10.75/26, find network, broadcast, host range and hosts

```text
/26 → mask 255.255.255.192 → interesting octet = 4th
Block = 256 − 192 = 64 → subnets: 0, 64, 128, 192
75 পড়ে 64–127 এর মধ্যে

Network   = 192.168.10.64
Broadcast = 192.168.10.127   (128 − 1)
First host= 192.168.10.65
Last host = 192.168.10.126
Hosts     = 2^6 − 2 = 62
```

### (b) Divide 192.168.1.0/24 into 4 equal subnets

```text
4 subnet → 2^s ≥ 4 → s = 2 → /24 + 2 = /26, block 64, 62 hosts each

Subnet  Network          First host       Last host        Broadcast
1       192.168.1.0/26   192.168.1.1      192.168.1.62     192.168.1.63
2       192.168.1.64/26  192.168.1.65     192.168.1.126    192.168.1.127
3       192.168.1.128/26 192.168.1.129    192.168.1.190    192.168.1.191
4       192.168.1.192/26 192.168.1.193    192.168.1.254    192.168.1.255
```

### (c) Which prefix supports at least 500 hosts?

```text
2^h − 2 ≥ 500
h = 8 → 254   (কম)
h = 9 → 510   (যথেষ্ট)
Prefix = 32 − 9 = /23 → mask 255.255.254.0 → 510 usable hosts
```

- উল্টো প্রশ্ন: "subnet প্রতি সর্বোচ্চ host" চাইলে smallest h, "সর্বোচ্চ subnet" চাইলে largest s — দুটো একসাথে দিলে উভয় শর্ত মিলিয়ে prefix বাছুন।

### (d) Are two IPs in the same subnet?

উভয়ের network address বের করুন; মিললে একই subnet।

```text
Case 1: 172.16.45.10/20 and 172.16.50.20/20
  /20 → mask 255.255.240.0 → interesting octet = 3rd, block = 256 − 240 = 16
  Subnets in 3rd octet: 0, 16, 32, 48, 64 ...
  45 → 172.16.32.0/20 (range .32.0 – .47.255)
  50 → 172.16.48.0/20 (range .48.0 – .63.255)
  → ভিন্ন subnet (router লাগবে)

Case 2: 10.1.1.130/25 and 10.1.1.200/25
  block = 128 → উভয়ই 10.1.1.128/25 (128–255) → একই subnet
```

- Hosts per /20 = 2^12 − 2 = 4094।

**Exam trap:** Broadcast = **পরের subnet − 1**, network + block নয়। /20-এর মতো third-octet subnet-এ last host-এর 4th octet **254** (যেমন 172.16.47.254), আর broadcast 172.16.47.255 — 4th octet-কে 0–255 ধরে ভুলে যাবেন না।

### (e) How many addresses are in a /20 or /22, and what are the network and broadcast?

সাম্প্রতিক exam-এ (BCS, Bangladesh Bank) এই ধরনের প্রশ্ন বেশি এসেছে।

```text
Q: 200.10.10.10/20 — মোট address, usable host, network, broadcast?
  Host bits = 32 − 20 = 12 → total = 2^12 = 4096, usable = 4094
  /20 → 3rd octet block = 16 → 0, 16, 32 ...; 10 পড়ে 0–15-এ
  Network   = 200.10.0.0
  Broadcast = 200.10.15.255
  Host range = 200.10.0.1 – 200.10.15.254

Q: 192.168.16.0/20 → total 4096, usable 4094 (range .16.0 – .31.255)
Q: /22 → 2^10 = 1024 address, 1022 usable; 3rd octet block = 4
```

### (f) Is this a valid host address?

```text
Q: 172.16.47.255/20 কি host-এ দেওয়া যায়?
  block 16 → subnet 172.16.32.0 – 172.16.47.255
  172.16.47.255 = ঐ subnet-এর broadcast → valid host নয়
Q: 10.0.0.64/26 → block 64 → 64 নিজেই network address → valid host নয়
Q: 10.0.0.65/26 → network 10.0.0.64, broadcast .127 → valid host (first host)
```

### (g) Which prefix or mask fits a given number of hosts?

- নিয়ম: সবচেয়ে ছোট h খুঁজুন যাতে 2^h − 2 ≥ hosts; prefix = 32 − h।
- 200 host → h = 8 (254) → **/24 = 255.255.255.0** (/25 দেয় মাত্র 126)।
- 254 usable host → ঠিক **/24**; 500 host → /23 (510); 1000 host → /22 (1022)।

**Exam trap:** "Address সংখ্যা" জিজ্ঞাসা করলে 2^h (4096), "usable/valid host" জিজ্ঞাসা করলে 2^h − 2 (4094) — দুটো option-ই সাধারণত দেওয়া থাকে। Third-octet subnet-এ x.x.x.0 বা x.x.x.255 সবসময় invalid নয়: 172.16.33.0/20 একটি valid host।

---

## 45. What are VLSM and supernetting (route summarization)?

**VLSM (Variable Length Subnet Mask):** একই major network থেকে ভিন্ন ভিন্ন prefix length-এর subnet — প্রতিটি segment-এর প্রয়োজন অনুযায়ী size, ফলে waste কম। Classless routing protocol (OSPF, EIGRP, RIPv2, BGP) লাগে, কারণ update-এ mask বহন করতে হয়।

### How do you allocate 100, 50, 20 and 2 hosts from 192.168.1.0/24?

নিয়ম: **largest requirement first** (না হলে block boundary-তে alignment ভেঙে যায়), প্রতিটির জন্য smallest h যেখানে 2^h − 2 ≥ need।

| Need | h | Prefix | Block | Network | Usable range | Broadcast | Usable |
|---|---|---|---|---|---|---|---|
| 100 | 7 | /25 | 128 | 192.168.1.0 | .1 – .126 | .127 | 126 |
| 50 | 6 | /26 | 64 | 192.168.1.128 | .129 – .190 | .191 | 62 |
| 20 | 5 | /27 | 32 | 192.168.1.192 | .193 – .222 | .223 | 30 |
| 2 (WAN link) | 2 | /30 | 4 | 192.168.1.224 | .225 – .226 | .227 | 2 |

- অবশিষ্ট free: 192.168.1.228 – 192.168.1.255 (ভবিষ্যতের জন্য)।
- FLSM (সব /25) করলে মাত্র 2টি subnet হতো — 4টি LAN সম্ভব নয়।

### How does supernetting / route summarization work?

একাধিক **contiguous** network-কে একটি ছোট prefix-এ একত্র করা — routing table ছোট হয়, flapping isolate হয়।

```text
Summarize 192.168.4.0/24, 192.168.5.0/24, 192.168.6.0/24, 192.168.7.0/24

3rd octet binary:
  4 = 00000100
  5 = 00000101
  6 = 00000110
  7 = 00000111
      ^^^^^^ common 6 bits

Prefix = 16 (first two octets) + 6 = /22
Summary = 192.168.4.0/22  (mask 255.255.252.0, covers 4.0 – 7.255)
```

- শর্ত: network সংখ্যা 2-এর power, আর প্রথমটি block-aligned (4 হলো 4-এর গুণিতক)। 192.168.5.0–192.168.8.0 একটি /22-এ summarize হবে না।
- Over-summarization করলে যে network আপনার নেই সেটিও advertise হয় → black hole।

**Exam trap:** Subnetting = prefix **বাড়ানো** (bit borrow), supernetting = prefix **কমানো**। VLSM-এ smallest-first assign করলে overlap/gap হয় — সবসময় largest first। RIPv1/IGRP classful, VLSM support করে না।

### How do you solve a VLSM problem from a non-/24 block? (exam style)

একটি বাস্তব exam প্রশ্ন: **192.198.10.0/22** থেকে পাঁচটি department-এর জন্য 250, 125, 120, 250 ও 60 host।

```text
Step 0: block ঠিক করুন
  /22 → 3rd octet block = 4 → 10 পড়ে 8–11-এ
  তাই আসল network = 192.198.8.0/22 (192.198.8.0 – 192.198.11.255, 1024 address)

Step 1: বড় থেকে ছোট সাজান: 250, 250, 125, 120, 60

Step 2: প্রতিটির prefix ও subnet
  250 → /24 (254) : 192.198.8.0/24    (8.0   – 8.255)
  250 → /24 (254) : 192.198.9.0/24    (9.0   – 9.255)
  125 → /25 (126) : 192.198.10.0/25   (10.0  – 10.127)
  120 → /25 (126) : 192.198.10.128/25 (10.128 – 10.255)
   60 → /26 (62)  : 192.198.11.0/26   (11.0  – 11.63)

Used = 256 + 256 + 128 + 128 + 64 = 832; free = 192.198.11.64 – 11.255 (192 address)
```

**Exam trap:** প্রশ্নে দেওয়া address (192.198.10.0/22) সবসময় network address হয় না — আগে block-এর শুরু (8.0) বের করুন, নইলে শেষ subnet block-এর বাইরে চলে যাবে। সবসময় **বড় requirement আগে** assign করুন, নইলে alignment ভেঙে যায়।

---

## 46. What are the fields of the IPv4 header, and how does fragmentation work?

### What fields does the IPv4 header contain?

Minimum 20 byte, options সহ সর্বোচ্চ 60 byte।

| Field | Bits | Notes |
|---|---|---|
| Version | 4 | IPv4 = 4 |
| IHL (Header Length) | 4 | 32-bit word-এ; × 4 = byte। Min 5 (20 B), max 15 (60 B) |
| DSCP / ECN | 6 + 2 | পুরনো ToS; QoS marking ও congestion notification |
| Total Length | 16 | Header + data, byte-এ; max 65,535 |
| Identification | 16 | একই datagram-এর সব fragment-এ একই ID |
| Flags | 3 | bit 0 reserved, **DF** (Don't Fragment), **MF** (More Fragments) |
| Fragment Offset | 13 | **8-byte unit**-এ; byte offset = value × 8 |
| TTL | 8 | প্রতি router-এ 1 কমে; 0 হলে drop + ICMP Time Exceeded |
| Protocol | 8 | 1 = ICMP, 2 = IGMP, 6 = TCP, 17 = UDP, 50 = ESP, 89 = OSPF |
| Header Checksum | 16 | শুধু header-এর; TTL বদলায় বলে প্রতি hop-এ recompute |
| Source Address | 32 | |
| Destination Address | 32 | |
| Options | 0–320 | Record route, timestamp ইত্যাদি; বিরল |

- Fixed অংশ: 4+4+8+16+16+3+13+8+8+16+32+32 = 160 bit = 20 byte।

### How is a 4000-byte datagram fragmented over a 1500-byte MTU?

```text
Original: Total Length 4000 = 20 header + 3980 data
MTU 1500 → max data per fragment = 1500 − 20 = 1480
1480 / 8 = 185 (8-এর গুণিতক — OK; না হলে নিচের গুণিতকে নামাতে হতো)

Data split: 1480 + 1480 + 1020 = 3980

Frag  Data   Total Length  Offset field  Byte offset  MF
1     1480   1500          0             0            1
2     1480   1500          185           1480         1
3     1020   1040          370           2960         0
```

- তিনটিতেই একই Identification; reassembly শুধু **destination**-এ হয় (মাঝের router নয়)।
- Header প্রতিটি fragment-এ কপি হয় → মোট overhead 3 × 20 = 60 byte (মূলে ছিল 20)।
- DF = 1 থাকলে router fragment না করে drop করে ICMP Type 3 Code 4 পাঠায় — **Path MTU Discovery** এর ভিত্তি।
- কোনো একটি fragment হারালে পুরো datagram বাতিল — fragmentation performance-এর জন্য খারাপ।

**Exam trap:** Offset **8 byte**-এ, IHL **4 byte**-এ, Total Length **1 byte**-এ মাপা হয় — তিনটি unit গুলিয়ে ভুল উত্তর আসে। শেষ fragment-এর MF = 0, কিন্তু offset 0 নয়; প্রথম fragment-এর offset 0 কিন্তু MF = 1।

---

## 47. What is IPv6, and how does it differ from IPv4?

### How is an IPv6 address written and compressed?

128 bit, 8টি **16-bit group (hextet)**, প্রতিটি 4 hex digit, colon দিয়ে আলাদা। Compression rule:

1. প্রতিটি group-এর **leading zero** বাদ দেওয়া যায় (`0db8` → `db8`, `0000` → `0`)।
2. এক বা একাধিক পরপর সব-শূন্য group-কে `::` দিয়ে প্রতিস্থাপন — **পুরো address-এ মাত্র একবার** (দুবার দিলে কতগুলো group বাদ গেছে বোঝা যায় না)।
3. RFC 5952 recommendation: সবচেয়ে লম্বা zero run-এ `::`; সমান হলে প্রথমটিতে; একটিমাত্র zero group-এ `::` নয়; lowercase hex।

```text
Full:        2001:0db8:0000:0000:0000:ff00:0042:8329
Leading 0s:  2001:db8:0:0:0:ff00:42:8329
Compressed:  2001:db8::ff00:42:8329

Expand: 2001:db8::ff00:42:8329
  দৃশ্যমান group = 5 → :: = 8 − 5 = 3টি 0000 group
  → 2001:0db8:0000:0000:0000:ff00:0042:8329

Invalid: 2001::25de::cade   (:: দুবার)
Trailing zero বাদ দেওয়া যায় না: 0042 → 42 ঠিক, কিন্তু 4200 → 42 ভুল
```

- Prefix notation IPv4-এর মতো: 2001:db8:abcd::/48; LAN subnet সাধারণত **/64** (64 bit network + 64 bit interface ID)।

### What are the IPv6 address types?

| Type | Prefix | Notes |
|---|---|---|
| Global unicast | 2000::/3 | Internet-routable (2xxx, 3xxx দিয়ে শুরু) |
| Link-local | fe80::/10 | প্রতিটি IPv6 interface-এ বাধ্যতামূলক; router forward করে না; NDP ও routing protocol-এর next hop |
| Unique local (ULA) | fc00::/7 (কার্যত fd00::/8) | IPv4 private-এর সমতুল্য |
| Multicast | ff00::/8 | ff02::1 all-nodes, ff02::2 all-routers, ff02::1:ff00:0/104 solicited-node |
| Anycast | unicast space থেকেই | একাধিক node-এ একই address; nearest (routing অনুযায়ী) পায় |
| Loopback | ::1/128 | IPv4 127.0.0.1-এর সমতুল্য (মাত্র একটি address) |
| Unspecified | ::/128 | IPv4 0.0.0.0-এর সমতুল্য; DAD-এর সময় source |
| Documentation | 2001:db8::/32 | উদাহরণে ব্যবহার |

- IPv6-এ **broadcast নেই** — কাজটা multicast (বিশেষত ff02::1) করে।
- একটি interface-এর একসাথে একাধিক address থাকে (link-local + global + temporary)।

### What does the IPv6 header look like?

Fixed **40 byte**: Version 4 + Traffic Class 8 + **Flow Label 20** + Payload Length 16 + Next Header 8 + **Hop Limit** 8 + Source 128 + Destination 128 = 320 bit।

- **No header checksum** — L2 (CRC) ও L4 (TCP/UDP checksum, IPv6-এ UDP checksum বাধ্যতামূলক) যথেষ্ট; router-এর প্রতি hop-এ recompute লাগে না।
- **No IHL** (fixed size), no Identification/Flags/Offset (fragment header-এ সরানো)।
- **Extension headers** Next Header দিয়ে chain হয়: Hop-by-Hop (0), Routing (43), Fragment (44), ESP (50), AH (51), Destination Options (60); upper layer TCP 6, UDP 17, ICMPv6 58।
- **Flow Label:** একই flow-এর packet চিহ্নিত — router per-flow handling/ECMP hashing করতে পারে।
- **Fragmentation শুধু source করে** — router "Packet Too Big" (ICMPv6 Type 2) পাঠায়; PMTUD বাধ্যতামূলকভাবে কাজ করে। Minimum link MTU **1280** byte।

### How do IPv4 and IPv6 compare?

| Feature | IPv4 | IPv6 |
|---|---|---|
| Address size | 32 bit | 128 bit |
| Notation | Dotted decimal | Hex, colon, `::` compression |
| Header | 20–60 B, variable | 40 B fixed + extension headers |
| Checksum | আছে | নেই |
| Fragmentation | Source ও router | শুধু source |
| Broadcast | আছে | নেই (multicast) |
| Address resolution | ARP | NDP (ICMPv6) |
| Auto-config | DHCP / APIPA | SLAAC, DHCPv6 |
| Multicast group mgmt | IGMP | MLD |
| TTL field name | TTL | Hop Limit |
| IPsec | Optional | Original spec-এ mandatory support; এখন recommended (RFC 8504) |
| Min MTU | 68 (host must accept 576) | 1280 |
| DNS record | A | AAAA |

**Exam trap:** `::` একবারই; IPv6-এ broadcast নেই; header checksum নেই; router fragment করে না। Link-local **fe80::/10**, ULA **fc00::/7**, multicast **ff00::/8** — "fe80 = multicast" জাতীয় option ভুল। Loopback ::1, 0:0:0:0:0:0:0:1 একই address।

---

## 48. What is NDP (Neighbor Discovery Protocol) in IPv6?

**NDP** (RFC 4861) IPv6-এর link-level helper protocol — একই link-এর node-গুলো একে অপরকে ও router-কে খুঁজে পায়, address resolve করে, reachability যাচাই করে। এটি **ICMPv6**-এর ওপর চলে (Next Header 58), আলাদা EtherType নয়। IPv4-এর ARP, ICMP Router Discovery আর ICMP Redirect — এই তিনটির কাজ একাই করে।

### What are the five NDP message types?

| Type | Message | Sent by → to | Purpose |
|---|---|---|---|
| 133 | **Router Solicitation (RS)** | Host → ff02::2 (all-routers) | "কোনো router আছে? এখনই RA পাঠাও" (boot-এর সময়) |
| 134 | **Router Advertisement (RA)** | Router → ff02::1 (all-nodes) বা solicited host | Prefix, default router, MTU, hop limit, M/O flag; periodic + RS-এর উত্তরে |
| 135 | **Neighbor Solicitation (NS)** | Node → solicited-node multicast (resolution/DAD) বা unicast (NUD) | MAC জানতে চাওয়া, DAD, reachability check |
| 136 | **Neighbor Advertisement (NA)** | Node → requester বা ff02::1 | NS-এর উত্তর (নিজের MAC); বা unsolicited (MAC বদলালে) |
| 137 | **Redirect** | Router → host | "এই destination-এর জন্য ভালো next hop অমুক" |

- সব NDP message-এ **Hop Limit = 255** পাঠানো হয়, receiver 255 না পেলে বাতিল করে — ফলে off-link attacker router পেরিয়ে NDP inject করতে পারে না।

### How does NDP do address resolution (the ARP replacement)?

```mermaid
sequenceDiagram
    participant A as Host A
    participant B as Host B (2001:db8::ff00:42:8329)
    A->>B: NS to ff02::1:ff42:8329<br/>"who has 2001:db8::ff00:42:8329?" + A's MAC
    B->>A: NA (unicast)<br/>"my MAC is ..."
    Note over A: Neighbor cache-এ entry<br/>(ARP cache-এর সমতুল্য)
```

- **Solicited-node multicast** = `ff02::1:ff` + target address-এর **শেষ 24 bit**।

```text
Target       2001:db8::ff00:42:8329
Last 24 bit  42:8329
Solicited    ff02::1:ff42:8329
Ethernet MAC 33:33:ff:42:83:29   (33:33 + শেষ 32 bit)
```

- সুবিধা: ARP broadcast-এ link-এর **সব** host interrupt হয়; NS যায় শুধু শেষ 24 bit মিলে এমন host-দের কাছে — NIC hardware-এ বাকিরা filter করে।

### What other functions does NDP perform?

| Function | Mechanism |
|---|---|
| **Router discovery** | RS/RA — RA-র source link-local address-ই default gateway |
| **Prefix discovery** | RA-তে Prefix Information option (on-link prefix, lifetime, A/L flag) |
| **Parameter discovery** | RA-তে link MTU, cur hop limit; RDNSS option (RFC 8106) দিয়ে DNS server |
| **SLAAC** (RFC 4862) | RA-র /64 prefix + নিজের interface ID (EUI-64/random) = global address |
| **DAD** (Duplicate Address Detection) | নতুন (tentative) address ব্যবহারের আগে NS পাঠায় — source **::**, target = tentative address, destination = তার solicited-node multicast। কেউ NA দিলে address duplicate → ব্যবহার করে না |
| **Neighbor Unreachability Detection (NUD)** | Neighbor cache states: INCOMPLETE → REACHABLE → STALE → DELAY → PROBE; upper-layer confirmation না পেলে unicast NS দিয়ে probe |
| **Redirect** | Type 137 — on-link destination বা ভালো router জানানো |
| **Next-hop determination** | Prefix on-link হলে সরাসরি, না হলে default router |

### How does SLAAC compare with DHCPv6?

RA-র দুটি flag ঠিক করে host কী করবে:

| RA flags | Mode | Address থেকে | DNS ইত্যাদি থেকে |
|---|---|---|---|
| M = 0, O = 0 | Pure **SLAAC** (stateless) | RA prefix + নিজের ID | RA-র RDNSS option |
| M = 0, O = 1 | SLAAC + **stateless DHCPv6** | RA prefix | DHCPv6 (কোনো lease state রাখে না) |
| M = 1 | **Stateful DHCPv6** | DHCPv6 server (কে কোন address পেল তা server মনে রাখে) | DHCPv6 |

- **Stateless** = server কোনো per-client binding রাখে না; **stateful** = server lease table রাখে (IPv4 DHCP-এর মতো)।
- DHCPv6 **default gateway দেয় না** — gateway সবসময় RA থেকে আসে। তাই DHCPv6 network-এও RA লাগে।
- DHCPv6 port: client UDP 546, server UDP 547; multicast ff02::1:2 (all DHCP agents)।

### How does NDP compare with ARP?

| Feature | ARP (IPv4) | NDP (IPv6) |
|---|---|---|
| Layer / carrier | নিজস্ব protocol, EtherType 0x0806 (L2 ও L3-এর মাঝে) | ICMPv6-এর ভেতরে, IPv6 packet (L3) |
| Request delivery | Broadcast (ff:ff:ff:ff:ff:ff) | Solicited-node multicast |
| Messages | Request / Reply (+ Gratuitous ARP) | RS, RA, NS, NA, Redirect |
| Router discovery | নেই (manual/DHCP gateway) | আছে (RS/RA) |
| Auto address config | নেই | SLAAC |
| Duplicate detection | Gratuitous ARP (ঐচ্ছিক) | DAD (বাধ্যতামূলক) |
| Reachability check | নেই (শুধু cache timeout) | NUD |
| Security | কোনোটি নেই | SEND (cryptographic) সম্ভব; IPsec-এর ওপর চলতে পারে |
| Cache | ARP cache | Neighbor cache |

**Exam trap:** NDP = **Neighbor Discovery Protocol**, "Network Data Protocol" / "Node Discovery Protocol" নয়। IPv6-এ **ARP নেই** — address resolution করে NS/NA। NDP চলে **ICMPv6**-এ (UDP/TCP নয়)। RS = 133, RA = 134, NS = 135, NA = 136, Redirect = 137 — ক্রম "Router আগে, Neighbor পরে"। **CDP** (Cisco Discovery Protocol, Cisco proprietary, L2) আর **LLDP** (IEEE 802.1AB, vendor-neutral, L2) পাশের network device-এর তথ্য (model, port) জানায় — এগুলো address resolution করে না, NDP-র সাথে কোনো সম্পর্ক নেই। DAD-এর NS-এর source address **::**।

---

## 49. How does the network transition from IPv4 to IPv6?

| Approach | How | Examples | Notes |
|---|---|---|---|
| **Dual stack** | Host/router-এ IPv4 ও IPv6 দুটোই চলে; DNS-এ A ও AAAA | বেশিরভাগ ISP, OS | সবচেয়ে প্রচলিত ও প্রস্তাবিত; কিন্তু IPv4 address তখনো লাগে |
| **Tunneling** | IPv6 packet-কে IPv4 packet-এর ভেতরে encapsulate | 6in4 (manual, IP protocol 41), **6to4** (2002::/16, automatic, এখন deprecated), **Teredo** (IPv6 in **UDP 3544**, NAT পেরোতে পারে, 2001::/32), ISATAP | IPv6 island-গুলো IPv4 core দিয়ে যুক্ত |
| **Translation** | Header translate করে IPv6-only ↔ IPv4-only যোগাযোগ | **NAT64** + **DNS64** (well-known prefix 64:ff9b::/96), 464XLAT (mobile network) | IPv6-only client IPv4 server-এ পৌঁছায় |

```mermaid
sequenceDiagram
    participant C as IPv6-only client
    participant D as DNS64
    participant N as NAT64
    participant S as IPv4 server 203.0.113.10
    C->>D: AAAA example.com?
    D->>C: synthesized 64:ff9b::cb00:710a
    C->>N: IPv6 packet to 64:ff9b::cb00:710a
    N->>S: IPv4 packet to 203.0.113.10
```

- DNS64 নিজে কিছু translate করে না — শুধু A record থেকে নকল AAAA বানায় (শেষ 32 bit = IPv4 address: 203.0.113.10 = cb00:710a)।

- উল্টো দিকও আছে: **IPv4-in-IPv6 (4in6)** tunneling — IPv6-only ISP network-এর ভেতর দিয়ে IPv4 packet পাঠাতে IPv4 packet-কে IPv6 header-এ মোড়ানো হয় (যেমন **DS-Lite**, RFC 6333)। Exam-এ "IPv4 packet IPv6 network পার হবে কীভাবে?" → উত্তর **tunneling** (encapsulation)।

**Exam trap:** Tunneling header translate **করে না**, শুধু মুড়ে দেয়; translation (NAT64) header বদলায়। Teredo UDP ব্যবহার করে কারণ NAT protocol 41 পার করতে পারে না। IPv6 ও IPv4 সরাসরি compatible নয় — transition mechanism ছাড়া কথা বলতে পারে না।

---

## 50. How do DHCP and ICMP work?

### How does DHCP assign an address (DORA)?

**DHCP** (RFC 2131) client-কে IP, mask, default gateway, DNS ইত্যাদি **lease** হিসেবে দেয়। Transport: **UDP — server port 67, client port 68**।

```mermaid
sequenceDiagram
    participant C as Client (no IP)
    participant S as DHCP server
    C->>S: DISCOVER (broadcast)<br/>src 0.0.0.0:68 → 255.255.255.255:67
    S->>C: OFFER (IP, mask, gateway, DNS, lease)
    C->>S: REQUEST (broadcast — selected server ঘোষণা)
    S->>C: ACK (lease confirmed)
```

- Request **broadcast** হয় যাতে যেসব server offer দিয়েছিল কিন্তু বাছাই হয়নি, তারা address ফেরত নেয়।
- Offer/Ack unicast নাকি broadcast তা client-এর broadcast flag-এর ওপর নির্ভর করে।
- **Lease renewal:** lease-এর 50% সময়ে (**T1**) client একই server-কে unicast REQUEST দিয়ে renew করে; ব্যর্থ হলে 87.5%-এ (**T2**) broadcast REQUEST দিয়ে যেকোনো server-কে চেষ্টা করে; lease শেষ হলে address ছেড়ে আবার DISCOVER।
- অন্য message: **NAK** (request বাতিল), **DECLINE** (client ARP দিয়ে conflict পেলে), **RELEASE** (lease ছেড়ে দেওয়া), **INFORM** (শুধু option চাওয়া)।

### What are DHCP starvation and rogue DHCP?

- **DHCP starvation:** attacker হাজারো fake MAC দিয়ে DISCOVER পাঠিয়ে পুরো pool শেষ করে → আসল client address পায় না (DoS); প্রায়ই rogue DHCP-র প্রস্তুতি।
- **Rogue DHCP:** fake server নিজের IP-কে gateway/DNS হিসেবে দেয় → MITM; প্রতিরোধ: switch-এ **DHCP snooping** (trusted port ছাড়া Offer/Ack drop) ও port security।

### What are the main ICMP message types?

**ICMP** (IP protocol number **1**) error ও diagnostic message বহন করে; এর নিজস্ব port নেই।

| Type | Name | Common codes / use |
|---|---|---|
| 0 | Echo Reply | ping-এর উত্তর |
| 3 | Destination Unreachable | 0 net, 1 host, 2 protocol, 3 **port** unreachable, **4 fragmentation needed and DF set** (PMTUD), 13 administratively prohibited (firewall) |
| 5 | Redirect | ভালো next-hop জানানো |
| 8 | Echo Request | ping |
| 11 | Time Exceeded | 0 TTL exceeded in transit (traceroute), 1 fragment reassembly time exceeded |
| 12 | Parameter Problem | Header-এ ভুল field |

- ICMPv6 সমতুল্য: 1 Destination Unreachable, 2 Packet Too Big, 3 Time Exceeded, 128 Echo Request, 129 Echo Reply, 133–137 NDP।
- ICMP error-এর জবাবে ICMP error পাঠানো হয় না, broadcast/multicast-এর জবাবেও না (error storm ঠেকাতে)।

### How do ping and traceroute use ICMP?

- **ping:** Echo Request (8) পাঠায়, Echo Reply (0) পায় — reachability ও RTT মাপে। Reply না এলে firewall ICMP block করছে কিনা সেটাও সম্ভাবনা।
- **traceroute:** TTL = 1, 2, 3, … করে packet পাঠায়; প্রতিটি router TTL 0 হলে **Time Exceeded (11)** ফেরত দেয় → সেই hop-এর address জানা যায়।
  - Linux/Unix `traceroute`: default **UDP** high port (33434 থেকে) — destination শেষে **Port Unreachable (Type 3 Code 3)** দেয়।
  - Windows `tracert`: **ICMP Echo Request** — destination শেষে **Echo Reply (0)** দেয়।
  - প্রতি hop-এ সাধারণত 3টি probe; `* * *` = ওই hop reply দেয়নি (rate-limit/filter), অগত্যা path broken নয়।

```bash
ping -c 4 192.0.2.10        # Linux; Windows-এ ping -n 4
traceroute 192.0.2.10       # Windows: tracert 192.0.2.10
```

**Exam trap:** DHCP server **67**, client **68** (উল্টো নয়); DHCPv6 547/546। DORA-তে Request-ও broadcast। T1 = 50%, T2 = **87.5%** (75% নয়)। ping = Type **8** request / **0** reply; traceroute Time Exceeded = **11** (Type 3 নয়); ICMP-এর protocol number 1, port নেই — "ICMP কোন port ব্যবহার করে?" প্রশ্নের উত্তর "কোনোটিই না"।
