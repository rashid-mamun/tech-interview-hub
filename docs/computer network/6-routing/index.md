---
sidebar_position: 1
title: 'Routing'
---

## 51. What is the difference between routing and forwarding, and how does a router pick a route?

- **Routing** (control plane): routing protocol বা admin-এর static config থেকে network-wide path হিসাব করে **routing table (RIB)** তৈরি করা। ধীর, সেকেন্ড থেকে মিনিটের time scale, software-এ চলে।
- **Forwarding** (data plane): প্রতিটি আসা packet-এর destination IP দেখে **forwarding table (FIB)** থেকে outgoing interface বেছে নেওয়া। Nanosecond time scale, সাধারণত hardware-এ (ASIC, TCAM) হয়।
- Router-এ প্রথমে RIB তৈরি হয়, তারপর best route-গুলো FIB-এ নামানো হয় (Cisco-তে CEF)।

**Exam trap:** "Routing" ও "forwarding" এক নয়: routing হলো path ঠিক করা (control plane), forwarding হলো packet-কে input port থেকে output port-এ সরানো (data plane)। Switch-ও forwarding করে, কিন্তু Layer 3 routing করে router।

### What fields does a routing table entry contain?

| Field | অর্থ |
|---|---|
| **Destination network** | Network address, যেমন 10.1.0.0 |
| **Mask / prefix length** | 255.255.0.0 বা /16; কতগুলো bit মিলতে হবে |
| **Next hop (gateway)** | পরের router-এর IP; directly connected হলে থাকে না |
| **Outgoing interface** | কোন port দিয়ে বের হবে (Gi0/1, eth0) |
| **Metric** | একই protocol-এর ভেতরে path-এর "খরচ" (hop, cost, composite) |
| **Administrative distance (AD)** | Route source কতটা বিশ্বাসযোগ্য (কম = ভালো) |
| **Source code / age** | C, S, O, R, D, B ইত্যাদি এবং route কত পুরনো |

Cisco `show ip route` output-এ `[AD/metric]` bracket-টি MCQ-তে খুব আসে:

```text
Gateway of last resort is 203.0.113.1 to network 0.0.0.0

S*    0.0.0.0/0 [1/0] via 203.0.113.1
O     10.1.0.0/16 [110/20] via 192.168.12.2, 00:05:12, GigabitEthernet0/1
R     172.16.0.0/16 [120/2] via 192.168.12.2, 00:00:17, GigabitEthernet0/1
C     192.168.12.0/24 is directly connected, GigabitEthernet0/1
L     192.168.12.1/32 is directly connected, GigabitEthernet0/1
```

- `[110/20]` মানে AD 110 (OSPF), metric (cost) 20। `[120/2]` মানে RIP, 2 hop।
- `C` = connected network, `L` = router-এর নিজের interface IP (/32 local route), `S*` = candidate default static route।

### How does longest prefix match work? (worked example)

Destination একাধিক entry-র সাথে মিললে **সবচেয়ে লম্বা prefix (সবচেয়ে specific)** জেতে। AD বা metric এখানে বিবেচ্য নয়।

| Route | Next hop |
|---|---|
| 10.0.0.0/8 | R1 |
| 10.1.0.0/16 | R2 |
| 10.1.2.0/24 | R3 |
| 0.0.0.0/0 | ISP |

| Destination | কোন entry মেলে | বিজয়ী (longest) | Next hop |
|---|---|---|---|
| 10.1.2.5 | /8, /16, /24, /0 | /24 | **R3** |
| 10.1.7.9 | /8, /16, /0 (তৃতীয় octet 7, তাই /24 মেলে না) | /16 | **R2** |
| 10.200.1.1 | /8, /0 | /8 | **R1** |
| 8.8.8.8 | শুধু /0 | /0 | **ISP** |

**Exam trap:** 10.1.2.5-এর জন্য /8 route-এর metric কম বা AD কম হলেও /24 route-ই ব্যবহৃত হবে। Prefix length সবার আগে।

### What is the default route?

- **0.0.0.0/0** (IPv6-এ `::/0`) সব destination-এর সাথে মেলে, কিন্তু prefix length 0, তাই অন্য কোনো entry না মিললে তবেই ব্যবহৃত হয় ("gateway of last resort")।
- Host-এর "default gateway" আসলে host-এর routing table-এর default route-এর next hop।
- Default route না থাকলে এবং কোনো entry না মিললে router packet drop করে এবং ICMP Destination Unreachable পাঠায়।
- Stub network (একটিমাত্র exit) বা ISP-মুখী edge router-এ default route সবচেয়ে বেশি ব্যবহৃত।

### In what order does a router choose among routes?

1. **Longest prefix match:** ভিন্ন prefix length-এর route-গুলো সবই table-এ থাকে; forwarding-এর সময় সবচেয়ে specific জেতে।
2. **Administrative distance:** একই prefix (একই network ও mask) দুইটি ভিন্ন source (যেমন OSPF ও RIP) থেকে এলে কম AD-ওয়ালাটি RIB-এ install হয়।
3. **Metric:** একই prefix একই protocol থেকে একাধিক path-এ এলে কম metric জেতে; সমান হলে ECMP।

**Exam trap:** AD ও metric শুধু **একই prefix**-এর মধ্যে তুলনা হয়। 10.1.0.0/16 (OSPF) ও 10.1.0.0/24 (RIP) প্রতিদ্বন্দ্বী নয়; দুটোই install হয়, packet অনুযায়ী longest match জেতে।

## 52. How do static and dynamic routing differ, and what are default and floating static routes?

| বিষয় | Static routing | Dynamic routing |
|---|---|---|
| Route তৈরি | Admin হাতে লেখে | Router-রা protocol দিয়ে নিজেরা শেখে |
| Topology change | নিজে থেকে adapt করে না (link down হলে route সরে যায়, বিকল্প খোঁজে না) | স্বয়ংক্রিয়ভাবে converge করে |
| CPU / bandwidth / memory | প্রায় শূন্য overhead | Update, hello, algorithm চালাতে খরচ |
| Security | Routing update নেই, তাই spoofing-এর সুযোগ কম | Authentication লাগে, নইলে fake update দেওয়া যায় |
| Scalability | ছোট বা stub network | বড়, redundant network |
| Admin effort | Network বড় হলে অনেক বেশি, ভুলের ঝুঁকি | Initial config-এর পর কম |
| Default AD (Cisco) | 1 | Protocol অনুযায়ী (OSPF 110, RIP 120…) |
| Path control | সম্পূর্ণ admin-এর হাতে | Algorithm ও metric নির্ধারণ করে |

### What are default static and floating static routes?

