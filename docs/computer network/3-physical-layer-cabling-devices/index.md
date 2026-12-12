---
sidebar_position: 3
title: 'Physical Layer, Cabling & Devices'
---

## 17. What is a network topology, and how do bus, star, ring, mesh, tree and hybrid compare?

Topology হলো device ও link কীভাবে সাজানো তার নকশা। **Physical topology** = cable আসলে কীভাবে লাগানো; **logical topology** = data কীভাবে চলে। যেমন hub-based Ethernet physically star কিন্তু logically bus; Token Ring physically star (MAU) কিন্তু logically ring।

### How do the main topologies compare?

| Topology | গঠন | সুবিধা | অসুবিধা | Link/node fail হলে |
| --- | --- | --- | --- | --- |
| Bus | একটি backbone cable, দুই প্রান্তে terminator | কম cable, সস্তা, সহজ | collision বেশি, troubleshoot কঠিন, scale হয় না | backbone কাটলে পুরো network down; একটি node fail হলে বাকিরা চলে |
| Star | সব node একটি central hub/switch-এ | সহজ install, fault isolate সহজ, node যোগ সহজ | central device = single point of failure, বেশি cable | একটি link কাটলে শুধু সেই node বিচ্ছিন্ন; central device fail হলে সব down |
| Ring | প্রতিটি node দুই প্রতিবেশীর সাথে, data এক দিকে (token passing) | collision নেই, load-এ predictable | একটি break পুরো ring ভাঙে, node যোগ করতে ring ভাঙতে হয় | single ring-এ এক link/node fail = পুরো network down; dual ring (FDDI) উল্টো দিকে wrap করে টিকে থাকে |
| Mesh (full) | প্রতিটি node বাকি সবার সাথে সরাসরি | সর্বোচ্চ redundancy, dedicated link, privacy | cable ও port খরচ অনেক, install কঠিন | একটি link fail হলে বিকল্প path থাকে; শুধু সেই node-এর নিজের সংযোগ হারায় |
| Tree | কয়েকটি star hierarchy-তে (root → branch) | বড় network-এ scalable, segment আলাদা manage | root/backbone fail হলে নিচের পুরো branch বিচ্ছিন্ন | upper-level link fail হলে তার নিচের subtree বিচ্ছিন্ন |
| Hybrid | দুই বা ততোধিক topology মিলিয়ে (star-bus, star-ring) | flexible, প্রয়োজন অনুযায়ী design | design ও management জটিল, খরচ বেশি | কোন অংশে fail তার ওপর নির্ভর করে |

### How many links does a full mesh need?

- n device-এর full mesh-এ **links = n(n−1)/2** (duplex link ধরে)।
- প্রতিটি device-এ **I/O port = n−1**।
- Simplex link ধরলে links = n(n−1)।
- তুলনা: star-এ n টি link, ring-এ n টি link, bus-এ 1 টি backbone + n টি drop line।

```text
Worked example: 8 টি office router full mesh-এ যুক্ত করতে হবে।
Links          = 8 × (8 − 1) / 2 = 8 × 7 / 2 = 28
Port per router = 8 − 1 = 7
মোট port       = 8 × 7 = 56  (= 2 × 28, প্রতিটি link দুই প্রান্তে একটি করে port খায়)
```

- **Partial mesh**: শুধু গুরুত্বপূর্ণ node-গুলোর মধ্যে একাধিক path; WAN/ISP backbone-এ বেশি দেখা যায়।

**Exam trap:** Full mesh-এ link সংখ্যা n(n−1)/2, কিন্তু প্রতিটি device-এর port n−1; MCQ-তে দুটো option পাশাপাশি থাকে। 5 device → 10 link, 4 port each; 10 device → 45 link।

**Exam trap:** Star topology-তে single point of failure হলো central hub/switch, কোনো cable নয়। Bus-এ single point of failure হলো backbone cable।

---

## 18. What are the transmission modes, and how do serial vs parallel and synchronous vs asynchronous differ?

### What are simplex, half-duplex and full-duplex?

| Mode | Direction | উদাহরণ |
| --- | --- | --- |
| Simplex | শুধু এক দিকে, সবসময় | keyboard → computer, TV/radio broadcast, monitor-এ output |
| Half-duplex | দুই দিকেই, কিন্তু একসাথে নয় (পালা করে) | walkie-talkie, hub-based Ethernet, Wi-Fi (shared channel) |
| Full-duplex | দুই দিকেই একসাথে | telephone, switch port-এ Ethernet (প্রতিটি port আলাদা TX/RX pair) |

- Full-duplex-এ collision হয় না, তাই CSMA/CD লাগে না; effective capacity দুই দিক মিলিয়ে দ্বিগুণ (100 Mbps full-duplex = প্রতি দিকে 100 Mbps)।
- **Duplex mismatch** (এক প্রান্ত half, অন্য প্রান্ত full) হলে late collision, CRC error ও খুব ধীর throughput হয়।

### How does serial differ from parallel transmission?

| বিষয় | Serial | Parallel |
| --- | --- | --- |
| পদ্ধতি | এক wire/channel-এ একটার পর একটা bit | একসাথে একাধিক bit, আলাদা wire-এ (যেমন 8 bit একসাথে) |
| Distance | দীর্ঘ দূরত্বে উপযোগী | ছোট দূরত্ব; দীর্ঘ হলে **skew** ও crosstalk |
| খরচ | কম wire, সস্তা | বেশি wire, দামি |
| উদাহরণ | USB, Ethernet, SATA, PCIe, RS-232 | পুরোনো printer port (IEEE 1284), PATA/IDE, CPU-এর ভেতরের bus |

- আধুনিক high-speed link প্রায় সবই serial, কারণ parallel wire-এ সব bit একই সময়ে পৌঁছানো (clock skew) কঠিন।

### How does synchronous differ from asynchronous transmission?

- **Asynchronous**: প্রতিটি character/byte-এর আগে **start bit** ও পরে **stop bit**; sender ও receiver-এর clock share হয় না। Byte-গুলোর মাঝে gap অনিয়মিত হতে পারে। উদাহরণ: UART, RS-232, keyboard।
- **Synchronous**: sender ও receiver একই clock-এ (আলাদা clock line বা signal থেকে clock recovery); data বড় block/frame-এ, byte-এর মাঝে gap নেই। উদাহরণ: Ethernet, SONET, HDLC।
- **Isochronous**: নির্দিষ্ট ও স্থির হারে data (real-time audio/video), যেমন USB audio।

