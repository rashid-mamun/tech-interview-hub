---
sidebar_position: 1
title: 'Wireless & Mobile'
---

## 119. What makes wireless communication harder than wired, and how are frequency bands chosen?

### What are the main challenges of a wireless link?

Wired link-এ signal একটি guided medium (copper/fiber)-এর ভেতর দিয়ে যায়; wireless-এ signal খোলা air-এ ছড়ায়, তাই নিচের সমস্যাগুলো আসে:

| Challenge | কী ঘটে | প্রভাব / প্রতিকার |
| --- | --- | --- |
| Attenuation (path loss) | দূরত্ব বাড়লে signal strength কমে; free space-এ power ∝ 1/d² | Range সীমিত; higher frequency-তে loss বেশি |
| Interference | একই band-এ অন্য Wi-Fi, Bluetooth, microwave oven (≈2.45 GHz), cordless phone | SNR কমে, retransmission বাড়ে |
| Multipath propagation | Signal দেয়াল/মাটি থেকে reflect হয়ে বিভিন্ন path-এ, বিভিন্ন delay-তে পৌঁছায় | Inter-symbol interference (ISI); OFDM ও MIMO এটাকে কাজে লাগায় বা সামলায় |
| Fading | Multipath-এর constructive/destructive যোগে signal ওঠানামা করে (fast fading), বা বাধা/shadowing-এ ধীরে কমে (slow fading) | Diversity, FEC, rate adaptation |
| Higher BER | Wired-এর তুলনায় bit error অনেক বেশি | Link layer-এ ACK + retransmission (ARQ) বাধ্যতামূলক |
| Mobility | Node নড়াচড়া করে; AP/cell বদলাতে হয় | Roaming, handoff, Mobile IP |
| Shared broadcast medium | সবাই শুনতে পায় | Eavesdropping সহজ, তাই encryption অপরিহার্য; hidden terminal |
| Half-duplex radio | একই channel-এ একসাথে send ও listen করা কঠিন | Collision detection অসম্ভব, তাই CSMA/CA |

Free-space path loss (FSPL):

```text
FSPL(dB) = 20 log10(d_km) + 20 log10(f_GHz) + 92.45

Worked example:
- একই দূরত্বে 2.4 GHz থেকে 5 GHz-এ গেলে অতিরিক্ত loss
  = 20 log10(5 / 2.4) = 20 × 0.3188 ≈ 6.4 dB
- দূরত্ব দ্বিগুণ হলে অতিরিক্ত loss = 20 log10(2) ≈ 6 dB
  (6 dB ≈ power 1/4 — inverse-square law)
```

**Exam trap:** Wireless-এ collision **detect** করা যায় না, তাই link layer-এ ACK লাগে; Ethernet (wired)-এ link-layer ACK নেই। "Multipath সবসময় ক্ষতিকর" ভুল — MIMO multipath-কেই কাজে লাগিয়ে একাধিক spatial stream পাঠায়।

### What are the ISM / unlicensed bands used by Wi-Fi?

| Band | Range (approx) | Non-overlapping 20 MHz channels | Range/Penetration | Speed/Capacity | Note |
| --- | --- | --- | --- | --- | --- |
| 2.4 GHz | 2.400–2.4835 GHz | 3 (1, 6, 11) | সবচেয়ে বেশি range, দেয়াল ভেদ ভালো | কম; congested | Bluetooth, Zigbee, microwave oven-ও এখানে |
| 5 GHz | ≈5.150–5.850 GHz (U-NII) | অনেক (≈20+, দেশভেদে) | মাঝারি | বেশি; 80/160 MHz channel সম্ভব | কিছু channel-এ DFS (radar এড়ানো) লাগে |
| 6 GHz | 5.925–7.125 GHz (দেশভেদে অংশবিশেষ) | সবচেয়ে বেশি (US-এ 59 টি 20 MHz) | সবচেয়ে কম | সবচেয়ে বেশি, প্রায় interference-মুক্ত | শুধু Wi-Fi 6E / Wi-Fi 7; WPA3 বাধ্যতামূলক |

Trade-off: frequency যত বেশি → wavelength ছোট → path loss ও wall attenuation বেশি → range কম; কিন্তু wide spectrum পাওয়া যায় → wider channel → speed বেশি।

**Exam trap:** "5 GHz বেশি দূরে যায়" ভুল — 2.4 GHz বেশি range ও penetration দেয়, 5/6 GHz বেশি speed দেয়। ISM মানে Industrial, Scientific and Medical; unlicensed হলেও power limit আছে। Technically 5 GHz Wi-Fi-র বেশিরভাগ অংশ U-NII band, শুধু 5.725–5.875 GHz ISM।

---

## 120. What are the IEEE 802.11 standards and how do they differ?

### Standards comparison

| Standard | Wi-Fi name | Year | Band | Max PHY rate (theoretical) | Key technology |
| --- | --- | --- | --- | --- | --- |
| 802.11 (legacy) | — | 1997 | 2.4 GHz (+ IR) | 2 Mbps | FHSS / DSSS |
| 802.11b | (Wi-Fi 1, unofficial) | 1999 | 2.4 GHz | 11 Mbps | DSSS / CCK |
| 802.11a | (Wi-Fi 2, unofficial) | 1999 | 5 GHz | 54 Mbps | OFDM |
| 802.11g | (Wi-Fi 3, unofficial) | 2003 | 2.4 GHz | 54 Mbps | OFDM, b-backward compatible |
| 802.11n | Wi-Fi 4 | 2009 | 2.4 + 5 GHz | 600 Mbps | MIMO (up to 4 streams), 40 MHz channel bonding, frame aggregation |
| 802.11ac | Wi-Fi 5 | 2013 (Wave 2: 2016) | 5 GHz only | ≈6.9 Gbps | 80/160 MHz, 256-QAM, **MU-MIMO downlink only** (Wave 2), beamforming |
| 802.11ax | Wi-Fi 6 / 6E | 2019–2021 (6E: 6 GHz) | 2.4 + 5 (+ 6 for 6E) | ≈9.6 Gbps | **OFDMA**, UL + DL MU-MIMO, 1024-QAM, **BSS coloring**, TWT (battery saving) |
| 802.11be | Wi-Fi 7 | 2024 | 2.4 + 5 + 6 GHz | ≈46 Gbps | 320 MHz channel, 4096-QAM, Multi-Link Operation (MLO) |

- **MIMO** (Multiple Input Multiple Output): একাধিক antenna দিয়ে parallel spatial stream; throughput বাড়ে।
- **MU-MIMO**: AP একই সময়ে একাধিক client-কে আলাদা stream দেয় (ac-তে শুধু downlink, ax-এ uplink-ও)।
- **OFDMA**: একটি channel-কে ছোট ছোট Resource Unit (RU)-এ ভাগ করে একই সময়ে একাধিক client-কে দেয় — ঘনবসতিপূর্ণ (dense) পরিবেশে efficiency বাড়ায়।
- **BSS coloring**: পাশের AP-র frame-কে "color" (6-bit ID) দেখে চিনে নিয়ে অপ্রয়োজনীয় defer কমায় (spatial reuse)।
- **TWT** (Target Wake Time): IoT device কখন জাগবে তা schedule করে, battery বাঁচে।

**Exam trap:** 802.11ac **শুধু 5 GHz** (dual-band router-এর 2.4 GHz অংশ আসলে 802.11n চালায়)। OFDMA এসেছে **802.11ax**-এ, ac-তে নয়। 802.11a ও b একই বছরে (1999) — কিন্তু a = 5 GHz/OFDM, b = 2.4 GHz/DSSS। Wi-Fi Alliance আনুষ্ঠানিকভাবে নাম দিয়েছে Wi-Fi 4 থেকে।