- **Default static route:** সব অজানা destination-এর জন্য একটি static route। Stub branch office-এ সাধারণ।
- **Summary static route:** কয়েকটি network-কে একটি ছোট prefix দিয়ে ঢেকে দেওয়া।
- **Floating static route:** ইচ্ছাকৃতভাবে **বেশি AD** দেওয়া static route, যা primary route থাকা পর্যন্ত RIB-এ ঢোকে না ("ভেসে থাকে")। Primary (যেমন OSPF, AD 110) হারিয়ে গেলে backup হিসেবে install হয়। শর্ত: floating route-এর AD > primary route-এর AD।

```bash
# Cisco IOS
ip route 0.0.0.0 0.0.0.0 203.0.113.1                # default static (AD 1)
ip route 172.16.0.0 255.255.0.0 10.0.0.2            # normal static route
ip route 172.16.0.0 255.255.0.0 192.0.2.1 130       # floating: AD 130 > OSPF 110, backup link

# Linux
ip route add default via 203.0.113.1 dev eth0
ip route add 172.16.0.0/16 via 10.0.0.2 metric 200  # Linux-এ preference-এর জন্য metric
```

**Exam trap:** Floating static route-এর AD primary-এর **চেয়ে বেশি** হতে হবে, কম নয়। AD 1 দিলে সেটাই primary হয়ে যাবে এবং OSPF route-কে সরিয়ে দেবে।

## 53. How are routing protocols classified, and what is administrative distance?

### What are IGP, EGP, Autonomous System and ASN?

- **Autonomous System (AS):** একক administrative control ও একটি common routing policy-র অধীনে থাকা network-গুচ্ছ (যেমন একটি ISP, বড় কোম্পানি, university)।
- **IGP (Interior Gateway Protocol):** একটি AS-এর ভেতরে routing। লক্ষ্য দ্রুততম/সর্বনিম্ন খরচের path। উদাহরণ: RIP, OSPF, EIGRP, IS-IS।
- **EGP (Exterior Gateway Protocol):** AS-এর মধ্যে routing। লক্ষ্য **policy** (কার traffic কোন দিকে যাবে, কে টাকা দেয়)। বর্তমানে একমাত্র ব্যবহৃত EGP: **BGP-4** (RFC 4271)। "EGP" নামে একটি পুরনো নির্দিষ্ট protocol-ও ছিল, যা BGP প্রতিস্থাপন করেছে।
- **ASN (AS Number):** IANA থেকে RIR (Asia-Pacific-এ APNIC) হয়ে বরাদ্দ।

| বিষয় | 16-bit ASN | 32-bit ASN |
|---|---|---|
| Range | 0–65535 | 0–4294967295 |
| Private range | 64512–65534 | 4200000000–4294967294 |
| Standard | মূল BGP | RFC 6793 (4-octet AS) |
| বিশেষ | 0 ও 65535 reserved | পুরনো 2-byte speaker-কে **AS 23456 (AS_TRANS)** দেখানো হয় |

### How do distance vector, link state and path vector compare?

| বিষয় | Distance vector | Link state | Path vector |
|---|---|---|---|
| মূল ধারণা | "Routing by rumor": প্রতিবেশী যা বলে তাই বিশ্বাস | প্রত্যেকে সম্পূর্ণ topology map জানে | প্রতিটি route-এর সাথে পুরো AS path |
| কী পাঠায় | নিজের পুরো distance table | শুধু নিজের link-এর অবস্থা (LSA) | Prefix + attributes (AS_PATH ইত্যাদি) |
| কাকে পাঠায় | শুধু directly connected neighbor-কে | Area-র সবাইকে (flooding) | Configured peer-কে |
| কখন পাঠায় | Periodic (RIP: 30 s) | Change হলে + দীর্ঘ periodic refresh | Change হলে (incremental) |
| Algorithm | Bellman-Ford (distributed) | Dijkstra (SPF) | Best-path selection by policy |
| Topology knowledge | Local (শুধু neighbor-এর দেওয়া distance) | Global (area-র পুরো graph) | AS-level path |
| Convergence | ধীর | দ্রুত | ধীর, তবে stable |
| Loop সমস্যা | Count-to-infinity | Convergence-এর সময় সাময়িক micro-loop ছাড়া কম | AS_PATH-এ নিজের ASN দেখে loop বাদ |
| CPU / memory | কম | বেশি (LSDB + SPF) | বেশি (Internet-scale table) |
| Scale | ছোট | মাঝারি থেকে বড় (area দিয়ে) | Internet-wide |
| উদাহরণ | RIP, IGRP; EIGRP (advanced DV) | OSPF, IS-IS | BGP |

### What is the difference between classful and classless routing protocols?

- **Classful:** routing update-এ **subnet mask পাঠায় না**; receiver class (A/B/C) ধরে mask অনুমান করে। VLSM ও discontiguous network support নেই। উদাহরণ: **RIPv1, IGRP**।
- **Classless:** update-এ mask/prefix length পাঠায়, তাই VLSM, CIDR ও route summarization চলে। উদাহরণ: **RIPv2, OSPF, EIGRP, IS-IS, BGP-4**।

**Exam trap:** RIPv2 ও EIGRP classless হলেও পুরনো Cisco IOS-এ default-ভাবে **auto-summary** চালু থাকত, ফলে classful boundary-তে summarize করত। "Classless protocol" মানে auto-summary বন্ধ, এমন নয়।

### What are the default administrative distance values?

Administrative distance (AD) হলো route source-এর **trustworthiness**: 0–255, কম মান = বেশি বিশ্বাস, 255 = কখনো ব্যবহার করা হবে না। নিচের মানগুলো **Cisco default**; অন্য vendor (Juniper "route preference" ইত্যাদি) ভিন্ন মান ব্যবহার করে।

| Route source | AD (Cisco default) |
|---|---|
| Connected interface | **0** |
| Static route | **1** |
| EIGRP summary route | 5 |
| eBGP | **20** |
| EIGRP (internal) | **90** |
| IGRP (obsolete) | 100 |
| OSPF | **110** |
| IS-IS | **115** |
| RIP | **120** |
| EIGRP (external) | 170 |
| iBGP | **200** |
| Unknown / unreachable | 255 |

- মনে রাখার ক্রম: **C-S-eB-E-O-I-R-iB** = 0, 1, 20, 90, 110, 115, 120, 200।
- **AD vs metric:** AD ভিন্ন protocol-এর মধ্যে তুলনা করে; metric একই protocol-এর ভেতরে path তুলনা করে। RIP metric = hop count, OSPF = cost, EIGRP = composite (bandwidth + delay), BGP = attributes, metric বলে কিছু একক নেই।