```text
Async overhead (8N1: 1 start + 8 data + 1 stop = 10 bit per byte)
Efficiency = 8 / 10 = 80%   → 20% overhead
9600 bps line-এ সর্বোচ্চ 9600 / 10 = 960 byte/s
```

**Exam trap:** Asynchronous মানে "byte-এর ভেতরে timing নেই" নয়; প্রতিটি byte-এর ভেতরে bit timing ঠিকই থাকে, শুধু byte-গুলোর মাঝের সময় অনির্দিষ্ট। Start/stop bit থাকলে সেটি asynchronous।

**Exam trap:** Walkie-talkie = half-duplex, TV broadcast = simplex, telephone = full-duplex। Hub-এ connected device সবসময় half-duplex।

---

## 19. What is twisted-pair cabling, and how do UTP, STP and the cable categories differ?

Twisted pair-এ দুটি insulated copper wire একে অপরকে পেঁচিয়ে একটি pair তৈরি করে; Ethernet cable-এ 4 টি pair (8 টি wire) থাকে।

### Why are the wires twisted?

- Pair-এর দুই wire-এ **differential signal** যায় (একটি +, অন্যটি −)। বাইরের **EMI** দুই wire-এ প্রায় সমানভাবে লাগে, receiver পার্থক্য নেয় বলে noise বাতিল হয়ে যায় (common-mode rejection)।
- Twist-এর কারণে প্রতিটি wire পালা করে noise source-এর কাছে-দূরে থাকে, তাই induced noise গড়ে সমান হয়।
- পাশের pair থেকে আসা **crosstalk** কমে। প্রতিটি pair-এর **twist rate আলাদা** রাখা হয় যাতে pair-গুলো একে অপরের সাথে couple না করে।
- Crosstalk-এর দুই ধরন: **NEXT** (near-end, transmitter-এর প্রান্তে মাপা) ও **FEXT** (far-end)। Higher category = বেশি twist + ভালো separation = কম crosstalk।
- Termination-এর সময় twist বেশি খুলে ফেললে (সাধারণত 0.5 inch / 13 mm-এর বেশি নয়) NEXT বেড়ে যায়।

### How do UTP, STP, FTP and S/FTP differ?

| Type | Shielding | বৈশিষ্ট্য |
| --- | --- | --- |
| UTP (U/UTP) | কোনো shield নেই | সস্তা, পাতলা, flexible, install সহজ; office/home LAN-এ সবচেয়ে বেশি |
| STP | pair বা পুরো cable-এর চারপাশে shield (braid/foil) | EMI-প্রবণ জায়গায় (factory, motor, lift-এর পাশে); দামি, মোটা, ground করতে হয় |
| FTP (F/UTP) | পুরো cable-এর চারপাশে একটি foil, pair-গুলো unshielded | মাঝারি সুরক্ষা |
| S/FTP | প্রতিটি pair foil-এ + পুরো cable-এ braid | সর্বোচ্চ সুরক্ষা; Cat7/Cat7a-এর সাধারণ গঠন |

- ISO naming: `X/YTP` — slash-এর আগে পুরো cable-এর shield, পরে প্রতিটি pair-এর shield (U = unshielded, F = foil, S = braid)।
- STP ঠিকমতো **ground** না করলে shield antenna-র মতো কাজ করে noise বাড়াতে পারে।
- **Plenum** cable (fire-retardant jacket, কম ধোঁয়া) ceiling/air-handling space-এ লাগে; **PVC/riser** সাধারণ জায়গায়।

### What are the twisted-pair categories?

| Category | Max speed (Ethernet) | Bandwidth | Max distance | ব্যবহার |
| --- | --- | --- | --- | --- |
| Cat3 | 10 Mbps (10BASE-T) | 16 MHz | 100 m | পুরোনো Ethernet, telephone |
| Cat5 | 100 Mbps (100BASE-TX) | 100 MHz | 100 m | Fast Ethernet (এখন obsolete) |
| Cat5e | 1 Gbps (1000BASE-T) | 100 MHz | 100 m | enhanced: কম crosstalk; 2.5G/5GBASE-T-ও সমর্থন |
| Cat6 | 1 Gbps (100 m); 10 Gbps শুধু **55 m** পর্যন্ত | 250 MHz | 100 m | modern LAN |
| Cat6a | 10 Gbps | 500 MHz | 100 m | augmented; 10GBASE-T পুরো 100 m |
| Cat7 | 10 Gbps | 600 MHz | 100 m | S/FTP; ISO Class F, TIA স্বীকৃত নয়; GG45/TERA connector |
| Cat8 | 25/40 Gbps | 2000 MHz (2 GHz) | **30 m** | data center-এ switch থেকে server (short link) |

- Cat1/Cat2 = voice/পুরোনো low-speed; Cat4 = 16 Mbps Token Ring (20 MHz)।
- **100 m = 90 m permanent link (horizontal cable) + 10 m patch cord** মিলিয়ে channel limit; 100 m-এর বেশি হলে attenuation বেড়ে signal নষ্ট হয়, তখন switch/repeater বা fiber লাগে।
- Cable-এর wire gauge সাধারণত 22–24 AWG (Cat5e-এ 24, Cat6-এ 23 সাধারণ); AWG সংখ্যা কম = wire মোটা।

**Exam trap:** UTP-র সর্বোচ্চ segment length category নির্বিশেষে **100 m** (Cat8 ব্যতিক্রম, 30 m)। "Cat6 = 10 Gbps at 100 m" ভুল; Cat6-এ 10 Gbps মাত্র 55 m পর্যন্ত, পুরো 100 m-এ 10 Gbps চাইলে Cat6a।

**Exam trap:** Cat5 ও Cat5e দুটোরই bandwidth 100 MHz; পার্থক্য crosstalk spec-এ, তাই Cat5e Gigabit নির্ভরযোগ্যভাবে চালায়। MHz (signal frequency) আর Mbps (data rate) এক জিনিস নয়।