### How do 2.4 GHz channels and channel width work?

- 2.4 GHz band-এ channel 1–13 (দেশভেদে; US-এ 1–11, জাপানে 14 পর্যন্ত), center frequency-গুলো **5 MHz** ব্যবধানে, কিন্তু প্রতিটি channel ≈20–22 MHz চওড়া — তাই পাশাপাশি channel overlap করে।
- Non-overlapping set: **1, 6, 11** (US/সাধারণ নিয়ম)।
- Channel width: 20 MHz (base) → 40 (n) → 80/160 (ac) → 320 MHz (be)। Width দ্বিগুণ ≈ throughput প্রায় দ্বিগুণ, কিন্তু non-overlapping channel সংখ্যা কমে এবং noise বাড়ে।
- 2.4 GHz-এ 40 MHz ব্যবহার করলে কার্যত একটি মাত্র clean channel থাকে, তাই সেখানে 20 MHz সুপারিশ করা হয়।

```text
Channel center (2.4 GHz) = 2407 + 5 × n  MHz  (n = 1..13)
Ch 1 = 2412, Ch 6 = 2437, Ch 11 = 2462 MHz → 25 MHz ব্যবধান, তাই overlap নেই
```

**Exam trap:** Non-overlapping channel 1, 6, 11 — "1, 5, 10" বা "1, 7, 13" নয়। Adjacent channel interference (1 ও 3) co-channel interference (দুটোই 6)-এর চেয়ে খারাপ, কারণ co-channel-এ অন্তত CSMA/CA মিলে-মিশে কাজ করে।

---

## 121. How is a wireless LAN organized and how does a client join it?

### Infrastructure mode vs ad hoc mode

| Mode | Structure | Use |
| --- | --- | --- |
| Infrastructure (BSS) | সব traffic AP-র মাধ্যমে যায়; AP wired network-এ bridge করে | বাড়ি, অফিস, campus |
| Ad hoc (IBSS — Independent BSS) | Device-গুলো সরাসরি peer-to-peer, কোনো AP নেই | অস্থায়ী file sharing, MANET |
| Mesh (802.11s) | একাধিক AP/node নিজেরা wireless backhaul-এ যুক্ত, self-healing | বড় বাড়ি, campus, outdoor |

### Key terms: BSS, ESS, SSID, BSSID

- **BSS** (Basic Service Set): একটি AP + তার associated station-গুলো। Coverage area = BSA।
- **ESS** (Extended Service Set): একই SSID-র একাধিক BSS, একটি **Distribution System** (সাধারণত wired Ethernet) দিয়ে যুক্ত — roaming সম্ভব।
- **SSID**: network-এর মানুষ-পাঠ্য নাম, সর্বোচ্চ **32 bytes**।
- **BSSID**: একটি BSS-এর unique 48-bit ID — infrastructure mode-এ সাধারণত AP radio-র MAC address; IBSS-এ random-generated।
- **ESSID** = ESS-এর SSID।

**Exam trap:** SSID নাম, BSSID MAC address। একই SSID (ESS) কিন্তু প্রতিটি AP-র BSSID আলাদা। IBSS = ad hoc, এতে AP নেই।

### Access point vs wireless router vs wireless controller

| Device | Layer / কাজ |
| --- | --- |
| Access Point (AP) | Layer 2 bridge: 802.11 frame ↔ 802.3 Ethernet frame; routing বা NAT করে না |
| Wireless router (home) | AP + router + NAT + DHCP server + switch + firewall — এক বাক্সে |
| Wireless LAN Controller (WLC) | বহু **lightweight AP** কেন্দ্রীয়ভাবে manage করে (config, channel/power, roaming, security); Cisco-তে CAPWAP tunnel (UDP 5246 control, 5247 data) |

**Exam trap:** AP একটি Layer 2 device (bridge), router নয়। Home "Wi-Fi router" আসলে কয়েকটি device-এর combination।

### Beacon, probe, authentication, association

```mermaid
sequenceDiagram
    participant C as Client (STA)
    participant A as Access Point
    A-->>C: Beacon (SSID, rates, security) ~ every 102.4 ms
    C->>A: Probe Request (active scan)
    A->>C: Probe Response
    C->>A: Authentication Request (Open System / SAE)
    A->>C: Authentication Response
    C->>A: Association Request
    A->>C: Association Response (AID)
    Note over C,A: WPA2/WPA3: 4-way handshake → PTK/GTK<br/>Enterprise: আগে 802.1X/EAP
    C->>A: Encrypted data
```

- **Passive scanning**: client beacon শোনে; **active scanning**: client probe request পাঠায়।
- Beacon interval default 100 TU (1 TU = 1024 µs) = 102.4 ms।
- 802.11 frame type তিনটি: **management** (beacon, probe, auth, assoc, deauth), **control** (RTS, CTS, ACK), **data**।
- 802.11 "Open System authentication" আসলে কোনো authentication নয় — আসল security আসে পরের 4-way handshake বা 802.1X থেকে।

**Exam trap:** ক্রম হলো **authentication → association** (উল্টো নয়)। Re-association আলাদা frame — roaming-এর সময় নতুন AP-তে পাঠানো হয়।

### How do roaming and mesh Wi-Fi work?

- **Roaming**: একই ESS-এর মধ্যে client দুর্বল AP ছেড়ে শক্তিশালী AP-তে re-associate করে। সিদ্ধান্ত মূলত **client** নেয় (RSSI threshold দেখে)।
- Fast roaming amendments: **802.11r** (Fast BSS Transition — re-authentication সংক্ষিপ্ত), **802.11k** (neighbor report — কোন AP কাছে আছে), **802.11v** (AP client-কে অন্য AP-তে যেতে suggest করে)।
- Same subnet রাখলে IP বদলায় না, তাই TCP session টিকে থাকে।
- **Mesh Wi-Fi**: main node-টি modem/router-এ যুক্ত; satellite node-গুলো wireless **backhaul** দিয়ে main-এর সাথে যুক্ত। Tri-band system-এ একটি band dedicated backhaul। প্রতি wireless hop-এ throughput কমে (half-duplex radio একই channel-এ relay করে)।

**Exam trap:** Range extender/repeater একই channel-এ relay করে, তাই throughput প্রায় অর্ধেক হয়; mesh-এ dedicated backhaul থাকলে এই loss কম।

---

## 122. How does the 802.11 MAC layer control access to the shared medium?

### Why does CSMA/CD fail in wireless, and why CSMA/CA?

- Radio transmit করার সময় নিজের শক্তিশালী signal-এর নিচে দুর্বল incoming signal শোনা যায় না → collision **detect** অসম্ভব (বা অনেক ব্যয়বহুল full-duplex radio লাগে)।
- Collision ঘটে **receiver**-এ, sender-এ নয় — hidden terminal-এর কারণে sender জানতেই পারে না।
- তাই 802.11 collision **avoid** করে (CSMA/CA) এবং সফলতা নিশ্চিত করে **ACK** দিয়ে। ACK না এলে collision ধরে নিয়ে retransmit।
- Coordination function: **DCF** (Distributed, CSMA/CA — বাধ্যতামূলক), PCF (Point, polling — optional, প্রায় অব্যবহৃত), HCF/EDCA (802.11e QoS — traffic class অনুযায়ী priority)।

### What are DIFS, SIFS, backoff, and ACK?