**Exam trap:** eBGP (20) ও iBGP (200)-এর AD আলাদা। eBGP সবচেয়ে বিশ্বাসযোগ্য dynamic route, iBGP প্রায় সবচেয়ে কম। Static route-এর AD 1, 0 নয়; 0 শুধু directly connected।

## 54. How does distance vector routing work with Bellman-Ford?

প্রতিটি router শুধু জানে: (ক) প্রতিটি neighbor পর্যন্ত link cost, (খ) neighbor-রা যে **distance vector** পাঠায়। এর ভিত্তিতে Bellman-Ford equation দিয়ে নিজের table update করে এবং পরিবর্তন হলে নিজের vector neighbor-দের পাঠায়।

```text
Dx(y) = min over all neighbors v of  [ c(x,v) + Dv(y) ]

Dx(y)  = x থেকে y-এর least cost estimate
c(x,v) = x থেকে neighbor v-এর direct link cost
Dv(y)  = neighbor v-এর advertise করা y পর্যন্ত distance
```

- Algorithm **iterative, asynchronous, distributed**: কেউ পুরো topology জানে না।
- Next hop = যে neighbor v minimum দিয়েছে।

### How do the tables converge? (worked example, 5 nodes)

```mermaid
graph LR
  A ---|1| B
  A ---|5| C
  B ---|2| C
  B ---|4| D
  C ---|1| D
  C ---|6| E
  D ---|2| E
```

ধরা যাক সব router একসাথে (synchronous round-এ) vector বিনিময় করে। **Round 0**-এ প্রত্যেকে শুধু directly connected cost জানে:

| Round 0 | to A | to B | to C | to D | to E |
|---|---|---|---|---|---|
| A | 0 | 1 | 5 | ∞ | ∞ |
| B | 1 | 0 | 2 | 4 | ∞ |
| C | 5 | 2 | 0 | 1 | 6 |
| D | ∞ | 4 | 1 | 0 | 2 |
| E | ∞ | ∞ | 6 | 2 | 0 |

**Round 1, A-র হিসাব** (neighbor B cost 1, C cost 5; B ও C-এর round-0 vector ব্যবহার করে):

```text
DA(C) = min( 1 + DB(C), 5 + DC(C) ) = min(1+2, 5+0) = 3   via B
DA(D) = min( 1 + DB(D), 5 + DC(D) ) = min(1+4, 5+1) = 5   via B
DA(E) = min( 1 + DB(E), 5 + DC(E) ) = min(1+∞, 5+6) = 11  via C
```

| Round 1 | to A | to B | to C | to D | to E |
|---|---|---|---|---|---|
| A | 0 | 1 | 3 | 5 | 11 |
| B | 1 | 0 | 2 | 3 | 6 |
| C | 3 | 2 | 0 | 1 | 3 |
| D | 5 | 3 | 1 | 0 | 2 |
| E | 11 | 6 | 3 | 2 | 0 |

**Round 2:** `DA(D) = min(1+3, 5+1) = 4 via B`, `DA(E) = min(1+6, 5+3) = 7 via B`। B পায় `DB(E) = min(1+11, 2+3, 4+2) = 5`।

**Round 3:** `DA(E) = min(1+5, 5+3) = 6 via B`। এরপর round 4-এ কোনো পরিবর্তন নেই, অর্থাৎ **converged**।

| Final (round 3) | to A | to B | to C | to D | to E |
|---|---|---|---|---|---|
| A | 0 | 1 | 3 | 4 | 6 |
| B | 1 | 0 | 2 | 3 | 5 |
| C | 3 | 2 | 0 | 1 | 3 |
| D | 4 | 3 | 1 | 0 | 2 |
| E | 6 | 5 | 3 | 2 | 0 |

A-এর E পর্যন্ত estimate: ∞ → 11 → 7 → 6, শেষ path A-B-C-D-E (1+2+1+2 = 6)। খবর প্রতি round-এ এক hop করে ছড়ায়, তাই diameter যত বড়, convergence তত ধীর।

**Exam trap:** Bellman-Ford-এ router neighbor-এর **দেওয়া distance**-এর সাথে নিজের link cost যোগ করে; নিজের পুরো path জানে না। Direct link (A-C = 5) সবসময় best নয়: এখানে A থেকে C-তে best path B হয়ে (3)।

### What is the count-to-infinity problem? (example)

Topology: `A —1— B —1— C`। শুরুতে B-এর A পর্যন্ত distance 1, C-এর 2 (via B)। এখন A-B link ভেঙে গেল।

| Event | B-এর DB(A) | C-এর DC(A) |
|---|---|---|
| Link up অবস্থায় | 1 (direct) | 2 (via B) |
| Link down, B জানে A unreachable | ∞ | 2 |
| C তার পুরনো vector পাঠায় "A পর্যন্ত 2" | 1 + 2 = **3 (via C)** | 2 |
| B জানায় "A পর্যন্ত 3" | 3 | 1 + 3 = **4** |
| C জানায় "4" | **5** | 4 |
| … প্রতি exchange-এ 2 করে বাড়ে | … | … |
| RIP-এ 16-তে পৌঁছালে | 16 = unreachable | 16 |

- B-এর জানা নেই যে C-এর "2" path আসলে B-এর নিজের মধ্য দিয়েই ছিল। ফলে B ও C-এর মধ্যে **routing loop** তৈরি হয় এবং packet TTL শেষ না হওয়া পর্যন্ত ঘোরে।
- **"Good news travels fast, bad news travels slowly":** cost কমলে দ্রুত ছড়ায়, link ভাঙলে ধীরে।
- RIP তাই "infinity" = **16** নির্ধারণ করেছে, যাতে counting সীমিত সময়ে থামে।

### How is count-to-infinity prevented?

| Technique | কীভাবে কাজ করে |
|---|---|
| **Split horizon** | যে interface দিয়ে route শিখেছে, সেই interface দিয়ে ওই route আর advertise করে না (C, B-কে A-এর route বলবে না) |
| **Poison reverse** | Split horizon-এর শক্তিশালী রূপ: যে দিক থেকে শিখেছে সেই দিকে route পাঠায়, কিন্তু metric **infinity (16)** দিয়ে |
| **Route poisoning** | Route হারালে router নিজেই সেটি metric 16 দিয়ে সবাইকে advertise করে, যাতে সবাই দ্রুত মুছে ফেলে |
| **Hold-down timer** | Route down হওয়ার পর নির্দিষ্ট সময় (RIP: 180 s) ওই route সম্পর্কে **সমান বা খারাপ** metric-এর update অগ্রাহ্য করে; শুধু মূল source থেকে ভালো খবর গ্রহণ |
| **Triggered update** | 30 s অপেক্ষা না করে পরিবর্তন হওয়ামাত্র update পাঠায় (flash update) |
| **Maximum metric** | Infinity-কে ছোট সংখ্যায় (16) সীমাবদ্ধ করে counting থামায় |