**Exam trap:** Twisting-এর মূল উদ্দেশ্য crosstalk ও EMI কমানো; attenuation কমানো বা speed বাড়ানো নয়। UTP-তে কোনো shield নেই, তাই EMI-এর বিরুদ্ধে সুরক্ষা আসে শুধু twisting থেকে।

---

## 20. How are RJ-45 Ethernet cables wired, and when is each cable type used?

### What is the difference between RJ-45 and RJ-11?

| বিষয় | RJ-45 | RJ-11 |
| --- | --- | --- |
| Positions/contacts | **8P8C** (8 position, 8 contact) | 6P2C (সাধারণত), 6P4C-ও হয় |
| Size | চওড়া | ছোট |
| ব্যবহার | Ethernet (twisted pair) | telephone line, DSL modem-এর phone side |

- "RJ-45" নামটি টেকনিক্যালি 8P8C modular connector-এর প্রচলিত নাম; আসল RJ45S ছিল একটি telephone standard।

### What are T568A and T568B?

```text
Pin   T568A            T568B
1     White-Green      White-Orange
2     Green            Orange
3     White-Orange     White-Green
4     Blue             Blue
5     White-Blue       White-Blue
6     Orange           Green
7     White-Brown      White-Brown
8     Brown            Brown
```

- পার্থক্য শুধু **orange ও green pair অদলবদল** (pin 1,2 ↔ 3,6); blue (4,5) ও brown (7,8) একই।
- দুই standard-এর performance একই; একটি building-এ একটিই consistently ব্যবহার করা উচিত। T568B বাণিজ্যিকভাবে বেশি প্রচলিত; US government installation-এ T568A।
- 10BASE-T ও 100BASE-TX শুধু **pin 1, 2 (TX) ও 3, 6 (RX)** ব্যবহার করে (MDI অর্থাৎ PC-এর দিক থেকে); 1000BASE-T ও তার উপরে **চারটি pair-ই** দুই দিকে একসাথে ব্যবহার করে।

### What are straight-through, crossover and rollover cables?

| Cable | Wiring | কোথায় |
| --- | --- | --- |
| Straight-through | দুই প্রান্তে একই standard (A–A বা B–B) | **ভিন্ন ধরনের** device: PC–switch, PC–hub, router–switch, router–hub |
| Crossover | এক প্রান্ত T568A, অন্য প্রান্ত T568B (1↔3, 2↔6) | **একই ধরনের** device: switch–switch, hub–hub, PC–PC, router–router, **PC–router** (সরাসরি) |
| Rollover (console) | pin পুরো উল্টো: 1↔8, 2↔7, 3↔6, 4↔5 | PC-এর serial/USB port থেকে router/switch-এর **console port**-এ (CLI config) |

- মনে রাখার নিয়ম: device দুই group-এ। **MDI** group = PC, router, server, firewall (pin 1,2 দিয়ে পাঠায়); **MDI-X** group = hub, switch (pin 1,2 দিয়ে গ্রহণ করে)। ভিন্ন group → straight; একই group → crossover।
- PC ও router একই group-এ, তাই PC থেকে router-এর Ethernet port-এ সরাসরি crossover লাগে।
- Gigabit crossover-এ চার pair-ই cross হয় (1↔3, 2↔6, 4↔7, 5↔8); 10/100 crossover-এ শুধু দুটি pair।
- Rollover cable data বহন করে না; এটি console (serial) management-এর জন্য, সাধারণত light blue রঙের, এক প্রান্তে RJ-45 আর অন্য প্রান্তে DB-9 বা USB adapter।

### What is Auto-MDIX?

- Port নিজে থেকেই অপর প্রান্ত detect করে TX/RX pair অদলবদল করে নেয়, ফলে straight বা crossover যেকোনো cable কাজ করে।
- 1000BASE-T standard-এ এটি optional হলেও আধুনিক প্রায় সব switch ও NIC-এ থাকে। Speed/duplex manually fix করলে কিছু device-এ Auto-MDIX বন্ধ হয়ে যায়।
- Auto-negotiation (speed ও duplex ঠিক করা) আর Auto-MDIX (pair ঠিক করা) আলাদা feature।

### What is PoE?

Power over Ethernet একই twisted-pair cable-এ data-র সাথে DC power পাঠায় (IP camera, VoIP phone, access point)। **PSE** = power দেয় (PoE switch বা injector), **PD** = power নেয়।

| Standard | নাম | PSE output (port-এ) | PD-তে পাওয়া যায় |
| --- | --- | --- | --- |
| IEEE 802.3af | PoE (Type 1) | 15.4 W | 12.95 W |
| IEEE 802.3at | PoE+ (Type 2) | 30 W | 25.5 W |
| IEEE 802.3bt | PoE++ Type 3 | 60 W | 51 W |
| IEEE 802.3bt | PoE++ Type 4 | 90 W | 71.3 W |

- Voltage প্রায় 44–57 V DC; af/at দুটি pair দিয়ে power, bt চার pair ব্যবহার করতে পারে।
- PSE power দেওয়ার আগে **detection** (signature resistance মেপে) করে, তাই non-PoE device-এ লাগালে ক্ষতি হয় না।
- PoE-র দূরত্বও Ethernet-এর মতো 100 m।

**Exam trap:** Switch–switch ও PC–PC = crossover; PC–switch ও router–switch = straight-through; router-এর console port = rollover। Router–PC সরাসরি = crossover (straight নয়)।

**Exam trap:** RJ-45 = 8P8C, RJ-11 = 6P2C/6P4C। T568A ও T568B-এর পার্থক্য শুধু orange-green pair; একটি cable-এর দুই প্রান্তে একই standard হলে straight-through।

**Exam trap:** 802.3af = 15.4 W, 802.3at (PoE+) = 30 W, 802.3bt = 60/90 W। "PoE+" মানে 802.3at, 802.3af নয়।

---

## 21. How do coaxial and fiber-optic cables work, and what are their types and connectors?

### What are the coaxial cable types?

Coax-এ মাঝখানে একটি copper conductor, তার চারপাশে dielectric insulator, তারপর metal shield (braid/foil), শেষে jacket। Shield ও conductor একই axis-এ থাকে বলে নাম coaxial।