Sequence: channel DIFS পর্যন্ত idle → random backoff → DATA → (SIFS) → ACK; ACK না এলে CW দ্বিগুণ করে আবার backoff।

- **IFS** (Inter-Frame Space) দিয়ে priority: **SIFS < PIFS < DIFS** (< EIFS)। ছোট gap = বেশি priority।
  - SIFS: ACK, CTS, fragment-এর পরের frame — চলমান exchange শেষ করতে।
  - PIFS = SIFS + 1 slot (PCF)।
  - DIFS = SIFS + 2 slot — নতুন data frame শুরু করার আগে।
  - উদাহরণ (802.11b DSSS): SIFS = 10 µs, slot = 20 µs, DIFS = 10 + 2 × 20 = 50 µs।
- **Backoff**: random slot সংখ্যা ∈ [0, CW]; channel idle থাকলে কমে, busy হলে **freeze** হয় (reset নয়)। 0 হলে transmit।
- প্রতিবার ব্যর্থ হলে **CW দ্বিগুণ** (binary exponential backoff), CWmin থেকে CWmax পর্যন্ত; সফল হলে CWmin-এ ফেরত।

**Exam trap:** ACK ও CTS পাঠানো হয় **SIFS** পরে, DIFS নয় — তাই অন্য কেউ মাঝখানে ঢুকতে পারে না। Backoff timer busy হলে freeze হয়, নতুন করে random নেয় না।

### What are the hidden terminal and exposed terminal problems?

```mermaid
flowchart LR
    subgraph Hidden["Hidden terminal"]
        A1[A] -->|DATA| B1[B]
        C1[C] -->|DATA| B1
    end
    subgraph Exposed["Exposed terminal"]
        B2[B] -->|DATA| A2[A]
        C2[C] -.->|wants to send| D2[D]
    end
```

| Problem | Setup | ফলাফল |
| --- | --- | --- |
| Hidden terminal | A ও C দুজনেই B-র range-এ, কিন্তু একে অপরকে শুনতে পায় না | দুজনেই channel idle ভেবে পাঠায় → B-তে collision |
| Exposed terminal | B → A পাঠাচ্ছে; C (B-র range-এ) D-কে পাঠাতে চায়, D B-র range-এর বাইরে | C অকারণে defer করে (B-কে শুনছে) → throughput নষ্ট |

**Exam trap:** Hidden terminal → **collision** বাড়ায়; exposed terminal → **অপ্রয়োজনীয় waiting** (underutilization)। RTS/CTS hidden terminal-এর সমাধান; exposed terminal পুরোপুরি সমাধান করে না।

### How do RTS/CTS and NAV work?

1. Sender DIFS + backoff পরে ছোট **RTS** (Request To Send) পাঠায়, তাতে Duration field।
2. Receiver SIFS পরে **CTS** (Clear To Send) পাঠায় — receiver-এর range-এর সবাই (hidden node C সহ) এটি শোনে।
3. RTS বা CTS শুনে অন্য station তাদের **NAV** (Network Allocation Vector) timer সেট করে এবং ততক্ষণ transmit করে না — এটাই **virtual carrier sensing**।
4. Sender DATA পাঠায়, receiver ACK দেয়।

- Physical carrier sensing (CCA — radio energy শোনা) + virtual carrier sensing (NAV) দুটোই ব্যবহৃত হয়।
- RTS/CTS-এর overhead আছে, তাই সাধারণত শুধু **RTS threshold**-এর চেয়ে বড় frame-এর জন্য চালু হয়।
- Collision হলেও শুধু ছোট RTS নষ্ট হয়, বড় DATA frame নয়।

**Exam trap:** NAV একটি **timer** (virtual carrier sense), physical sensing নয়। CTS hidden node-কে চুপ করায়, কারণ hidden node receiver-কে শুনতে পায়, sender-কে নয়।

---

## 123. How do WEP, WPA, WPA2 and WPA3 compare, and why is WEP broken?

### Security protocol comparison

| Feature | WEP | WPA | WPA2 | WPA3 |
| --- | --- | --- | --- | --- |
| Year | 1997 (802.11 original) | 2003 (interim) | 2004 (802.11i) | 2018 |
| Cipher | **RC4** (stream) | **RC4 + TKIP** | **AES-CCMP** (128-bit) | AES-CCMP-128 (Personal); **AES-GCMP-256** (192-bit Enterprise) |
| Key / IV | 40 বা 104-bit static key + **24-bit IV** (= "64/128-bit WEP") | 128-bit, per-packet key mixing, 48-bit IV (TSC) | 128-bit key, 48-bit packet number (PN) | SAE থেকে প্রতি session-এ নতুন key |
| Integrity | **CRC-32** (ICV) — linear, cryptographic নয় | **MIC "Michael"** (64-bit) | CCM-এর **CBC-MAC** | CCMP (CBC-MAC) / GCMP (GMAC) |
| Personal auth | Open / Shared Key (static key) | PSK | PSK (4-way handshake) | **SAE** (Dragonfly) |
| Enterprise auth | — | 802.1X/EAP | 802.1X/EAP + RADIUS | 802.1X; optional 192-bit (CNSA) mode |
| Mgmt frame protection | না | না | Optional (802.11w) | **PMF বাধ্যতামূলক** |
| Status | Broken, deprecated (2004) | Deprecated (TKIP broken) | এখনো প্রচলিত; KRACK patched | Current recommended |

Crypto internals (AES, RC4 algorithm) এখানে নয় (বিস্তারিত: Network Security chapter)।

**Exam trap:** WEP ও WPA দুটোই **RC4**; পার্থক্য হলো WPA RC4-এর ওপর **TKIP** যোগ করেছে। **AES** প্রথম এসেছে **WPA2**-তে (CCMP)। "128-bit WEP" আসলে 104-bit key + 24-bit IV। TKIP = WPA, CCMP = WPA2, SAE = WPA3 — এই pairing MCQ-তে সবচেয়ে বেশি আসে।

### Why is WEP considered broken?

- **24-bit IV খুব ছোট**: মাত্র 2^24 = 16,777,216 টি IV। IV plaintext-এ পাঠানো হয়, এবং একই key + একই IV = একই RC4 keystream। দুই packet একই keystream-এ encrypt হলে XOR করে plaintext উদ্ধার করা যায়।
- **Static, shared key**: সব user ও সব packet একই root key; কোনো key management বা rotation নেই। Key = IV ‖ secret, তাই RC4-এর weak-key দুর্বলতা (FMS attack, 2001) সরাসরি কাজে লাগে।
- **CRC-32 linear**: CRC cryptographic MAC নয়। Attacker ciphertext-এর bit flip করে CRC-ও মিলিয়ে নিতে পারে, receiver টের পায় না (packet forgery)।
- **No replay protection**: পুরোনো packet আবার inject করা যায় — ARP replay দিয়ে দ্রুত নতুন IV তৈরি করানো হয়।
- **Shared Key authentication আরও খারাপ**: challenge plaintext ও তার encrypted response দুটো sniff করে XOR করলে keystream বেরিয়ে আসে।
- **Practical attack**: `aircrack-ng` suite — `airodump-ng` দিয়ে IV capture, `aireplay-ng` দিয়ে ARP replay, `aircrack-ng` দিয়ে statistical (PTW) attack। কয়েক মিনিটে key উদ্ধার সম্ভব; password complexity কোনো সাহায্য করে না।

IV collision worked example:

```text
IV space N = 2^24 = 16,777,216
Birthday bound: 50% collision probability ≈ 1.1774 × √N = 1.1774 × 4096 ≈ 4,823 packets
Exhaust all IVs on a busy 11 Mbps link with 1500-byte frames:
  packets/s = 11,000,000 / (1500 × 8) ≈ 917
  time = 16,777,216 / 917 ≈ 18,300 s ≈ 5 hours
```

**Exam trap:** WEP ভাঙার মূল কারণ **ছোট IV (24-bit) + IV reuse + static key + CRC-32**, "key length ছোট" নয় — 104-bit key দিলেও একই সময়ে ভাঙে। WEP crack একটি **passive/statistical** attack (dictionary attack লাগে না); WPA2-PSK crack-এ লাগে dictionary attack।

### What was TKIP and why was it only a stopgap?

- **TKIP** (Temporal Key Integrity Protocol): পুরোনো WEP hardware-এ firmware update দিয়েই চালানোর জন্য বানানো, তাই RC4 রেখে দেয়।
- উন্নতি: প্রতি packet-এ আলাদা key (key mixing), 48-bit IV/sequence counter (replay protection), Michael MIC, rekeying।
- সীমাবদ্ধতা: Michael দুর্বল (countermeasure হিসেবে attack শনাক্ত হলে 60 সেকেন্ড network বন্ধ রাখে), Beck-Tews (2008) attack। Wi-Fi Alliance TKIP deprecated করেছে; Wi-Fi 4 (n) থেকে TKIP-এ high throughput rate ব্যবহার করা যায় না।

**Exam trap:** TKIP encryption algorithm নয়, এটি RC4-কে মোড়ানো একটি protocol। WPA2 TKIP support করে (backward compat), কিন্তু WPA2-এর mandatory cipher CCMP। "WPA2 + TKIP" setting দিলে speed 54 Mbps-এ আটকে যায়।

### WPA2-Personal (PSK) vs WPA2-Enterprise (802.1X)

| Aspect | WPA2-Personal (PSK) | WPA2-Enterprise |
| --- | --- | --- |
| Credential | সবার জন্য এক passphrase (8–63 chars) | প্রতি user আলাদা credential/certificate |
| Server | লাগে না | **RADIUS** authentication server |
| Key | PMK = PBKDF2(passphrase, SSID, 4096 iterations, 256-bit) | প্রতি user/session আলাদা PMK (EAP থেকে) |
| Revocation | একজনকে বাদ দিতে সবার password বদলাতে হয় | শুধু ওই user-এর account disable |
| Use | বাড়ি, ছোট অফিস | Corporate, university (eduroam), bank |

802.1X তিন role: **Supplicant** (client) —EAPOL→ **Authenticator** (AP/switch) —RADIUS (UDP 1812)→ **Authentication Server** (RADIUS); Access-Accept-এর সাথে key material আসে, তারপর 4-way handshake।

Common EAP types:

| EAP type | Certificate কোথায় লাগে | Note |
| --- | --- | --- |
| EAP-TLS | Server **এবং** client দুজনেরই | সবচেয়ে secure, PKI লাগে |
| PEAP (MSCHAPv2 inside) | শুধু server | TLS tunnel-এর ভেতরে username/password; Windows-এ সবচেয়ে প্রচলিত |
| EAP-TTLS | শুধু server | Tunnel-এর ভেতরে legacy method (PAP ইত্যাদি) |
| EAP-FAST | Certificate ঐচ্ছিক (PAC ব্যবহার) | Cisco-র তৈরি |
| LEAP | না | Cisco legacy, broken — ব্যবহার করবেন না |

WPA2 4-way handshake (PSK ও Enterprise দুটোতেই): AP ANonce পাঠায় → client SNonce + MIC পাঠায় → AP GTK (encrypted) + MIC পাঠায় → client ACK। PTK = f(PMK, ANonce, SNonce, দুই MAC)।

PSK-এর দুর্বলতা: handshake capture করলে (deauth দিয়ে client-কে reconnect করিয়ে) attacker **offline dictionary attack** চালাতে পারে — প্রতিটি guess-এর PMK হিসাব করে MIC মিলিয়ে দেখে, AP-র সাথে আর কোনো যোগাযোগ লাগে না। দুর্বল passphrase হলে ভাঙে। PMKID attack (2018) handshake ছাড়াই AP-র প্রথম frame থেকে একই কাজ করে।

**Exam trap:** 802.1X-এ AP হলো **authenticator**, RADIUS server হলো **authentication server**, client **supplicant**। EAP-TLS-এ **client certificate** লাগে; PEAP-এ লাগে না। RADIUS port 1812 (auth) ও 1813 (accounting), UDP।

### What does WPA3 add?

- **SAE** (Simultaneous Authentication of Equals, "Dragonfly" key exchange, 802.11-2016-এ সংজ্ঞায়িত): PSK-ভিত্তিক 4-way handshake-এর আগে একটি password-authenticated key exchange (PAKE) চলে।
  - **Offline dictionary attack প্রতিরোধ**: capture করা traffic থেকে password যাচাই করা যায় না; প্রতিটি guess-এর জন্য AP-র সাথে live interaction লাগে (online attack, যা rate-limit করা যায়)।
  - **Forward secrecy**: password পরে ফাঁস হলেও আগের captured session decrypt করা যায় না।
  - দুই পক্ষ "equal" — কেউ server/client নয়।
- **PMF** (Protected Management Frames, 802.11w) বাধ্যতামূলক → deauth/disassoc spoofing আটকায়।
- **WPA3-Enterprise 192-bit mode**: CNSA suite — GCMP-256, HMAC-SHA-384, ECDH/ECDSA P-384; government/finance-এর জন্য।
- **OWE / Wi-Fi Enhanced Open** (RFC 8110): password ছাড়া open network-এও প্রতি client আলাদা Diffie-Hellman key দিয়ে encryption — passive eavesdropping আটকায়, কিন্তু authentication দেয় না (evil twin থেকে রক্ষা করে না)।
- **Transition mode**: একই SSID-এ WPA2 + WPA3 — পুরোনো device চলে, কিন্তু downgrade attack সম্ভব।

**Exam trap:** WPA3 **4-way handshake বাদ দেয়নি**; SAE handshake-এর আগে বসে PMK তৈরি করে, তারপর 4-way handshake চলে। OWE encryption দেয় কিন্তু authentication নয়। WPA3 offline dictionary attack আটকায়, online guessing নয়।

### Why are WPS, MAC filtering and SSID hiding weak?

- **WPS PIN** (Wi-Fi Protected Setup): 8-digit PIN, শেষ digit checksum। AP প্রথম 4 digit ও পরের 3 digit **আলাদাভাবে** যাচাই করে → brute force লাগে মাত্র 10^4 + 10^3 = **11,000** চেষ্টা (10^7 নয়)। Tool: Reaver; Pixie Dust attack কিছু chipset-এ offline-এ সেকেন্ডে PIN বের করে। PIN পেলে WPA2 passphrase-ও বেরিয়ে আসে। সমাধান: WPS disable।
- **MAC filtering**: MAC address frame header-এ plaintext; attacker associated client-এর MAC sniff করে নিজের MAC spoof করে ঢুকে যায়।
- **SSID hiding**: beacon-এ SSID খালি থাকে, কিন্তু client-এর probe request ও association frame-এ SSID plaintext-এ যায় → সহজে বের হয়; উল্টো client সব জায়গায় SSID খুঁজে বেড়ায় বলে privacy কমে।