**Exam trap:** Split horizon দুই router-এর loop ঠেকায়, কিন্তু **তিন বা তার বেশি router-এর loop** পুরোপুরি ঠেকাতে পারে না; তাই hold-down ও triggered update-ও লাগে। Route poisoning (নিজের হারানো route-কে 16 বলা) আর poison reverse (শেখা route-কে উল্টো দিকে 16 বলা) আলাদা।

## 55. How does RIP work, and how do RIPv1, RIPv2 and RIPng differ?

**RIP (Routing Information Protocol)** সবচেয়ে পুরনো ও সরল distance vector IGP।

- **Metric:** শুধু **hop count**; বৈধ মান 1–**15**, **16 = unreachable (infinity)**। Link-এর bandwidth দেখে না।
- **Update:** প্রতি **30 s** পুরো routing table neighbor-দের পাঠায় (একটি RIP message-এ সর্বোচ্চ 25 route)।
- **Transport:** **UDP port 520** (RIPng: UDP 521)। Application layer protocol হিসেবে গণ্য হয়, কারণ UDP-র উপরে চলে।
- **AD:** 120 (Cisco)। Equal-cost path-এ load balancing করতে পারে।
- সর্বোচ্চ 15 hop হওয়ায় ছোট network-এর জন্য উপযুক্ত।

### What are the RIP timers?

| Timer (Cisco default) | মান | কাজ |
|---|---|---|
| Update | **30 s** | Periodic full-table update |
| Invalid (timeout) | **180 s** | এত সময় update না এলে route invalid, metric 16 ধরা হয় |
| Hold-down | **180 s** | Invalid হওয়ার পর খারাপ/সমান metric-এর update অগ্রাহ্য |
| Flush (garbage collection) | **240 s** | শেষ update-এর পর থেকে 240 s-এ route table থেকে মুছে ফেলা |

**Exam trap:** Flush timer (240) গণনা শুরু হয় শেষ valid update থেকে, invalid timer-এর পর থেকে নয়; তাই invalid হওয়ার 60 s পর route মুছে যায়। RFC 2453-এ timeout 180 s ও তারপর garbage-collection 120 s; উপরের 180/180/240 মানগুলো Cisco default।

### How do RIPv1, RIPv2 and RIPng compare?

| বিষয় | RIPv1 | RIPv2 | RIPng |
|---|---|---|---|
| Standard | RFC 1058 | RFC 2453 | RFC 2080 |
| IP version | IPv4 | IPv4 | **IPv6** |
| Classful / classless | **Classful** (mask পাঠায় না) | **Classless** (mask পাঠায়, VLSM/CIDR) | Classless (prefix length) |
| Update পাঠানোর ঠিকানা | **Broadcast** 255.255.255.255 | **Multicast 224.0.0.9** | Multicast **FF02::9** |
| Authentication | নেই | আছে (plain text, MD5) | নিজস্ব নেই; IPv6 IPsec-এর উপর নির্ভর |
| Port | UDP 520 | UDP 520 | UDP **521** |
| অতিরিক্ত | – | Next-hop field, route tag | – |
| Max hop | 15 | 15 | 15 |

**Exam trap:** RIPv2-এর multicast address **224.0.0.9**; 224.0.0.5/6 হলো OSPF, 224.0.0.10 হলো EIGRP। RIPv1 broadcast করে, multicast নয়।

## 56. How does link state routing work, and how does Dijkstra find shortest paths?

Link state routing-এ প্রতিটি router পুরো topology-র একই map তৈরি করে, তারপর নিজে নিজে shortest path হিসাব করে।

1. **Neighbor discovery:** Hello packet দিয়ে directly connected neighbor খোঁজা।
2. **LSA তৈরি:** নিজের প্রতিটি link, neighbor ও cost নিয়ে **Link State Advertisement**।
3. **Flooding:** LSA area-র সব router-এ reliable flooding (sequence number ও age দিয়ে পুরনো copy চেনা যায়)।
4. **LSDB:** সব LSA জমে **Link State Database** তৈরি হয়; একই area-র সব router-এর LSDB **হুবহু এক**।
5. **SPF:** প্রতিটি router নিজেকে root ধরে **Dijkstra (Shortest Path First)** চালায়, ফলে একটি shortest-path tree।
6. Tree থেকে প্রতিটি destination-এর next hop বের করে routing table।

- Complexity: n node-এ সরল implementation O(n²); priority queue দিয়ে O((E + V) log V)।
- Link change হলে শুধু সেই LSA flood হয়, তারপর SPF আবার চলে, তাই দ্রুত converge করে।

### Worked Dijkstra example (6 nodes, source A)

```mermaid
graph LR
  A ---|2| B
  A ---|1| D
  A ---|5| C
  B ---|2| D
  B ---|3| C
  D ---|3| C
  D ---|1| E
  C ---|1| E
  C ---|5| F
  E ---|3| F
```

নিয়ম: প্রতি step-এ N' (finalized set)-এর বাইরে **সবচেয়ে ছোট D** নোডটি যোগ করা; তারপর তার neighbor v-এর জন্য `D(v) = min(D(v), D(u) + c(u,v))`। সমান হলে alphabetical। প্রতিটি cell = (distance, previous node); bold = এই row-এর পর যেটি finalize হবে; "–" = আগেই finalized।

| Step | N' | B | C | D | E | F |
|---|---|---|---|---|---|---|
| 0 | A | 2, A | 5, A | **1, A** | ∞ | ∞ |
| 1 | A D | **2, A** | 4, D | – | 2, D | ∞ |
| 2 | A D B | – | 4, D | – | **2, D** | ∞ |
| 3 | A D B E | – | **3, E** | – | – | 5, E |
| 4 | A D B E C | – | – | – | – | **5, E** |
| 5 | A D B E C F | – | – | – | – | – |

ব্যাখ্যা:
- Step 1 (D যোগ): C = min(5, 1+3) = 4 via D; E = 1+1 = 2 via D; B = min(2, 1+2) = 2, বদলায় না।
- Step 1-এ B ও E দুটোই 2; tie-break-এ B আগে। B যোগ করায় C = min(4, 2+3) = 4, বদলায় না।
- Step 3 (E যোগ): C = min(4, 2+1) = **3** via E; F = 2+3 = 5 via E।
- Step 4 (C যোগ): F = min(5, 3+5) = 5, বদলায় না।