| Cable | Impedance | ব্যবহার | Connector |
| --- | --- | --- | --- |
| RG-6 | 75 Ω | cable TV, satellite dish, cable modem (DOCSIS); RG-59-এর চেয়ে মোটা conductor, কম loss | F-type |
| RG-59 | 75 Ω | CCTV, analog video, ছোট দূরত্ব | BNC বা F |
| RG-58 | 50 Ω | 10BASE2 (thinnet) Ethernet | BNC (T-connector + 50 Ω terminator) |
| RG-8 / RG-11 (thick) | 50 Ω | 10BASE5 (thicknet) Ethernet | N-type, vampire tap + AUI transceiver |

| Ethernet coax | Cable | Max segment | Node/segment |
| --- | --- | --- | --- |
| 10BASE5 (thicknet) | thick 50 Ω | 500 m | 100 |
| 10BASE2 (thinnet) | RG-58 | 185 m (নামের "2" ≈ 200 m-এর rounding) | 30 |

- দুটোই bus topology, half-duplex; দুই প্রান্তে terminator না থাকলে signal reflection হয়ে পুরো segment অচল।
- **5-4-3 rule** (coax/hub যুগের 10 Mbps Ethernet): সর্বোচ্চ 5 segment, 4 repeater, তার মধ্যে মাত্র 3 টি segment-এ host থাকতে পারে।

### How does fiber optic transmit data?

- Data **light pulse** হিসেবে কাচ (বা plastic) core দিয়ে যায়। Core-এর চারপাশে **cladding** যার refractive index core-এর চেয়ে **কম**।
- **Total internal reflection**: core থেকে cladding-এ আলো **critical angle**-এর চেয়ে বড় কোণে পড়লে সম্পূর্ণ প্রতিফলিত হয়ে core-এর ভেতরেই থাকে। শর্ত: n(core) > n(cladding) এবং incident angle > critical angle।
- আলো চলে, electricity নয়, তাই **EMI/RFI-immune**, crosstalk নেই, ground loop নেই, বজ্রপাত-প্রবণ বা বিদ্যুৎ-লাইনের পাশে ব্যবহারযোগ্য। Tap করা কঠিন, তাই বেশি secure।
- অসুবিধা: দামি, splice/terminate করতে বিশেষ যন্ত্র (fusion splicer) লাগে, বেশি বাঁকালে (bend radius) loss হয়।
- কাচের ভেতর আলোর গতি প্রায় **2×10^8 m/s** (refractive index প্রায় 1.5, তাই c/1.5)। Copper-এও signal propagation প্রায় একই ক্রমের (0.6–0.7c), তাই fiber "দ্রুততর" মূলত bandwidth ও দূরত্বের কারণে, propagation speed-এর কারণে নয়।

### How does single-mode differ from multi-mode fiber?

| বিষয় | Single-mode (SMF) | Multi-mode (MMF) |
| --- | --- | --- |
| Core diameter | প্রায় **9 µm** (8–10) | **50 µm** বা **62.5 µm** |
| Cladding | 125 µm | 125 µm |
| Light source | **Laser** (1310/1550 nm) | **LED** বা VCSEL (850/1300 nm) |
| Light path (mode) | একটি সোজা path | অনেক path (mode) |
| Dispersion | modal dispersion নেই | **modal dispersion** → দূরত্ব সীমিত |
| Distance | দীর্ঘ: 10 km, 40 km, 80 km+ | ছোট: কয়েকশো m থেকে প্রায় 2 km |
| খরচ | cable সস্তা কিন্তু optics দামি | optics সস্তা |
| Jacket রং (প্রচলিত) | yellow | orange (OM1/OM2), aqua (OM3/OM4), lime green (OM5) |
| ব্যবহার | ISP, WAN, campus backbone, FTTH | building-এর ভেতরে, data center |

### What are the common fiber connectors?

| Connector | বৈশিষ্ট্য |
| --- | --- |
| LC (Lucent Connector) | small form factor, push-pull latch; SFP/SFP+ module-এ সবচেয়ে প্রচলিত |
| SC (Subscriber/Square Connector) | square, push-pull snap; বড় আকার, FTTH ও পুরোনো equipment |
| ST (Straight Tip) | round, bayonet twist-lock (ঘুরিয়ে লাগাতে হয়); পুরোনো MMF network |
| MT-RJ | একটি connector-এ দুটি fiber (duplex), RJ-45-এর মতো দেখতে |
| MPO/MTP | একটি connector-এ 12/24 fiber; 40G/100G data center |

- Ferrule end-face: **UPC** (blue) ও **APC** (green, 8° কোণ, কম back-reflection); APC ও UPC একে অপরের সাথে মেলানো যায় না।

**Exam trap:** Single-mode = ছোট core (9 µm) + laser + বেশি দূরত্ব; multi-mode = বড় core (50/62.5 µm) + LED/VCSEL + কম দূরত্ব। "বড় core = বেশি দূরত্ব" ভুল ধারণা; বড় core মানে বেশি mode, বেশি dispersion।

**Exam trap:** ST = twist-lock (bayonet), SC ও LC = push-pull; LC সবচেয়ে ছোট। BNC coax-এর connector, fiber-এর নয়; F-type cable TV-র।

**Exam trap:** Cable TV ও cable modem = 75 Ω (RG-6); thinnet Ethernet = 50 Ω (RG-58)। 10BASE2-এর আসল সর্বোচ্চ দূরত্ব 185 m, 200 m নয়।

---

## 22. How are Ethernet physical standards named, and how do unguided media compare?

### What does each part of an Ethernet name mean?

```text
10 BASE - T
 |   |    |
 |   |    +-- Media: T = twisted pair, F/FX/SX/LX = fiber, 2/5 = coax (≈ segment length in 100 m)
 |   +------- BASE = baseband (পুরো channel একটি signal ব্যবহার করে); BROAD = broadband
 +----------- Speed in Mbps (10, 100, 1000) বা 10G/25G/40G/100G
```