**Exam trap:** WPS-এর দুর্বলতা PIN দুই ভাগে যাচাই হওয়া — তাই 11,000 চেষ্টা। MAC filtering ও hidden SSID হলো "security through obscurity" — MCQ-তে "সবচেয়ে কার্যকর security" option হিসেবে কখনো সঠিক নয়; সঠিক উত্তর সাধারণত WPA3/WPA2-Enterprise।

---

## 124. What are the common wireless attacks and how are they mitigated?

### Wi-Fi attacks

| Attack | কীভাবে কাজ করে | Mitigation |
| --- | --- | --- |
| Rogue AP | কর্মচারী বা attacker **corporate wired network-এ** অননুমোদিত AP লাগায় → firewall bypass করে backdoor | WIPS/WIDS, 802.1X port security (NAC), switch port audit |
| Evil twin | Legitimate network-এর **একই SSID**-তে (প্রায়ই বেশি power-এ) fake AP; user সেখানে connect করলে MITM / credential phishing (captive portal) | WPA2/3-Enterprise-এ server certificate যাচাই, VPN, HTTPS |
| Deauthentication attack | Spoofed deauth management frame পাঠিয়ে client-কে বিচ্ছিন্ন করা — DoS, অথবা handshake capture বা evil twin-এ ঠেলে দেওয়া | **802.11w PMF** (WPA3-এ বাধ্যতামূলক) |
| War driving | গাড়িতে ঘুরে ঘুরে খোলা/দুর্বল Wi-Fi খুঁজে map করা; war chalking = চিহ্ন এঁকে জানানো | শক্তিশালী encryption, signal leakage কমানো |
| KRACK (2017) | WPA2 4-way handshake-এর message 3 replay করে client-কে একই key **reinstall** করায় → nonce reset → decrypt/replay সম্ভব; password ফাঁস হয় না | Client ও AP patch (protocol দুর্বলতা, তাই সব WPA2 implementation প্রভাবিত ছিল) |
| Jamming | RF noise দিয়ে channel দখল — physical layer DoS | Spectrum analysis দিয়ে উৎস খোঁজা, band বদলানো; encryption কোনো সাহায্য করে না |

**Exam trap:** **Rogue AP** = network-এর ভেতরে লাগানো অননুমোদিত AP; **evil twin** = legitimate SSID নকল করা fake AP (একটি বিশেষ ধরনের rogue AP)। Deauth attack সম্ভব কারণ WPA2-তে management frame default-ভাবে authenticated নয়। KRACK WPA2-এর password ভাঙে না।

### Bluetooth attacks

| Attack | কী করে | Severity |
| --- | --- | --- |
| Bluejacking | কাছের discoverable device-এ অযাচিত message/vCard পাঠানো | কম — শুধু spam, data চুরি নয় |
| Bluesnarfing | অনুমতি ছাড়া device থেকে **data চুরি** (contacts, SMS, calendar, files) | বেশি — confidentiality ভঙ্গ |
| Bluebugging | Device-এর ওপর **পূর্ণ নিয়ন্ত্রণ** — call করা, SMS পাঠানো, কথা শোনা (backdoor) | সবচেয়ে বেশি |
| BlueBorne (2017) | Pairing ছাড়াই Bluetooth stack-এর bug দিয়ে remote code execution | বেশি |

Mitigation: Bluetooth ব্যবহার না করলে বন্ধ, non-discoverable mode, অপরিচিত pairing request reject, firmware/OS update, Secure Simple Pairing / LE Secure Connections।

**Exam trap:** মনে রাখার কৌশল — bluejacking = **J**unk message, bluesnarfing = **S**tealing data, bluebugging = **B**ugging/control। "Contacts চুরি" প্রশ্নে উত্তর bluesnarfing, bluejacking নয়।

---

## 125. How do short-range wireless technologies (Bluetooth, NFC, RFID, Zigbee and others) compare?

### Big comparison table

| Technology | Standard | Frequency | Typical range | Data rate | Topology / note |
| --- | --- | --- | --- | --- | --- |
| Bluetooth Classic (BR/EDR) | IEEE 802.15.1 (now Bluetooth SIG) | 2.4 GHz, FHSS | Class 1/2/3: ≈100 / 10 / 1 m | 1 Mbps (BR), 2–3 Mbps (EDR) | Piconet / scatternet; audio, file |
| Bluetooth Low Energy (BLE) | Bluetooth 4.0+ | 2.4 GHz | ≈10–100 m (5.0-এ আরও বেশি সম্ভব) | 1–2 Mbps | Very low power; beacon, wearable |
| NFC | ISO/IEC 18092, ISO 14443, FeliCa | **13.56 MHz** | ≈4 cm (≤ 10 cm) | 106 / 212 / **424 kbps** | Tap-based; payment, tag |
| RFID | ISO 14443/15693, EPC Gen2 ইত্যাদি | LF / HF / UHF | cm থেকে কয়েক m (active: অনেক বেশি) | Low | Tag + reader |
| Zigbee | IEEE **802.15.4** + Zigbee stack | 2.4 GHz (+ 868/915 MHz) | ≈10–100 m | 250 kbps (2.4 GHz) | **Mesh**, very low power; smart home |
| Z-Wave | Proprietary (Z-Wave Alliance) | Sub-GHz (≈868 EU / 908 US MHz) | ≈30–100 m | up to 100 kbps | Mesh; 2.4 GHz interference নেই |
| IrDA (Infrared) | IrDA | Infrared light | ≈1 m | Low–medium | **Line of sight** লাগে; TV remote |
| Wi-Fi Direct | Wi-Fi Alliance (802.11) | 2.4 / 5 GHz | Wi-Fi-র মতো | Wi-Fi speed | AP ছাড়া P2P; একটি device Group Owner (soft AP) |
| LoRa / LoRaWAN | LoRa Alliance | Sub-GHz unlicensed | কয়েক km (rural-এ আরও বেশি) | ≈0.3–50 kbps | LPWAN, star-of-stars |
| NB-IoT | 3GPP (Rel-13) | **Licensed** cellular | km (cellular) | Low (tens of kbps) | LTE-ভিত্তিক LPWAN, deep indoor coverage |

**Exam trap:** Zigbee 802.15.4, Bluetooth 802.15.1, Wi-Fi 802.11, WiMAX 802.16 — এই mapping মুখস্থ রাখুন। NFC-র frequency 13.56 MHz (GHz নয়)। LoRa unlicensed, NB-IoT licensed।

### Bluetooth: classes, piconet, BLE, pairing

- 2.4 GHz-এ **FHSS**: Classic-এ 79 টি 1 MHz channel, সেকেন্ডে 1600 বার hop — interference ও eavesdropping কমায়। BLE-তে 40 টি 2 MHz channel (3 টি advertising)।
- Power class:

| Class | Max power | Approx range |
| --- | --- | --- |
| Class 1 | 100 mW (20 dBm) | ≈100 m |
| Class 2 | 2.5 mW (4 dBm) | ≈10 m (বেশিরভাগ phone/headset) |
| Class 3 | 1 mW (0 dBm) | ≈1 m |

- **Piconet**: 1 master (central) + সর্বোচ্চ **7 active slave** (3-bit active member address); আরও অনেক (সর্বোচ্চ 255) parked থাকতে পারে। Master clock ও hopping sequence ঠিক করে।
- **Scatternet**: একাধিক piconet যুক্ত — একটি device এক piconet-এ slave ও অন্যটিতে master/slave (bridge) হয়।
- **Classic vs BLE**: Classic = continuous streaming (audio, file transfer), বেশি power। BLE = ছোট burst data, বেশিরভাগ সময় sleep, coin-cell-এ মাস/বছর চলে (fitness band, beacon, sensor)। দুটি আলাদা radio protocol — সরাসরি interoperable নয় (dual-mode chip দুটোই চালায়)।
- **Pairing**: Legacy PIN pairing (2.0 পর্যন্ত, দুর্বল) → **Secure Simple Pairing** (2.1+, ECDH)। Association model: Just Works (MITM protection নেই), Numeric Comparison, Passkey Entry, **Out-of-Band** (যেমন NFC tap করে pair)। Pairing শেষে link key store হয় = **bonding**।