A-এর ফলাফল (shortest-path tree থেকে forwarding table):

| Destination | Cost | Path | Next hop |
|---|---|---|---|
| B | 2 | A-B | B |
| C | 3 | A-D-E-C | D |
| D | 1 | A-D | D |
| E | 2 | A-D-E | D |
| F | 5 | A-D-E-F | D |

**Exam trap:** Dijkstra **negative edge weight** নিয়ে কাজ করে না (Bellman-Ford করে, কিন্তু negative cycle থাকলে নয়)। Routing-এ cost কখনো negative নয়, তাই সমস্যা হয় না। A থেকে C-এর direct link (5) best নয়; best 3, তিন hop-এ।

## 57. How does OSPF work?

**OSPF (Open Shortest Path First)** একটি open standard, classless, link state IGP। OSPFv2 (IPv4) = RFC 2328; OSPFv3 (IPv6) = RFC 5340।

| Item | মান |
|---|---|
| Transport | সরাসরি IP-এর উপরে, **IP protocol number 89** (TCP/UDP নয়) |
| AllSPFRouters | **224.0.0.5** (IPv6: FF02::5) |
| AllDRouters (DR/BDR) | **224.0.0.6** (IPv6: FF02::6) |
| AD (Cisco) | 110 |
| Metric | Cost (bandwidth ভিত্তিক), hop limit নেই |
| Hello / Dead (broadcast, point-to-point) | **10 s / 40 s** (NBMA: 30 / 120) |
| Algorithm | Dijkstra SPF |

OSPF-এর 5 ধরনের packet: **Hello**, **DBD** (Database Description), **LSR** (Link State Request), **LSU** (Link State Update), **LSAck**।

### How is OSPF cost calculated? (example)

```text
Cost = Reference bandwidth / Interface bandwidth       (Cisco default reference = 100 Mbps)
Result integer; minimum 1

10 Mbps Ethernet      : 100 / 10    = 10
100 Mbps FastEthernet : 100 / 100   = 1
T1 (1.544 Mbps)       : 100 / 1.544 = 64.77  -> 64
1 Gbps                : 100 / 1000  = 0.1    -> 1   (FastEthernet-এর সমান!)
```

Path-এর cost = পথে **outgoing interface-গুলোর cost-এর যোগফল**।

উদাহরণ: R1 থেকে R3-এ দুই path।
- Path 1: R1 → R3 সরাসরি T1 link: cost **64**, hop 1।
- Path 2: R1 → R2 → R4 → R3, তিনটি FastEthernet link: 1 + 1 + 1 = **3**, hop 3।
- OSPF path 2 নেবে (3 < 64); RIP path 1 নেবে (1 hop < 3 hop)।

1 Gbps ও 10 Gbps-কে আলাদা করতে reference বাড়াতে হয়: `auto-cost reference-bandwidth 100000` (Mbps-এ) দিলে 1 Gbps = 100, 10 Gbps = 10। সব router-এ একই মান দিতে হবে।

**Exam trap:** Default reference-এ 100 Mbps, 1 Gbps ও 10 Gbps সবার cost 1। Cost interface-এর **outbound** দিকে গোনা হয়, এবং reference bandwidth-এর unit **Mbps**।

### How are Router ID, neighbors and adjacency formed?

**Router ID (RID):** 32-bit, dotted-decimal আকারে লেখা। নির্বাচনের ক্রম:
1. `router-id` command দিয়ে manually set করা মান।
2. না থাকলে সবচেয়ে বড় **loopback** interface IP।
3. না থাকলে সবচেয়ে বড় active physical interface IP।

**Neighbor হতে Hello-তে যা মিলতে হবে:** area ID, Hello ও Dead interval, subnet ও mask, authentication, stub area flag। (Full adjacency-র জন্য MTU-ও মেলা দরকার।)

**Neighbor states:**

```mermaid
graph LR
  A[Down] --> B[Init<br/>Hello পেয়েছে]
  B --> C[2-Way<br/>নিজের RID দেখেছে]
  C --> D[ExStart<br/>Master/Slave ঠিক]
  D --> E[Exchange<br/>DBD বিনিময়]
  E --> F[Loading<br/>LSR/LSU]
  F --> G[Full<br/>LSDB synced]
```

- **2-Way:** bidirectional communication নিশ্চিত; এখানে DR/BDR election হয়।
- Multi-access network-এ দুই DROther পরস্পরের সাথে **2-Way**-তেই থাকে; Full হয় শুধু DR ও BDR-এর সাথে।
- NBMA-তে অতিরিক্ত **Attempt** state আছে।

### How are the DR and BDR elected?

Broadcast/multi-access segment (যেমন Ethernet)-এ n router-এর full mesh adjacency হলে n(n−1)/2 adjacency লাগে (10 router-এ 45)। তাই একটি **DR (Designated Router)** ও backup **BDR** বাছা হয়; সবাই শুধু DR/BDR-এর সাথে Full হয়।

1. সর্বোচ্চ **OSPF interface priority** (0–255, default **1**) জেতে।
2. Tie হলে সর্বোচ্চ **Router ID**।
3. Priority **0** = কখনো DR/BDR হবে না।
4. Election **non-preemptive**: পরে বেশি priority-র router এলেও বর্তমান DR থাকে; DR down হলে BDR DR হয় এবং নতুন BDR election হয়।

- DROther → DR/BDR: 224.0.0.6-এ পাঠায়; DR → সবাই: 224.0.0.5-এ পাঠায়।
- Point-to-point link-এ DR/BDR election হয় না।

**Exam trap:** DR election-এ প্রথমে **priority**, তারপর RID; সর্বোচ্চ IP নয় (RID না থাকলে IP থেকে RID আসে, সেটি আলাদা ধাপ)। DR নির্বাচন হয় প্রতি **segment/interface**-এ, পুরো area-য় একটি নয়।

### How do areas, ABR and ASBR work?

- **Area:** LSDB ও SPF হিসাবকে ছোট রাখতে AS-কে ভাগ করা। Area-র ভেতরে topology change শুধু ওই area-য় SPF চালায়।
- **Area 0 (backbone):** সব non-backbone area অবশ্যই Area 0-এর সাথে যুক্ত থাকবে (না পারলে **virtual link**)। Inter-area traffic Area 0 হয়ে যায়, ফলে inter-area loop হয় না।
- **Internal router:** সব interface একই area-য়।
- **ABR (Area Border Router):** একাধিক area-য় interface; প্রতি area-র আলাদা LSDB রাখে, summary (Type 3) তৈরি করে।
- **ASBR (AS Boundary Router):** OSPF-এর বাইরের route (static, BGP, RIP) redistribute করে OSPF-এ আনে (Type 5)।