| Standard | Speed | Media | Max distance |
| --- | --- | --- | --- |
| 10BASE5 | 10 Mbps | thick coax | 500 m |
| 10BASE2 | 10 Mbps | thin coax (RG-58) | 185 m |
| 10BASE-T | 10 Mbps | Cat3 UTP, 2 pair | 100 m |
| 100BASE-TX | 100 Mbps | Cat5 UTP, 2 pair | 100 m |
| 100BASE-FX | 100 Mbps | MMF | প্রায় 2 km (full-duplex) |
| 1000BASE-T | 1 Gbps | Cat5e UTP, 4 pair | 100 m |
| 1000BASE-SX | 1 Gbps | MMF, 850 nm (S = short wavelength) | প্রায় 220–550 m |
| 1000BASE-LX | 1 Gbps | SMF 1310 nm (L = long wavelength) | 5 km (SMF) |
| 10GBASE-T | 10 Gbps | Cat6a (Cat6-এ 55 m) | 100 m |
| 10GBASE-SR | 10 Gbps | MMF 850 nm (Short Range) | 300 m (OM3), 400 m (OM4) |
| 10GBASE-LR | 10 Gbps | SMF 1310 nm (Long Range) | 10 km |
| 10GBASE-ER | 10 Gbps | SMF 1550 nm (Extended Range) | 40 km |

- 10G fiber suffix: S = short (850 nm, MMF), L = long (1310 nm, SMF), E = extended (1550 nm, SMF); দ্বিতীয় অক্ষর R = LAN PHY (64B/66B encoding)।
- Fiber port সাধারণত **SFP** (1G), **SFP+** (10G), **QSFP** (40G/100G) transceiver module দিয়ে হয়।

### How do the unguided (wireless) media compare?

| Medium | Frequency | Direction | বৈশিষ্ট্য ও উদাহরণ |
| --- | --- | --- | --- |
| Radio wave | প্রায় 3 kHz – 1 GHz | omnidirectional | দেয়াল ভেদ করে, দীর্ঘ দূরত্ব; AM/FM radio, TV, paging |
| Microwave | প্রায় 1 – 300 GHz | unidirectional, **line-of-sight** | dish antenna, terrestrial relay tower, cellular backhaul; বৃষ্টিতে attenuation (rain fade) |
| Infrared | প্রায় 300 GHz – 400 THz | line-of-sight, খুব ছোট দূরত্ব | দেয়াল ভেদ করে না (তাই এক room-এর মধ্যে secure); TV remote, IrDA |
| Satellite | microwave band (C, Ku, Ka) | uplink/downlink | বিশাল coverage; GEO-তে উচ্চ latency; VSAT, DTH, Starlink (LEO) |

- GEO satellite প্রায় 35,786 km উচ্চতায়; শুধু up + down propagation ≈ 2 × 35,786 km / (3×10^8 m/s) ≈ 0.24 s (ground station সরাসরি নিচে ধরে)। LEO (কয়েকশো km থেকে প্রায় 2000 km) latency অনেক কম।
- Wi-Fi, Bluetooth, cellular-এর বিস্তারিত (বিস্তারিত: Wireless & Mobile chapter)।

**Exam trap:** "BASE" মানে baseband, "base station" বা "basic" নয়। 10BASE2-এর "2" মানে প্রায় 200 m (আসলে 185 m), 10BASE5-এর "5" মানে 500 m; কিন্তু 10BASE-T-এর "T" দূরত্ব নয়, media (twisted pair)।

**Exam trap:** 10GBASE-SR = multi-mode, short range; 10GBASE-LR = single-mode, 10 km। Infrared দেয়াল ভেদ করতে পারে না; radio wave পারে।

---

## 23. How are data converted into signals: analog vs digital, line coding and modulation?

### What is the difference between analog and digital signals, and between bit rate and baud rate?

- **Analog signal**: continuous, অসীম সংখ্যক মান (sine wave); amplitude, frequency, phase দিয়ে বর্ণনা। Noise জমে যায়, amplifier noise-ও বাড়ায়।
- **Digital signal**: discrete level (যেমন 0/1)। **Repeater/regenerator** signal পুনর্গঠন করে noise মুছে দেয়।
- **Bit rate** = প্রতি second-এ কত bit (bps)। **Baud rate** (signal rate) = প্রতি second-এ কত signal element/symbol।
- সম্পর্ক: **bit rate = baud rate × log2(L)**, যেখানে L = signal level সংখ্যা (প্রতি symbol-এ bit = log2 L)।

```text
Worked example: একটি modem 4800 baud-এ 16-QAM ব্যবহার করে।
bits per symbol = log2(16) = 4
bit rate        = 4800 × 4 = 19,200 bps
```

- Bit rate ≥ baud rate হয় যখন symbol-এ একাধিক bit থাকে; Manchester-এর মতো coding-এ উল্টো: baud rate = 2 × bit rate।

### What are the main line coding schemes?

| Scheme | নিয়ম | বৈশিষ্ট্য | কোথায় |
| --- | --- | --- | --- |
| NRZ-L | level-ই bit নির্দেশ করে (যেমন 0 = high, 1 = low) | সরল; লম্বা 0 বা 1-এর run-এ sync হারায়, DC component | RS-232 |
| NRZ-I | **1 = bit-এর শুরুতে transition**, 0 = কোনো পরিবর্তন নেই | লম্বা 1-এর run-এ ঠিক থাকে, লম্বা 0-তে sync হারায় | 4B/5B-এর সাথে 100BASE-FX, USB (0-তে transition) |
| Manchester | প্রতিটি bit-এর **মাঝখানে** transition; IEEE 802.3: 0 = high→low, 1 = low→high | self-clocking, DC নেই; কিন্তু baud = 2 × bit rate | 10 Mbps Ethernet |
| Differential Manchester | মাঝখানে সবসময় transition (clock); **0 = শুরুতে transition, 1 = শুরুতে নেই** | self-clocking, polarity উল্টে গেলেও ঠিক | Token Ring (IEEE 802.5) |
| AMI (bipolar) | 0 = zero voltage, 1 = পালা করে + ও − | DC নেই, পরপর দুই 1 একই polarity হলে error ধরা যায়; লম্বা 0-তে sync হারায় (B8ZS/HDB3 দিয়ে সমাধান) | T1/E1 |
| 4B/5B | প্রতি 4 data bit → 5 bit code, যাতে কখনো 3-এর বেশি পরপর 0 না থাকে | 25% overhead; NRZ-I বা MLT-3-এর সাথে | 100BASE-TX (MLT-3), 100BASE-FX (NRZ-I), FDDI |