**Exam trap:** Piconet-এ **8 টি active device** (1 master + 7 slave) — "8 slave" নয়। Bluetooth Class 1 = সবচেয়ে বেশি range (100 m); class নম্বর যত বড়, range তত কম।

### NFC: how it works, modes, and uses

- **Near Field Communication**: 13.56 MHz-এ **inductive coupling** (magnetic near field) — দুটি loop antenna transformer-এর মতো কাজ করে। কার্যকর দূরত্ব ≈4 cm, সর্বোচ্চ ≈10 cm।
- Data rate: 106, 212, **424 kbps**।
- RFID-এর সাথে সম্পর্ক: NFC হলো **HF RFID (13.56 MHz)-এর একটি subset/extension**, ISO 14443 ও FeliCa-র সাথে compatible; পার্থক্য হলো NFC device reader ও tag দুটোই হতে পারে এবং দুই-দিকে যোগাযোগ করে।
- Communication type:
  - **Active**: দুই device-ই নিজের RF field তৈরি করে (দুটোরই power আছে)।
  - **Passive**: Initiator field তৈরি করে; target (যেমন sticker tag, card) সেই field থেকেই power নেয় — battery লাগে না।
- Operating modes:

| Mode | কী হয় | উদাহরণ |
| --- | --- | --- |
| Reader/Writer | Phone একটি passive NFC tag পড়ে বা লেখে (NDEF message) | Poster/smart tag থেকে URL, Wi-Fi config, product info |
| Peer-to-peer | দুই NFC device data বিনিময় (ISO 18092) | Android Beam (এখন deprecated), Bluetooth/Wi-Fi pairing handover |
| Card emulation | Phone নিজেকে contactless smart card হিসেবে উপস্থাপন করে; POS terminal এটিকে card ভাবে | Google Pay / Apple Pay tap-to-pay, metro/transit card, access badge |

- Card emulation-এ card data রাখা হয় **Secure Element** (SIM বা embedded chip)-এ, অথবা **HCE** (Host Card Emulation — software, Android 4.4+) ও **tokenization** দিয়ে (আসল card number-এর বদলে token যায়)।
- Uses: contactless card ও mobile wallet payment (EMV contactless), e-passport, transit/access card, NFC tag (smart poster, inventory), Bluetooth speaker-এর সাথে tap-to-pair, ID card reading।
- Security: অল্প দূরত্বই প্রধান সুরক্ষা, তবে NFC-র নিজস্ব link-layer encryption বাধ্যতামূলক নয় — application layer (EMV cryptogram, tokenization) security দেয়। Risk: **eavesdropping** (antenna দিয়ে কিছুটা দূর থেকে), **relay attack** (দুই device দিয়ে card-কে দূরে "extend" করা), data corruption, lost phone। Mitigation: phone unlock/biometric দিয়ে payment authorize, RFID-blocking wallet, transaction limit।

**Exam trap:** NFC-র range ≈4 cm (≤ 10 cm) — Bluetooth-এর মতো 10 m নয়। NFC = 13.56 MHz, 424 kbps সর্বোচ্চ (common NFC rate)। QR code payment **NFC নয়** — camera-based। Passive NFC tag-এ battery থাকে না। Typical MCQ: "কোন technology contactless card payment-এ ব্যবহৃত?" → NFC (HF RFID)।

### RFID: frequency bands and tag types

| Band | Frequency | Passive range (typical) | Use |
| --- | --- | --- | --- |
| LF | 125–134 kHz | ≈10 cm | Animal tagging, পুরোনো access card, car immobilizer |
| HF | 13.56 MHz | ≈10 cm – 1 m | Smart card, library book, NFC, ticketing |
| UHF | 860–960 MHz | কয়েক m (≈12 m পর্যন্ত) | Supply chain, inventory, toll collection, retail |

| Tag type | Power | Range | Cost |
| --- | --- | --- | --- |
| Passive | Battery নেই; reader-এর signal থেকে power (backscatter / induction) | কম | সবচেয়ে সস্তা, ছোট, আয়ু দীর্ঘ |
| Semi-passive (BAP) | Battery chip চালায়, কিন্তু communicate করে backscatter দিয়ে | মাঝারি | মাঝারি |
| Active | নিজস্ব battery ও transmitter | অনেক বেশি (≈100 m পর্যন্ত) | দামি, battery সীমিত আয়ু |

**Exam trap:** Passive RFID tag-এর battery নেই — reader-এর field থেকে শক্তি নেয়। বেশি range চাইলে UHF বা active tag, LF নয়।

### Zigbee, Wi-Fi Direct, LoRa and NB-IoT in brief

- **Zigbee**: IEEE 802.15.4 PHY/MAC-এর ওপর network (mesh) ও application layer। Device role: **Coordinator** (একটি, network তৈরি করে), **Router** (traffic relay), **End device** (ঘুমায়, battery)। Low data rate, low power, অনেক node — smart lighting, sensor। Thread (ও Matter-এর ওপর) একই 802.15.4 radio ব্যবহার করে কিন্তু IPv6-ভিত্তিক।
- **Wi-Fi Direct**: Router ছাড়া দুটি Wi-Fi device সরাসরি যুক্ত হয়; একটি device **Group Owner** (soft AP) হয়, WPA2 দিয়ে secured। Use: phone-to-printer, screen mirroring (Miracast), file share।
- **LoRa / LoRaWAN**: LoRa = Chirp Spread Spectrum (CSS) PHY modulation; LoRaWAN = তার ওপর MAC/network protocol। End device → gateway → network server (star-of-stars)। খুব কম power ও data, km-পর্যায়ের range — smart meter, agriculture sensor।
- **NB-IoT** (Narrowband IoT): 3GPP Release 13, **licensed** spectrum, 200 kHz bandwidth, LTE network-এর ওপর চলে; deep indoor coverage, দীর্ঘ battery life। LTE-M আরেকটি cellular IoT option (বেশি data rate, mobility ও voice support)।

**Exam trap:** LPWAN (LoRa, NB-IoT, Sigfox) = Low Power **Wide** Area — range বেশি কিন্তু data rate খুব কম; PAN (Bluetooth, Zigbee) = range কম। IrDA-র line of sight লাগে, Bluetooth-এ লাগে না।

---

## 126. How do cellular mobile networks work, from 1G to 5G?

### Generations comparison