| LSA type | নাম | কে তৈরি করে | Scope |
|---|---|---|---|
| 1 | Router LSA | প্রতিটি router | নিজ area |
| 2 | Network LSA | DR | নিজ area |
| 3 | Summary LSA | ABR | অন্য area-য় |
| 4 | ASBR Summary | ABR | ASBR-এর অবস্থান জানায় |
| 5 | AS External | ASBR | পুরো AS (stub area বাদে) |
| 7 | NSSA External | NSSA-র ASBR | NSSA-র ভেতরে; ABR-এ Type 5 হয় |

- **Stub area:** Type 5 ঢোকে না, ABR default route দেয়। **Totally stubby** (Cisco): Type 3, 4, 5-ও বন্ধ, শুধু default। **NSSA:** stub, তবে ভেতরে ASBR থাকতে পারে (Type 7)।

**Exam trap:** OSPF area boundary **router-এর ভেতরে** (ABR-এর interface আলাদা area-য়), IS-IS-এ boundary **link-এ**। ABR ও ASBR এক router-ও হতে পারে।

### How do OSPF and RIP compare?

| বিষয় | RIP | OSPF |
|---|---|---|
| Type | Distance vector | Link state |
| Algorithm | Bellman-Ford | Dijkstra (SPF) |
| Metric | Hop count | Cost (bandwidth) |
| Max hop | 15 | সীমা নেই |
| Update | প্রতি 30 s পুরো table | Change হলে শুধু LSA; প্রতি 30 min LSA refresh |
| Transport | UDP 520 | IP protocol 89 |
| Multicast | 224.0.0.9 (v2) | 224.0.0.5 / 224.0.0.6 |
| Convergence | ধীর, count-to-infinity | দ্রুত |
| Hierarchy | Flat | Area-ভিত্তিক |
| VLSM | শুধু v2 | হ্যাঁ |
| AD (Cisco) | 120 | 110 |
| Resource | কম CPU/memory | বেশি CPU/memory |
| উপযুক্ত | ছোট, সরল network | মাঝারি থেকে বড় enterprise |

## 58. What are EIGRP and IS-IS?

### How does EIGRP work?

**EIGRP (Enhanced Interior Gateway Routing Protocol)** Cisco-র তৈরি **advanced distance vector** protocol; পুরনো বইয়ে "**hybrid**" বলা হয়, কারণ distance vector হলেও link state-এর মতো hello দিয়ে neighbor রাখে এবং শুধু পরিবর্তন হলে partial update পাঠায়। 2016-এ RFC 7868 (informational) হিসেবে প্রকাশিত।

| Item | মান |
|---|---|
| Transport | IP protocol **88**, নিজস্ব RTP (Reliable Transport Protocol) |
| Multicast | **224.0.0.10** (IPv6: FF02::A) |
| AD (Cisco) | Internal 90, external 170, summary 5 |
| Hello / Hold (LAN) | 5 s / 15 s |
| Algorithm | **DUAL** (Diffusing Update Algorithm), loop-free |
| Max hop | Default 100, সর্বোচ্চ 255 |

**Composite metric:** K-value দিয়ে bandwidth, delay, reliability, load মিশ্রিত; default-এ শুধু **bandwidth ও delay** (K1 = K3 = 1)। MTU metric-এ ব্যবহৃত হয় না।

```text
Metric = 256 x ( 10^7 / minimum bandwidth in kbps  +  total delay in tens of microseconds )

উদাহরণ: path-এ একটি T1 (1544 kbps, delay 20000 us) ও একটি FastEthernet (delay 100 us)
  10^7 / 1544        = 6476      (integer)
  (20000 + 100) / 10 = 2010
  Metric = 256 x (6476 + 2010) = 2,172,416
```

**DUAL terms:**
- **Feasible Distance (FD):** এই router থেকে destination-এর best total metric।
- **Reported (Advertised) Distance (RD):** neighbor-এর নিজের থেকে destination-এর distance।
- **Successor:** সর্বনিম্ন FD-ওয়ালা next hop (primary route, routing table-এ যায়)।
- **Feasible Successor (FS):** backup next hop, topology table-এ থাকে। শর্ত (**feasibility condition**): neighbor-এর **RD < বর্তমান successor-এর FD**। এই শর্ত loop-free হওয়ার গ্যারান্টি দেয়।
- Successor fail হলে FS থাকলে তাৎক্ষণিক switch (query লাগে না); না থাকলে route **Active** হয়ে neighbor-দের Query পাঠায়।
- উদাহরণ: successor-এর FD = 10। Neighbor X-এর RD 8 (< 10) হলে X feasible successor; neighbor Y-এর RD 12 হলে Y feasible successor নয় (Y-এর path হয়তো এই router হয়েই যায়, loop-এর ঝুঁকি)।
- `variance` command দিয়ে **unequal-cost load balancing** করা যায় (শুধু FS route-গুলোতে)।

**Exam trap:** EIGRP-এর AD দুটো: internal 90, external 170। Feasibility condition-এ তুলনা হয় neighbor-এর **RD** বনাম successor-এর **FD**; neighbor দিয়ে মোট cost নয়।

### What is IS-IS?

**IS-IS (Intermediate System to Intermediate System, ISO 10589)** OSPF-এর মতো একটি link state IGP যা Dijkstra SPF ব্যবহার করে, কিন্তু এটি IP-এর উপরে নয়, সরাসরি **Layer 2-এর উপরে (OSI CLNS)** চলে এবং Integrated IS-IS (RFC 1195) দিয়ে IP route বহন করে। Router-কে বলা হয় IS, host-কে ES; hierarchy দুই level-এর: **Level 1** (area-র ভেতরে), **Level 2** (backbone), L1/L2 router দুটোই করে, এবং area boundary পড়ে link-এ। AD 115 (Cisco); Cisco-তে default interface metric 10। IP-এর উপর নির্ভর না করায় IPv6 যোগ করা সহজ ছিল এবং IP-ভিত্তিক attack থেকে কিছুটা সুরক্ষিত, তাই বড় ISP ও carrier backbone-এ জনপ্রিয়।

**Exam trap:** IS-IS-এর packet IP packet নয়, তাই কোনো IP protocol number নেই (OSPF 89, EIGRP 88)।

## 59. How does BGP work?

**BGP-4 (Border Gateway Protocol, RFC 4271)** Internet-এর একমাত্র EGP; একটি **path vector** protocol যা AS-গুলোর মধ্যে reachability ও policy বিনিময় করে।