```text
Worked encoding: bit pattern 0 1 0 0 1 1 1 0
(NRZ-L: 0 = +, 1 = −; NRZ-I ও Diff. Manchester-এ আগের level low ধরা হয়েছে)

Bit            0     1     0     0     1     1     1     0
NRZ-L          +     −     +     +     −     −     −     +
NRZ-I          −     +     +     +     −     +     −     −     (প্রতি 1-এ level উল্টায়)
Manchester     H→L   L→H   H→L   H→L   L→H   L→H   L→H   H→L   (মাঝখানে transition)
Diff. Manch.   H→L   L→H   L→H   L→H   H→L   L→H   H→L   H→L   (0-তে শুরুতে transition)
AMI            0     +     0     0     −     +     −     0     (1 পালা করে +/−)
```

- 100BASE-TX: 100 Mbps × 5/4 = 125 Mbaud (4B/5B-এর পরে), তারপর MLT-3 দিয়ে cable-এ পাঠানো হয় যাতে frequency কম থাকে।
- 1000BASE-X (fiber) 8B/10B, 10GBASE-R 64B/66B ব্যবহার করে।

### What are ASK, FSK, PSK and QAM?

Digital data analog carrier-এ পাঠাতে (modem, radio) carrier-এর কোনো বৈশিষ্ট্য পরিবর্তন করা হয়।

| Modulation | কী পরিবর্তন হয় | বৈশিষ্ট্য |
| --- | --- | --- |
| ASK (Amplitude Shift Keying) | amplitude | সরল, noise-এ সবচেয়ে বেশি প্রভাবিত; fiber-এ on-off keying (OOK) |
| FSK (Frequency Shift Keying) | frequency | noise-এ কম প্রভাবিত, বেশি bandwidth লাগে; পুরোনো low-speed modem, caller ID |
| PSK (Phase Shift Keying) | phase | BPSK (2 phase, 1 bit), QPSK (4 phase, 2 bit); noise-এ ভালো |
| QAM (Quadrature Amplitude Modulation) | amplitude + phase একসাথে | 16-QAM = 4 bit/symbol, 64-QAM = 6, 256-QAM = 8; Wi-Fi, cable modem, DSL, 4G/5G |

- Analog data analog carrier-এ: AM, FM, PM (radio broadcast)। Analog data digital-এ: **PCM** (sampling → quantization → encoding)।
- Nyquist sampling theorem: sampling rate ≥ 2 × highest frequency। Voice 4 kHz → 8000 sample/s × 8 bit = 64 kbps (DS0)।

**Exam trap:** Ethernet (10 Mbps) = Manchester; Token Ring = Differential Manchester। NRZ-I-তে transition হয় 1-এ, 0-তে নয়; differential Manchester-এ শুরুতে transition হয় 0-তে।

**Exam trap:** Baud rate ও bit rate সমান শুধু যখন প্রতি symbol-এ 1 bit। 16-QAM-এ bit rate = 4 × baud rate। QAM-এ amplitude ও phase দুটোই বদলায়, frequency নয়।

---

## 24. What is multiplexing, and how do FDM, TDM, WDM and CDMA work?

Multiplexing একটি link-এ একাধিক signal একসাথে পাঠায়; MUX একত্র করে, DEMUX আলাদা করে।

### How do the multiplexing techniques compare?

| Technique | কীভাবে ভাগ হয় | Signal | উদাহরণ |
| --- | --- | --- | --- |
| FDM (Frequency Division) | প্রতিটি channel আলাদা frequency band পায়; মাঝে **guard band** | analog | AM/FM radio, cable TV, পুরোনো telephone trunk |
| TDM (Time Division) | প্রতিটি channel পালা করে time slot পায় | digital | T1/E1, SONET/SDH, GSM (FDMA + TDMA) |
| WDM (Wavelength Division) | fiber-এ প্রতিটি channel আলাদা wavelength (রং); মূলত optical FDM | optical | fiber backbone, PON |
| CDMA (Code Division) | সবাই একই frequency, একই সময়ে; প্রতিটি user আলাদা orthogonal code (যেমন Walsh code) | spread spectrum | 3G (CDMA2000, WCDMA), GPS |

### How does synchronous TDM differ from statistical TDM?

| বিষয় | Synchronous TDM | Statistical (asynchronous) TDM |
| --- | --- | --- |
| Slot বরাদ্দ | প্রতিটি input-এর fixed slot, data থাকুক বা না থাকুক | শুধু যাদের data আছে তারা slot পায় (dynamic) |
| খালি slot | নষ্ট হয় | নষ্ট হয় না, efficient |
| Address | লাগে না (slot position-ই পরিচয়) | প্রতিটি slot-এ destination address লাগে |
| Output link capacity | সব input-এর যোগফলের সমান | যোগফলের চেয়ে কম হতে পারে (সবাই একসাথে active থাকে না) |
| উদাহরণ | T1 (24 × 64 kbps + framing = 1.544 Mbps), E1 (32 × 64 = 2.048 Mbps) | packet switching, Ethernet/IP link |

### What are CWDM and DWDM?

- **CWDM** (Coarse): কম channel (সাধারণত 18 পর্যন্ত), 20 nm spacing, সস্তা, ছোট দূরত্ব।
- **DWDM** (Dense): অনেক channel (40, 80, 96+), খুব কাছাকাছি spacing (যেমন 0.8 nm / 100 GHz grid), optical amplifier (EDFA) দিয়ে দীর্ঘ দূরত্ব; submarine cable ও ISP backbone।

**Exam trap:** WDM হলো fiber-এর জন্য FDM-এর optical রূপ (wavelength ∝ 1/frequency); TDM নয়। FDM-এ channel-এর মাঝে guard band থাকে, TDM-এ থাকে guard time।

**Exam trap:** Synchronous TDM-এ data না থাকলেও slot বরাদ্দ থাকে (অপচয়); statistical TDM-এ address header লাগে। CDMA-তে user-রা frequency ও time দুটোই share করে, আলাদা হয় শুধু code-এ।

---

## 25. What limits channel capacity, and how do bandwidth, throughput, latency and jitter differ?

### What is the Nyquist bit rate?

