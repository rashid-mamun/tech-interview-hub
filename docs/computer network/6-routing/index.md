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

## 52. How do static and dynamic routing differ?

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
- **AD vs metric:** AD ভিন্ন protocol-এর মধ্যে তুলনা করে; metric একই protocol-এর ভেতরে path তুলনা করে। RIP metric = hop count, OSPF = cost, EIGRP = composite (bandwidth + delay), BGP = attributes (MED attribute-কেই BGP-র "metric" বলা হয়)।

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
| **Hold-down timer** | Route down হওয়ার পর নির্দিষ্ট সময় (RIP: 180 s) ওই route সম্পর্কে **সমান বা খারাপ** metric-এর update অগ্রাহ্য করে; শুধু **ভালো metric**-এর update (মূল বা অন্য যেকোনো neighbor থেকে) গ্রহণ করে |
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

### What causes routing loops, and how does TTL help?

- **কারণ:** distance vector count-to-infinity, convergence চলাকালীন অসঙ্গত table (micro-loop), ভুল static route (দুই router একে অপরকে next hop দেখায়), mutual redistribution।
- **TTL (IPv4) / Hop Limit (IPv6):** 8-bit field, প্রতি router 1 কমায়। 0 হলে packet drop হয় এবং sender-কে **ICMP Time Exceeded (Type 11, Code 0)** পাঠানো হয়। এটি loop ঠিক করে না, শুধু packet-কে চিরকাল ঘুরতে দেয় না। Initial TTL OS অনুযায়ী ভিন্ন (সাধারণত Linux 64, Windows 128)।
- **প্রতিরোধ:** split horizon, poison reverse, hold-down (DV); link state-এ পুরো topology map; BGP-এ AS_PATH; Layer 2 loop-এর জন্য STP (বিস্তারিত: Data Link Layer chapter)।
- **traceroute / tracert:** TTL 1, 2, 3… দিয়ে packet পাঠিয়ে প্রতিটি hop-এর ICMP Time Exceeded থেকে path বের করে; একই IP বারবার এলে loop বোঝা যায় (ICMP-এর বিস্তারিত: IP Addressing chapter)।

**Exam trap:** TTL ক্ষেত্রটি সময় (seconds) নয়, **hop count** হিসেবে কমে। Layer 2 Ethernet frame-এ TTL নেই, তাই switching loop-এ broadcast storm হয়; Layer 3 loop-এ TTL শেষে packet মরে যায়।