| Item | মান |
|---|---|
| Transport | **TCP port 179** (reliable, তাই periodic full update লাগে না) |
| Message types | OPEN, UPDATE, KEEPALIVE, NOTIFICATION (+ ROUTE-REFRESH) |
| Timers (Cisco default) | Keepalive 60 s, Hold 180 s |
| Neighbor states | Idle → Connect → Active → OpenSent → OpenConfirm → **Established** |
| AD (Cisco) | eBGP 20, iBGP 200 |
| Peer | Manually configure করতে হয়; neighbor auto-discovery নেই |

- Session শুরুতে full table বিনিময়, তারপর শুধু incremental UPDATE (নতুন prefix বা withdrawal)।
- BGP metric দিয়ে "দ্রুততম" path খোঁজে না; **attribute ও policy** দিয়ে best path বেছে নেয়।

### How do eBGP and iBGP differ?

| বিষয় | eBGP | iBGP |
|---|---|---|
| Peer | ভিন্ন AS-এর router | একই AS-এর router |
| AS_PATH | Advertise করার সময় নিজের ASN **prepend** করে | পরিবর্তন করে না |
| AD (Cisco) | 20 | 200 |
| Peer অবস্থান | সাধারণত directly connected (default TTL 1) | যেকোনো জায়গায়, IGP দিয়ে reachable (প্রায়ই loopback) |
| NEXT_HOP | নিজের address-এ বদলায় | Default-এ বদলায় না (`next-hop-self` লাগে) |
| Loop prevention | AS_PATH | **iBGP split horizon**: iBGP থেকে শেখা route অন্য iBGP peer-কে পাঠায় না |

iBGP split horizon-এর কারণে AS-এর ভেতরে **full mesh** লাগে: n router-এ n(n−1)/2 session (10 router = 45, 100 router = 4950)। সমাধান: **route reflector** বা **confederation**।

### What are the key BGP attributes and the best-path order?

| Attribute | Category | ব্যবহার |
|---|---|---|
| ORIGIN | Well-known mandatory | Route কোথা থেকে: IGP (i) < EGP (e) < Incomplete (?) |
| AS_PATH | Well-known mandatory | পার হওয়া AS-এর তালিকা |
| NEXT_HOP | Well-known mandatory | পরের hop-এর IP |
| LOCAL_PREF | Well-known discretionary | AS থেকে **বের হওয়ার** পছন্দ; default 100; শুধু iBGP-তে ঘোরে |
| MED (MULTI_EXIT_DISC) | Optional non-transitive | Neighbor AS-কে বলা "এই দিক দিয়ে **ঢোকো**"; কম ভালো |
| COMMUNITY | Optional transitive | Route-এ tag, policy-র জন্য |
| Weight | Cisco proprietary, attribute নয় | শুধু local router-এ; বেশি ভালো |

Best-path selection (Cisco, সরলীকৃত; প্রথম যে ধাপে পার্থক্য পাওয়া যায় সেখানেই সিদ্ধান্ত):

1. সর্বোচ্চ **Weight** (Cisco-only, local router)।
2. সর্বোচ্চ **LOCAL_PREF** (পুরো AS-এর exit policy)।
3. Locally originated route (network/aggregate command)।
4. সবচেয়ে ছোট **AS_PATH**।
5. সর্বনিম্ন **ORIGIN** (IGP < EGP < Incomplete)।
6. সর্বনিম্ন **MED**।
7. eBGP > iBGP।
8. Next hop পর্যন্ত সর্বনিম্ন IGP metric।
9. শেষ tie-breaker: সবচেয়ে পুরনো eBGP route, তারপর সর্বনিম্ন BGP router ID।

**Exam trap:** Weight ও LOCAL_PREF-এ **বেশি** ভালো; AS_PATH, ORIGIN, MED-এ **কম** ভালো। LOCAL_PREF outbound traffic নিয়ন্ত্রণ করে, MED ও AS_PATH prepending inbound traffic প্রভাবিত করতে ব্যবহৃত হয়।

### How does AS_PATH prevent loops?

- eBGP peer-কে route পাঠানোর সময় router নিজের ASN AS_PATH-এর শুরুতে যোগ করে।
- Route গ্রহণের সময় AS_PATH-এ **নিজের ASN** থাকলে route বাতিল করা হয়, কারণ সেটি loop।

```text
AS 65001 advertises 198.51.100.0/24      AS_PATH: 65001
AS 65002 receives, sends to AS 65003     AS_PATH: 65002 65001
AS 65003 sends back to AS 65001          AS_PATH: 65003 65002 65001
AS 65001 sees its own ASN 65001 -> DROP (loop)
```

- **AS_PATH prepending:** নিজের ASN কয়েকবার যোগ করে path লম্বা দেখানো, যাতে অন্যরা এই দিক কম পছন্দ করে (inbound traffic engineering)।

### What is the difference between peering and transit?

| বিষয় | Transit | Peering |
|---|---|---|
| সম্পর্ক | Customer–provider | সমকক্ষ দুই network |
| টাকা | Customer provider-কে টাকা দেয় | সাধারণত settlement-free (কেউ কাউকে দেয় না) |
| কোন route পাওয়া যায় | পুরো Internet (full table বা default) | শুধু peer-এর নিজের ও তার customer-দের prefix |
| কোথায় | Direct link | Private interconnect বা **IXP** (Internet Exchange Point; বাংলাদেশে BDIX) |

- **Tier 1 network:** কাউকে transit-এর টাকা না দিয়ে শুধু peering দিয়ে পুরো Internet-এ পৌঁছাতে পারে।
- IXP-তে local traffic দেশের ভেতরে থাকে, ফলে latency ও international bandwidth খরচ কমে।

### Which well-documented BGP incidents should you know?

| ঘটনা | এক লাইনে |
|---|---|
| **AS7007 (1997)** | একটি ছোট ISP ভুল করে Internet-এর বিশাল অংশের route-কে নিজের হিসেবে advertise করে, ব্যাপক outage |
| **Pakistan Telecom–YouTube (Feb 2008)** | দেশের ভেতরে YouTube block করতে AS17557 YouTube-এর /22-এর ভেতরের একটি **more-specific /24** advertise করে; সেটি বাইরে ছড়িয়ে longest prefix match-এর কারণে বিশ্বজুড়ে YouTube traffic ভুল দিকে যায় (প্রায় 2 ঘণ্টা) |
| **Amazon Route 53 hijack (Apr 2018)** | Route 53 DNS prefix hijack করে fake DNS উত্তর দিয়ে MyEtherWallet ব্যবহারকারীদের cryptocurrency চুরি |
| **Facebook outage (Oct 4, 2021)** | Backbone maintenance-এর ভুল command-এর পর Facebook-এর DNS server-গুলো নিজেদের prefix-এর BGP route withdraw করে; প্রায় 6 ঘণ্টা Facebook, Instagram, WhatsApp বন্ধ |