| Gen | Era | Main technologies | Access | Typical peak data | Key feature |
| --- | --- | --- | --- | --- | --- |
| 1G | 1980s | AMPS, NMT, TACS | FDMA | — (analog voice only) | **Analog** voice, no encryption |
| 2G | 1990s | **GSM**, CDMA (IS-95) | TDMA+FDMA (GSM), CDMA | ≈9.6–14.4 kbps | **Digital** voice, SMS, SIM, encryption |
| 2.5G | ≈2000 | **GPRS** | TDMA | ≈114 kbps (theoretical ≈171) | **Packet-switched** data, always-on |
| 2.75G | ≈2003 | **EDGE** | TDMA (8-PSK) | ≈384 kbps | GPRS-এর উন্নত modulation |
| 3G | 2000s | **UMTS (WCDMA)**, CDMA2000 | CDMA | ≈384 kbps – 2 Mbps | Mobile internet, video call |
| 3.5G | late 2000s | **HSPA** (HSDPA/HSUPA), HSPA+ | CDMA | 14.4 Mbps (HSDPA), HSPA+ up to 42 Mbps+ | Faster mobile broadband |
| 4G | 2010s | **LTE / LTE-Advanced**, WiMAX (802.16) | **OFDMA** (DL), SC-FDMA (LTE UL) | LTE-A target ≈1 Gbps (stationary), 100 Mbps (mobile) | **All-IP**, VoLTE, MIMO |
| 5G | 2019– | **5G NR** | OFDMA (CP-OFDM) | ≈20 Gbps peak DL (IMT-2020 target) | mmWave, massive MIMO, network slicing, ≈1 ms latency target |

- 1G/2G voice ছিল **circuit-switched**; GPRS থেকে data packet-switched; 4G থেকে voice-ও IP-তে (VoLTE)।

**Exam trap:** প্রথম **digital** generation = 2G; প্রথম **all-IP** = 4G। GPRS = 2.5G, EDGE = 2.75G, HSPA = 3.5G। WiMAX = IEEE 802.16 (802.11 নয়)। LTE শুরুতে 3.9G বলা হতো; আসল IMT-Advanced 4G = LTE-Advanced।

### What are the cell concept and frequency reuse?

- Coverage area-কে ছোট **cell**-এ ভাগ করা হয় (মডেলে hexagon), প্রতিটিতে একটি base station। কম power-এ transmit করে, তাই দূরের cell-এ **একই frequency আবার ব্যবহার** (frequency reuse) করা যায় → capacity বহুগুণ বাড়ে।
- পাশাপাশি **N** টি cell-এর একটি **cluster** মোট spectrum ভাগ করে নেয়; cluster বারবার পুনরাবৃত্তি হয়।
- Cluster size N = i² + ij + j² (i, j non-negative integer) → N = 1, 3, 4, 7, 9, 12, … ।
- Reuse distance D = R √(3N) (R = cell radius)।
- N বড় → co-channel interference কম কিন্তু প্রতি cell-এ channel কম (capacity কম)।
- Cell splitting (বড় cell ভেঙে ছোট) ও sectoring (directional antenna, 120°) দিয়ে capacity বাড়ানো হয়। Macro → micro → pico → femto cell।

```text
Worked example:
Total duplex channels = 700, cluster size N = 7, cell radius R = 1 km
Channels per cell = 700 / 7 = 100
Reuse distance D = R × √(3N) = 1 × √21 ≈ 4.58 km
```

**Exam trap:** N = 5 বা N = 6 valid cluster size নয় (i² + ij + j² দিয়ে আসে না)। CDMA (3G)-তে reuse factor কার্যত **1** — সব cell একই frequency, code দিয়ে আলাদা।

### Hard handoff vs soft handoff

| Type | Process | Used in |
| --- | --- | --- |
| Hard handoff | **Break-before-make**: পুরোনো link কেটে তারপর নতুন cell-এ যুক্ত | GSM (2G), LTE (4G), 5G NR (মূলত) |
| Soft handoff | **Make-before-break**: একসাথে একাধিক base station-এর সাথে যুক্ত থেকে পরে পুরোনোটা ছাড়ে | CDMA / UMTS (3G) — একই frequency হওয়ায় সম্ভব |

Handoff trigger: signal strength (RSSI/RSRP) threshold ও hysteresis margin (ping-pong এড়াতে)।

**Exam trap:** Soft handoff = make-before-break = CDMA। "LTE soft handoff ব্যবহার করে" ভুল — LTE hard handover।

### What is the GSM network architecture?

Flow: MS —(Um)→ BTS —(Abis)→ BSC —(A)→ MSC (+ HLR, VLR, AuC, EIR) → GMSC → PSTN/other networks।

| Subsystem | Component | কাজ |
| --- | --- | --- |
| Mobile Station (MS) | ME (handset, **IMEI** — 15 digit) + **SIM** (**IMSI**, secret key Ki) | User device |
| Base Station Subsystem (BSS) | **BTS** (radio, antenna — প্রতি cell) + **BSC** (একাধিক BTS control, handoff, radio resource) | Radio access |
| Network Switching Subsystem (NSS) | **MSC** (call switching, mobility) | Core switch |
| | **HLR** (Home Location Register) | Subscriber-এর স্থায়ী database ও বর্তমান অবস্থান (কোন VLR) |
| | **VLR** (Visitor Location Register) | MSC এলাকায় বর্তমানে থাকা subscriber-এর অস্থায়ী তথ্য |
| | **AuC** (Authentication Centre) | Ki রাখে, authentication triplet তৈরি করে |
| | **EIR** (Equipment Identity Register) | চুরি যাওয়া/blocked IMEI list |

- GSM radio: 200 kHz carrier, প্রতি carrier-এ **8 TDMA timeslot**। প্রচলিত band 900 ও 1800 MHz।
- Authentication: challenge-response — A3 algorithm (SIM-এ Ki দিয়ে), A8 cipher key তৈরি, A5 air-interface encryption। GSM-এ শুধু network user-কে authenticate করে (one-way) — তাই fake BTS (IMSI catcher) সম্ভব; 3G থেকে mutual authentication।
- পরের generation-এ নাম বদলেছে: 3G — NodeB + RNC; 4G — **eNodeB** + EPC (MME, S-GW, P-GW, HSS); 5G — **gNB** + 5GC (AMF, SMF, UPF)।

**Exam trap:** HLR = স্থায়ী (home) তথ্য, VLR = অস্থায়ী (visitor) তথ্য। IMEI device-এর পরিচয় (EIR চেক করে), IMSI subscriber/SIM-এর পরিচয়। 4G-তে BSC নেই — eNodeB নিজেই radio control করে।

### SIM vs eSIM

- **Physical SIM**: removable card (mini/micro/nano); operator বদলাতে card বদলাতে হয়।
- **eSIM (eUICC)**: device board-এ soldered chip; GSMA **Remote SIM Provisioning** দিয়ে QR code/app থেকে operator profile download; একাধিক profile রাখা যায় — phone, smartwatch, IoT/M2M-এ সুবিধাজনক। iSIM = SIM function সরাসরি SoC-এর ভেতরে।

**Exam trap:** eSIM-এ "e" = embedded; IMSI ও Ki তখনো থাকে, শুধু card-এর বদলে chip-এ software profile হিসেবে।

### What are the key 5G features?

- তিনটি usage scenario (ITU IMT-2020):

| Scenario | লক্ষ্য | উদাহরণ |
| --- | --- | --- |
| **eMBB** (enhanced Mobile Broadband) | Gbps-পর্যায়ের speed | 4K/8K video, AR/VR, FWA (fixed wireless home internet) |
| **URLLC** (Ultra-Reliable Low-Latency Communication) | ≈1 ms latency, 99.999% reliability | Remote surgery, autonomous vehicle, industrial automation |
| **mMTC** (massive Machine-Type Communication) | ≈1 million device/km² | IoT sensor, smart city |