Noiseless channel-এ সর্বোচ্চ bit rate:

```text
C = 2 × B × log2(L)
B = bandwidth (Hz), L = signal level সংখ্যা

Worked example: B = 3000 Hz, L = 4
C = 2 × 3000 × log2(4) = 2 × 3000 × 2 = 12,000 bps
```

- Level বাড়ালে rate বাড়ে, কিন্তু বাস্তবে noise-এর কারণে receiver কাছাকাছি level আলাদা করতে পারে না; তাই সীমা দেয় Shannon।

### What is the Shannon capacity?

Noisy channel-এর তাত্ত্বিক সর্বোচ্চ capacity (যেকোনো encoding-এ):

```text
C = B × log2(1 + SNR)        SNR = signal power / noise power (ratio, dB নয়)
SNR_dB = 10 × log10(SNR)  →  SNR = 10^(SNR_dB / 10)

Worked example: telephone line, B = 3000 Hz, SNR = 30 dB
SNR = 10^(30/10) = 1000
C   = 3000 × log2(1001) ≈ 3000 × 9.967 ≈ 29,902 bps (≈ 30 kbps)

Shannon + Nyquist একসাথে: B = 1 MHz, SNR = 63
Shannon upper limit: 1 × 10^6 × log2(64) = 6 Mbps
6 Mbps চাইলে Nyquist থেকে level: 6 × 10^6 = 2 × 10^6 × log2(L) → log2(L) = 3 → L = 8
```

- SNR dB কয়েকটি মান মুখস্থ রাখুন: 10 dB = 10, 20 dB = 100, 30 dB = 1000, 3 dB ≈ 2।

### How do bandwidth, throughput, latency and jitter differ?

| Term | অর্থ | একক |
| --- | --- | --- |
| Bandwidth (signal) | channel কত frequency range বহন করে | Hz |
| Bandwidth (data) / capacity | link-এর সর্বোচ্চ সম্ভাব্য data rate | bps |
| Throughput | বাস্তবে সফলভাবে কতটা data যাচ্ছে (overhead, loss, congestion বাদে); সবসময় ≤ bandwidth | bps |
| Goodput | throughput থেকে header ও retransmission বাদে application-এর useful data | bps |
| Latency | একটি bit/packet উৎস থেকে গন্তব্যে যেতে মোট সময় (one-way); RTT = আসা-যাওয়া | ms |
| Jitter | latency-র পরিবর্তনশীলতা (packet-to-packet delay variation) | ms |

- Voice/video-তে jitter ক্ষতিকর; সমাধান **jitter buffer** ও QoS।
- End-to-end throughput নির্ধারণ করে path-এর সবচেয়ে ধীর link (**bottleneck**)।

**Exam trap:** Nyquist = noiseless channel, level-এর ওপর নির্ভর (2B log2 L); Shannon = noisy channel, SNR-এর ওপর নির্ভর (B log2(1+SNR))। Shannon-এ SNR dB হিসেবে সরাসরি বসালে ভুল উত্তর আসে; আগে ratio-তে রূপান্তর করুন।

**Exam trap:** High bandwidth মানে low latency নয়। Satellite link-এ bandwidth বেশি হতে পারে কিন্তু latency খুব বেশি; jitter হলো latency-র variation, latency নিজে নয়।

---

## 26. What are the components of network delay, and what is the bandwidth-delay product?

### What are the four delay components?

| Delay | Formula/কারণ | নির্ভর করে |
| --- | --- | --- |
| Transmission | **L / R** (packet size / link rate) — সব bit link-এ "ঢেলে দিতে" সময় | packet size ও bandwidth; দূরত্বের ওপর নয় |
| Propagation | **d / s** (দূরত্ব / signal speed) — একটি bit এক প্রান্ত থেকে অন্য প্রান্তে যেতে | দূরত্ব ও medium; packet size-এর ওপর নয় |
| Queuing | router buffer-এ অপেক্ষা | traffic load/congestion; পরিবর্তনশীল (jitter-এর প্রধান উৎস) |
| Processing | header পরীক্ষা, checksum, routing lookup | router-এর hardware; সাধারণত µs |

- মোট nodal delay = d_proc + d_queue + d_trans + d_prop।
- Fiber ও copper-এ s ≈ **2×10^8 m/s**; free space/vacuum-এ 3×10^8 m/s।
- Store-and-forward path-এ N টি link থাকলে (queuing নেই ধরে) transmission delay প্রতিটি hop-এ আবার লাগে: মোট ≈ N × (L/R) + propagation।

```text
Worked example: 1500 byte packet, link rate R = 10 Mbps, fiber length d = 2000 km

L = 1500 × 8 = 12,000 bit
Transmission = L / R = 12,000 / (10 × 10^6) = 0.0012 s = 1.2 ms
Propagation  = d / s = (2000 × 10^3) / (2 × 10^8) = 0.01 s = 10 ms
Total (queuing ও processing বাদে) = 1.2 + 10 = 11.2 ms
```

- এখানে propagation বড়; link 1 Gbps করলে transmission 12 µs হয়ে যাবে, কিন্তু propagation 10 ms-ই থাকবে।

### What is the bandwidth-delay product?

- **BDP = bandwidth × delay** = link-এ এক মুহূর্তে "উড়ন্ত" (in flight) সর্বোচ্চ bit সংখ্যা; pipe-এর আয়তন।
- TCP-তে link পুরো ব্যবহার করতে sender window ≥ **bandwidth × RTT** হওয়া দরকার।

```text
Worked example: R = 100 Mbps, RTT = 20 ms
BDP = 100 × 10^6 × 20 × 10^-3 = 2,000,000 bit = 250,000 byte ≈ 250 KB
অর্থাৎ ACK ফেরার আগেই প্রায় 250 KB data পাঠাতে পারতে হবে।
```

- বড় BDP-র link ("long fat network", যেমন satellite বা intercontinental) পুরো ব্যবহার করতে TCP window scaling লাগে (বিস্তারিত: TCP/IP chapter)।

**Exam trap:** Transmission delay packet size ও bandwidth-এর ওপর নির্ভর করে, দূরত্বের ওপর নয়; propagation delay দূরত্ব ও medium-এর ওপর নির্ভর করে, bandwidth-এর ওপর নয়। Bandwidth বাড়ালে propagation delay কমে না।