**সুরক্ষা:** prefix filter ও max-prefix limit, **RPKI** (ROA দিয়ে কোন AS কোন prefix originate করতে পারে তা যাচাই, Route Origin Validation), BGPsec, IRR-ভিত্তিক filter।

**Exam trap:** BGP hijack-এ more-specific prefix সবচেয়ে বিপজ্জনক, কারণ AD বা AS_PATH নয়, **longest prefix match** সবার আগে কাজ করে। Facebook 2021 hijack ছিল না, নিজেদের config ভুলে route withdrawal।

## 60. Which other routing concepts are commonly asked?

### What are unicast, multicast, broadcast and anycast routing?

| ধরন | Delivery | উদাহরণ |
|---|---|---|
| **Unicast** | One-to-one | সাধারণ web traffic |
| **Broadcast** | One-to-all (একই broadcast domain-এ) | ARP request, DHCP Discover; router broadcast forward করে না |
| **Multicast** | One-to-many (যারা group-এ join করেছে) | IPTV, OSPF/RIPv2 update, stock ticker |
| **Anycast** | One-to-nearest: একই IP একাধিক জায়গা থেকে advertise, BGP সবচেয়ে কাছেরটিতে নেয় | DNS root server, 1.1.1.1 / 8.8.8.8, CDN |

**Exam trap:** IPv6-এ **broadcast নেই**; তার জায়গায় multicast (যেমন all-nodes FF02::1) ও anycast। Anycast-এ "nearest" মানে routing-এর দৃষ্টিতে নিকটতম (BGP path), ভৌগোলিক দূরত্ব নয়।

### How does multicast routing work (IGMP, PIM)?

- **IGMP (IP protocol 2):** host ও তার local router-এর মধ্যে; host জানায় কোন multicast group-এ join বা leave করছে। IGMPv2-তে Leave message, IGMPv3-তে source-specific join (SSM)। IPv6-এ সমতুল্য **MLD**। Switch-এ **IGMP snooping** শুধু আগ্রহী port-এ multicast পাঠায়।
- **PIM (Protocol Independent Multicast):** router-দের মধ্যে multicast distribution tree তৈরি করে; নিজস্ব topology protocol নেই, unicast routing table দিয়ে **RPF (Reverse Path Forwarding) check** করে। **PIM-DM** = flood and prune; **PIM-SM** = explicit join, Rendezvous Point (RP)-কেন্দ্রিক shared tree।

### What is policy-based routing?

- সাধারণ routing শুধু **destination IP** দেখে। **PBR** অন্য শর্তে (source IP, protocol, port, packet size, DSCP) next hop বেছে নেয় এবং routing table override করে।
- উদাহরণ: অফিসের Guest VLAN-এর traffic সস্তা ISP দিয়ে, ERP traffic dedicated link দিয়ে।
- Cisco-তে `route-map` + `set ip next-hop`, interface-এ `ip policy route-map`; Linux-এ `ip rule` দিয়ে একাধিক routing table।
- শুধু **ingress interface**-এ আসা packet-এ প্রয়োগ হয়; router-এর নিজের তৈরি traffic-এ আলাদা config লাগে।

### What is route redistribution?

- একটি routing protocol (বা static/connected)-এর route অন্য protocol-এ inject করা, যেমন RIP-এর route OSPF-এ। Merger বা migration-এর সময় দরকার হয়।
- ভিন্ন protocol-এর metric তুলনীয় নয় (hop বনাম cost), তাই **seed metric** নির্ধারণ করতে হয়।
  - Cisco-তে RIP-এ redistribute করলে default seed metric **infinity**, তাই metric না দিলে route advertise হয় না।
  - OSPF-এ redistribute করা route default-এ **E2** (external cost স্থির থাকে); **E1**-এ internal cost যোগ হয়।
- দুই জায়গায় mutual redistribution করলে **routing loop** ও suboptimal path হতে পারে; route tag, distribute-list বা AD সমন্বয় দিয়ে ঠেকানো হয়।

**Exam trap:** Redistribution করা route সেই protocol-এর **external** route হয়ে যায়; EIGRP-এ external route-এর AD 170, internal-এর 90।

### What is ECMP?

- **Equal-Cost Multi-Path:** একই destination-এর সমান metric-এর একাধিক path থাকলে সবগুলো table-এ install করে load ভাগ করা।
- সাধারণত **per-flow hashing** (source/destination IP, port, protocol = 5-tuple): একই flow একই path-এ যায়, ফলে TCP packet reordering হয় না। Per-packet load balancing reordering ঘটায়।
- OSPF, IS-IS, RIP ও BGP (`maximum-paths`) ECMP support করে। EIGRP `variance` দিয়ে **unequal-cost** load balancing-ও পারে।
### What causes routing loops, and how does TTL help?

- **কারণ:** distance vector count-to-infinity, convergence চলাকালীন অসঙ্গত table (micro-loop), ভুল static route (দুই router একে অপরকে next hop দেখায়), mutual redistribution।
- **TTL (IPv4) / Hop Limit (IPv6):** 8-bit field, প্রতি router 1 কমায়। 0 হলে packet drop হয় এবং sender-কে **ICMP Time Exceeded (Type 11, Code 0)** পাঠানো হয়। এটি loop ঠিক করে না, শুধু packet-কে চিরকাল ঘুরতে দেয় না। Initial TTL OS অনুযায়ী ভিন্ন (সাধারণত Linux 64, Windows 128)।
- **প্রতিরোধ:** split horizon, poison reverse, hold-down (DV); link state-এ পুরো topology map; BGP-এ AS_PATH; Layer 2 loop-এর জন্য STP (বিস্তারিত: Data Link Layer chapter)।
- **traceroute / tracert:** TTL 1, 2, 3… দিয়ে packet পাঠিয়ে প্রতিটি hop-এর ICMP Time Exceeded থেকে path বের করে; একই IP বারবার এলে loop বোঝা যায় (বিস্তারিত: Application Protocols, Ports & Tools chapter)।

**Exam trap:** TTL ক্ষেত্রটি সময় (seconds) নয়, **hop count** হিসেবে কমে। Layer 2 Ethernet frame-এ TTL নেই, তাই switching loop-এ broadcast storm হয়; Layer 3 loop-এ TTL শেষে packet মরে যায়।