- Spectrum: **FR1** (sub-6 GHz, 410 MHz–7.125 GHz) — ভালো coverage; **FR2 / mmWave** (24.25 GHz থেকে শুরু) — বিপুল bandwidth কিন্তু range অল্প, দেয়াল/পাতা/বৃষ্টিতে আটকে যায় → ঘন small cell লাগে।
- **Massive MIMO** ও **beamforming**: অনেক antenna element দিয়ে signal নির্দিষ্ট user-এর দিকে focus।
- **Network slicing**: একই physical infrastructure-এর ওপর আলাদা logical end-to-end network (যেমন একটি slice URLLC, একটি eMBB) — SDN/NFV ভিত্তিক।
- **MEC** (Multi-access Edge Computing): computing user-এর কাছে → latency কমে।
- **NSA vs SA**: Non-Standalone = 5G radio + 4G core (EPC), প্রথম rollout; Standalone = 5G radio + 5G core (5GC), slicing-এর পূর্ণ সুবিধা।

**Exam trap:** URLLC = latency, mMTC = device density, eMBB = speed — মিশিয়ে ফেলবেন না। mmWave = বেশি speed কিন্তু **কম** range। Network slicing একটি core/architecture feature, radio frequency-ভিত্তিক নয়।

### Bangladesh mobile network facts

- **4G**: Grameenphone, Robi ও Banglalink **February 2018**-এ 4G সেবা চালু করে (Teletalk পরে)।
- **5G**: State-owned **Teletalk** **December 2021**-এ সীমিত এলাকায় **trial/limited** 5G সেবা চালু করে।

**Exam trap:** Bangladesh-এ প্রথম 5G trial চালু করে **Teletalk** (2021) — private operator নয়; 4G চালু 2018 সালে।

---

## 127. How do satellite communication and Mobile IP work?

### GEO vs MEO vs LEO

| Orbit | Altitude | One-way ground→sat→ground delay | Coverage | Examples |
| --- | --- | --- | --- | --- |
| **GEO** (Geostationary) | **35,786 km** (equator-এর ওপর) | ≈240 ms (RTT ≈ 480 ms+, বাস্তবে প্রায় 600 ms) | একটি satellite ≈1/3 পৃথিবী; 3 টি দিয়ে মেরু বাদে প্রায় সব | **Bangabandhu Satellite-1**, TV broadcast (DTH), VSAT |
| **MEO** (Medium) | ≈2,000–35,786 km | মাঝারি (tens of ms) | মাঝারি | **GPS** (≈20,200 km), Galileo, O3b/SES mPOWER |
| **LEO** (Low) | ≈160–2,000 km | কম (Starlink-এ সাধারণত ≈20–40 ms RTT) | ছোট — বিশাল constellation লাগে | **Starlink** (≈550 km), OneWeb, Iridium, ISS |

- GEO satellite পৃথিবীর সাথে একই গতিতে ঘোরে (24-ঘণ্টা period), তাই মাটি থেকে স্থির দেখায় → dish **fixed** রাখা যায়, tracking লাগে না।
- LEO satellite দ্রুত সরে যায় → satellite-to-satellite handoff ও phased-array antenna লাগে। **Starlink**: হাজারো LEO satellite, phased-array dish electronically track করে, gateway বা **laser inter-satellite link** দিয়ে internet-এ যায়; কম latency-র কারণ কম altitude, বেশি bandwidth নয়।

```text
Worked example (GEO propagation delay, speed of light c = 3 × 10^5 km/s):
Ground → satellite → ground = 2 × 35,786 / 300,000 ≈ 0.239 s ≈ 240 ms
Request + response (RTT)   = 4 × 35,786 / 300,000 ≈ 0.477 s ≈ 480 ms (processing ছাড়া)
LEO at 550 km: 2 × 550 / 300,000 ≈ 3.7 ms (one hop)
```

- High latency-র প্রভাব: TCP slow start ও window-ভিত্তিক throughput কমে (bandwidth-delay product বড়), online gaming/VoIP-এ সমস্যা।

**Bangabandhu Satellite-1** (BS-1): Bangladesh-এর প্রথম **GEO communication satellite**; **12 May 2018** SpaceX Falcon 9 দিয়ে উৎক্ষেপণ; orbital slot **119.1° E**; Thales Alenia Space নির্মিত; 40 transponder (26 Ku-band + 14 C-band); DTH TV, broadcasting, দুর্গম এলাকায় connectivity ও VSAT-এর জন্য।

**Exam trap:** GEO altitude ≈35,786 km (≈36,000 km), latency সবচেয়ে বেশি। GPS = MEO, GEO নয়। Starlink = LEO। Bangabandhu Satellite-1 = GEO communication satellite, earth-observation বা navigation নয়।

### What is VSAT?

- **Very Small Aperture Terminal**: ছোট dish (সাধারণত ≈0.75–2.4 m) দিয়ে (সাধারণত GEO) satellite-এর মাধ্যমে data/voice।
- Topology সাধারণত **star**: সব remote VSAT একটি **hub** station দিয়ে যোগাযোগ করে (VSAT → satellite → hub → satellite → VSAT হলে দুইবার GEO hop)। Mesh VSAT-ও আছে।
- Band: C, Ku, Ka।
- Use: দুর্গম এলাকায় bank branch ও ATM connectivity, দ্বীপ/চর, জাহাজ, দুর্যোগকালীন backup link, broadcasting।

**Exam trap:** VSAT-এ star topology-তে দুই remote site-এর মধ্যে যোগাযোগে double hop (≈480 ms+ one-way) হয়। VSAT একটি terminal/network ধরন, orbit নয়।

### How does Mobile IP keep the same IP address while moving?

সমস্যা: IP address location (network prefix) নির্দেশ করে; host অন্য network-এ গেলে নতুন IP লাগে → চলমান TCP connection ভেঙে যায়। Mobile IP (IPv4: RFC 5944, IPv6: RFC 6275) host-কে স্থায়ী **home address** রাখতে দেয়।

| Term | মানে |
| --- | --- |
| Mobile Node (MN) | চলমান host, স্থায়ী home address আছে |
| Home Agent (HA) | Home network-এর router; MN-এর বর্তমান CoA মনে রাখে ও packet tunnel করে |
| Foreign Agent (FA) | Visited network-এর router (IPv4); CoA দেয়, tunnel থেকে packet বের করে MN-কে দেয় |
| Care-of Address (CoA) | Foreign network-এ MN-এর অস্থায়ী address — FA CoA (FA-র address) বা co-located CoA (DHCP থেকে MN-এর নিজের) |
| Correspondent Node (CN) | যে host MN-এর সাথে কথা বলছে |

```mermaid
sequenceDiagram
    participant CN as Correspondent Node
    participant HA as Home Agent
    participant FA as Foreign Agent
    participant MN as Mobile Node
    MN->>FA: Agent discovery + Registration request
    FA->>HA: Registration (binding: home address → CoA)
    CN->>HA: Packet to MN's home address
    HA->>FA: IP-in-IP tunnel to CoA
    FA->>MN: Deliver packet
    MN->>CN: Reply directly (triangle routing)
```

ধাপ: (1) Agent discovery (agent advertisement/solicitation), (2) Registration (HA-কে CoA জানানো), (3) Tunneling (HA → CoA, encapsulation)।

- **Triangle routing**: CN → HA → MN কিন্তু MN → CN সরাসরি — inefficient path। Mobile IPv6-এ **route optimization** (CN-কে সরাসরি binding update) ও FA-র প্রয়োজন নেই।

**Exam trap:** HA থাকে **home** network-এ, FA **foreign** network-এ; CoA হলো অস্থায়ী address, home address বদলায় না। MN-এর পাঠানো packet সাধারণত HA হয়ে যায় না — শুধু CN → MN দিক tunnel হয় (triangle routing)। Mobile IPv6-এ Foreign Agent নেই।