**Exam trap:** Delay হিসাবে byte-কে bit-এ (× 8) রূপান্তর ভুলে যাওয়া সবচেয়ে সাধারণ ভুল; এবং 1 Mbps = 10^6 bps (data rate-এ decimal), 2^20 নয়।

---

## 27. Which network devices work at which layer, and how do they affect collision and broadcast domains?

- **Collision domain**: যে অংশে দুটি device একসাথে পাঠালে collision হয় (shared, half-duplex medium)।
- **Broadcast domain**: যে অংশে একটি broadcast frame (যেমন FF:FF:FF:FF:FF:FF) পৌঁছায়। Router (বা L3 boundary) broadcast আটকায়।

### How do the devices compare?

| Device | OSI layer | Addressing | Collision domain | Broadcast domain |
| --- | --- | --- | --- | --- |
| Repeater | L1 | none | ভাঙে না (signal regenerate করে দূরত্ব বাড়ায়) | ভাঙে না |
| Hub (multiport repeater) | L1 | none | ভাঙে না: সব port মিলে **1** | ভাঙে না: **1** |
| Modem | L1 (modulation/demodulation) | none (বাস্তবে অনেক device-এ router যুক্ত থাকে) | প্রযোজ্য নয় | প্রযোজ্য নয় |
| NIC | L1 + L2 | MAC (burned-in) | – | – |
| Bridge | L2 | MAC | প্রতিটি port আলাদা | ভাঙে না: 1 |
| Switch (L2) | L2 | MAC (MAC address table) | **প্রতিটি port আলাদা** | ভাঙে না: 1 (VLAN দিলে VLAN প্রতি 1) |
| Access point | L2 (wireless ↔ wired bridge) | MAC | wireless অংশ shared medium (half-duplex) | ভাঙে না (SSID/VLAN প্রতি 1) |
| L3 switch | L2 + L3 | MAC + IP | প্রতিটি port আলাদা | VLAN/routed port-এর মাঝে ভাঙে |
| Router | L3 | IP | প্রতিটি interface আলাদা | **প্রতিটি interface আলাদা** |
| Firewall | L3/L4 (packet filter), NGFW L7 পর্যন্ত | IP + port (+ application) | প্রতিটি interface আলাদা | routed mode-এ ভাঙে; transparent mode-এ ভাঙে না |
| Gateway (protocol converter) | সাধারণত L4–L7 (সব layer) | ভিন্ন protocol-এর address | প্রতিটি interface আলাদা | ভাঙে |

- Bridge ও switch-এর মূল পার্থক্য: bridge-এ কম port, software-based; switch-এ অনেক port, ASIC-based, প্রতিটি port full-duplex হতে পারে।
- "Default gateway" বলতে আসলে LAN-এর router interface বোঝায়; protocol-converting gateway আলাদা ধারণা।

### How do hub, switch and router differ?

| বিষয় | Hub | Switch | Router |
| --- | --- | --- | --- |
| Layer | L1 | L2 | L3 |
| Forwarding | সব port-এ সব কিছু (flooding) | destination MAC দেখে শুধু নির্দিষ্ট port-এ (unknown হলে flood) | destination IP দেখে routing table অনুযায়ী |
| Table | নেই | MAC address (CAM) table | routing table |
| Duplex | half | full (per port) | full |
| Bandwidth | সব port shared | প্রতিটি port dedicated | প্রতিটি interface dedicated |
| Network সংযোগ | একই LAN | একই LAN (VLAN) | ভিন্ন network/subnet |
| Security | যে কেউ সব traffic দেখতে পারে | কম exposure | ACL, NAT ইত্যাদি |

### Worked example: how many collision and broadcast domains?

```text
Router R-এর দুটি interface:
  R-Fa0/0 ─── Switch S1 ─── PC1, PC2, PC3, PC4
  R-Fa0/1 ─── Hub H1    ─── PC5, PC6, PC7

Collision domains:
  S1: প্রতিটি port আলাদা → PC1..PC4 এর 4 টি + S1–R link 1 টি = 5
  H1: hub-এর সব port মিলে (router link সহ) = 1
  মোট = 5 + 1 = 6

Broadcast domains:
  router-এর প্রতিটি interface = 1 টি → মোট 2
```

- সংক্ষিপ্ত নিয়ম: **switch port সংখ্যা (ব্যবহৃত) = collision domain; hub পুরোটাই 1; router interface সংখ্যা = broadcast domain** (VLAN না থাকলে)।

### What are the switching methods?

| Method | কখন forward শুরু | Latency | Error frame |
| --- | --- | --- | --- |
| Store-and-forward | পুরো frame গ্রহণ ও **FCS (CRC) check** করার পরে | সবচেয়ে বেশি, frame size-এর ওপর নির্ভর | বাদ দেয় (সবচেয়ে নির্ভরযোগ্য); ভিন্ন speed-এর port-এর মাঝে লাগে |
| Cut-through | **destination MAC** (preamble-এর পরে প্রথম 6 byte) পড়েই | সবচেয়ে কম, fixed | forward করে দেয় (FCS check হয় না) |
| Fragment-free | প্রথম **64 byte** পড়ে | মাঝামাঝি | collision fragment (**runt**, 64 byte-এর কম) বাদ দেয়, কিন্তু CRC error ধরে না |

- 64 byte কারণ Ethernet-এর minimum frame size 64 byte; collision সাধারণত প্রথম 64 byte-এর মধ্যেই ঘটে।
- আধুনিক Cisco Catalyst ও বেশিরভাগ enterprise switch-এ default store-and-forward; low-latency data center switch-এ cut-through প্রচলিত।

**Exam trap:** Hub = 1 collision domain + 1 broadcast domain; switch = প্রতিটি port-এ আলাদা collision domain কিন্তু 1 broadcast domain; router-ই (বা L3 device) broadcast domain ভাঙে। "Switch broadcast domain ভাঙে" ভুল, যদি না VLAN থাকে।

**Exam trap:** Repeater ও hub L1, bridge ও switch L2, router L3; modem L1। Cut-through শুধু destination MAC পড়ে, fragment-free প্রথম 64 byte, store-and-forward পুরো frame পড়ে CRC check করে।
