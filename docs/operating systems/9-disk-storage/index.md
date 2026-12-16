---
sidebar_position: 9
title: 'Disk & Storage'
---


## 57. What are the common disk scheduling algorithms?

```mermaid
flowchart TB
    Q[Pending cylinder requests] --> A{Scheduling policy}
    A --> FCFS[FCFS: arrival order]
    A --> SSTF[SSTF: nearest request]
    A --> SCAN[SCAN or LOOK: sweep both ways]
    A --> CSCAN[C-SCAN or C-LOOK: one-way sweep]
```

**Disk scheduling** হলো OS-এর সেই policy যার মাধ্যমে pending disk I/O request-গুলোর মধ্যে কোন request আগে service হবে তা ঠিক করা হয়।

Traditional HDD-তে disk head-কে platter-এর track-এর উপর move করতে হয়। তাই request order ভালো না হলে seek time অনেক বেড়ে যায়। Disk scheduling-এর লক্ষ্য হলো:

* seek movement কমানো
* average waiting time কমানো
* throughput বাড়ানো
* starvation avoid করা
* fairness বজায় রাখা

> **Note:** Disk scheduling মূলত HDD-এর mechanical seek cost-এর কারণে গুরুত্বপূর্ণ ছিল। SSD/NVMe storage-এ seek time নেই, তাই scheduling goal অনেকটা বদলে যায়।

Modern HDD controller logical block address (LBA)-কে physical geometry-তে map ও internally reorder করতে পারে। তাই FCFS/SSTF/SCAN examples মূলত classical OS model বোঝায়; real device behavior firmware ও queueing stack-এর ওপরও নির্ভর করে।


### How do FCFS, SSTF, SCAN, C-SCAN, and LOOK differ?

ধরা যাক disk head বর্তমানে cylinder `50`-এ আছে, আর pending requests:

```text
98, 183, 37, 122, 14, 124, 65, 67
```

প্রতিটি algorithm request order আলাদাভাবে সাজাবে।


#### FCFS (First-Come, First-Served)

Request যে order-এ আসে, সেই order-এ service করা হয়।

**সুবিধা**

* সহজ
* fair, কারণ arrival order respect করে
* starvation নেই

**অসুবিধা**

* disk head অনেক দূর দূর jump করতে পারে
* average seek time বেশি হতে পারে

FCFS queue-এর মতো:

```text
50 → 98 → 183 → 37 → 122 → 14 → 124 → 65 → 67
```


#### SSTF (Shortest Seek Time First)

বর্তমান head position থেকে যে request সবচেয়ে কাছে, সেটি আগে service করা হয়।

**সুবিধা**

* average seek distance অনেক কমাতে পারে
* FCFS-এর চেয়ে সাধারণত better throughput

**অসুবিধা**

* starvation হতে পারে
* দূরের request দীর্ঘ সময় অপেক্ষা করতে পারে যদি কাছাকাছি request বারবার আসে


#### SCAN

Disk head একদিকে move করতে থাকে এবং পথে যে requests পায় সেগুলো service করে। Disk-এর এক প্রান্তে পৌঁছালে direction reverse করে।

এটাকে elevator algorithm-ও বলা হয়।

Example idea:

```text
Head moves upward: 50 → 65 → 67 → 98 → 122 → 124 → 183 → end
Then reverses:     end → 37 → 14
```

**সুবিধা**

* SCAN-এ starvation নেই (প্রতিটি request সর্বোচ্চ প্রায় দুটি sweep-এর মধ্যে service পায় — bounded wait)
* request distribution ভালো হলে performance stable

**অসুবিধা**

* disk edge-এর কাছাকাছি request wait pattern আলাদা হতে পারে
* সবসময় actual last request পর্যন্ত না গিয়ে physical end পর্যন্ত গেলে extra movement হতে পারে


#### C-SCAN (Circular SCAN)

SCAN-এর মতো একদিকেই service করে। কিন্তু শেষ প্রান্তে পৌঁছানোর পর reverse direction-এ service না করে head আবার শুরু প্রান্তে ফিরে যায় এবং একই direction-এ service চালায়।

Example idea:

```text
50 → 65 → 67 → 98 → 122 → 124 → 183 → end
jump back to start
start → 14 → 37
```

**সুবিধা**

* অপেক্ষার সময় বেশি uniform
* request service এক directional sweep হিসেবে predictable

**অসুবিধা**

* jump-back movement service দেয় না
* total movement কিছু ক্ষেত্রে বেশি হতে পারে


#### LOOK

LOOK হলো SCAN-এর optimized version। Head physical disk end পর্যন্ত না গিয়ে current direction-এর শেষ pending request পর্যন্ত যায়, তারপর direction reverse করে।

Example:

```text
50 → 65 → 67 → 98 → 122 → 124 → 183
reverse
183 → 37 → 14
```

**সুবিধা**

* unnecessary movement কম
* SCAN-এর তুলনায় efficient হতে পারে


#### C-LOOK

C-LOOK হলো C-SCAN-এর optimized version। Head physical end পর্যন্ত না গিয়ে current direction-এর last pending request পর্যন্ত যায়, তারপর lowest pending request-এ jump করে।


### Worked example: total head movement for every algorithm

Exam-এ সাধারণত দেওয়া থাকে: **disk range 0–199, head বর্তমানে 50-এ, প্রথমে উপরের (বড় cylinder) দিকে যাচ্ছে**, queue = 98, 183, 37, 122, 14, 124, 65, 67। প্রশ্নে direction বা range না দিলে উত্তরে নিজের assumption লিখে দিন।

| Algorithm | Service order | Total head movement |
|---|---|---|
| **FCFS** | 50 → 98 → 183 → 37 → 122 → 14 → 124 → 65 → 67 | 48+85+146+85+108+110+59+2 = **643** |
| **SSTF** | 50 → 37 → 14 → 65 → 67 → 98 → 122 → 124 → 183 | 13+23+51+2+31+24+2+59 = **205** |
| **SCAN** (↑) | 50 → 65 → 67 → 98 → 122 → 124 → 183 → **199** → 37 → 14 | (199−50) + (199−14) = 149 + 185 = **334** |
| **LOOK** (↑) | 50 → 65 → … → 183 → 37 → 14 | (183−50) + (183−14) = 133 + 169 = **302** |
| **C-SCAN** (↑) | 50 → … → 183 → **199** → *jump to* **0** → 14 → 37 | 149 + 199 (ফেরার jump) + 37 = **385** (jump না গুনলে **186**) |
| **C-LOOK** (↑) | 50 → … → 183 → *jump to* **14** → 37 | 133 + 169 (jump) + 23 = **325** (jump না গুনলে **156**) |

**যদি head প্রথমে নিচের দিকে যায়:** SCAN = 50 → 37 → 14 → **0** → 65 → … → 183 = 50 + 183 = **233**; LOOK = 50 → 37 → 14 → 65 → … → 183 = 36 + 169 = **205**।

**শর্টকাট (SCAN/LOOK):** একদিকে শেষ বিন্দু পর্যন্ত যাওয়া + উল্টো দিকে শেষ request পর্যন্ত ফেরা — প্রতিটি ধাপ আলাদা যোগ না করে দুটি দূরত্বের যোগফলই উত্তর।

**Exam traps:**

* **SCAN** disk-এর **শেষ প্রান্ত (0 বা 199) পর্যন্ত যায়**, request থাকুক বা না থাকুক; **LOOK** শুধু **শেষ request পর্যন্ত** যায়।
* **C-SCAN/C-LOOK**-এর ফেরার jump গোনা হবে কিনা convention-নির্ভর (textbook সাধারণত গোনে) — উত্তরে লিখে দিন।
* **SSTF আসলে disk-এর SJF**: average seek ভালো, কিন্তু **সবসময় optimal নয়** — একই queue-তে head 53-এ থাকলে SSTF (53 → 65 → 67 → 37 → 14 → 98 → …) মোট **236** সরে, অথচ আগে 37 → 14 গিয়ে তারপর উপরে উঠলে মাত্র **208**। আর দূরের request **starve** করতে পারে।
* **কোনটি বেছে নেবেন:** সাধারণ load-এ SSTF বা LOOK যুক্তিসঙ্গত default; heavy load-এ SCAN/C-SCAN (starvation নেই)। Request-এর ধরন file allocation পদ্ধতির ওপরও নির্ভর করে (contiguous file-এ পাশাপাশি block)।

### Comparison Table

| Algorithm | Main idea | Strength | Weakness |
| --------- | --------- | -------- | -------- |
| FCFS | arrival order | simple, fair | high seek movement |
| SSTF | nearest request first | low average seek | starvation possible |
| SCAN | sweep both directions | good balance | edge behavior uneven |
| C-SCAN | one-direction circular sweep | uniform wait time | jump overhead |
| LOOK | SCAN but only up to last request | less movement than SCAN | direction-dependent wait |
| C-LOOK | C-SCAN but only pending range | uniform + less movement | jump still exists |


### Which algorithm provides the most uniform wait time, and why?

**C-SCAN** সাধারণত বেশি uniform wait time দেয়।

কারণ C-SCAN disk head-কে একদিকে service করায় এবং end-এ পৌঁছে আবার beginning-এ ফিরে আসে। এতে সব request এক circular order-এ service পায়। SCAN-এ reversal-এর কারণে মাঝের cylinder দুইবার সুবিধা পায় এবং সদ্য-sweep করা প্রান্তের request বেশি অপেক্ষা করে; C-SCAN-এ এটা হয় না।

তাই C-SCAN fairness ও predictable wait time-এর জন্য ভালো, যদিও total head movement সবসময় minimum হয় না।


## 58. What metrics are used to evaluate disk scheduling algorithms?

```mermaid
flowchart LR
    R[Disk request] --> Queue[Queueing time]
    Queue --> Seek[Seek time]
    Seek --> Rotate[Rotational latency]
    Rotate --> Transfer[Transfer time]
    Transfer --> Done[Completion]
```

Disk scheduling evaluate করার জন্য কয়েকটি common metric ব্যবহার করা হয়।

**1. Seek Time**

Disk head-কে target track/cylinder-এ move করতে যে সময় লাগে।

HDD performance-এ seek time বড় factor, কারণ এটি mechanical movement-এর উপর নির্ভর করে।


**2. Rotational Latency**

Head target track-এ পৌঁছানোর পরে target sector head-এর নিচে আসতে platter ঘুরে যে সময় লাগে।

Average rotational latency সাধারণত এক rotation time-এর প্রায় অর্ধেক।


**3. Transfer Time**

Data actual read/write করতে যে সময় লাগে।

এটি depend করে:

* data size
* disk bandwidth
* controller speed
* storage medium


**4. Waiting / Queue Time**

Request queue-তে অপেক্ষা করে যত সময় কাটায়।

High load system-এ queue time অনেক বড় হতে পারে।


**5. Throughput**

প্রতি unit time-এ কতগুলো I/O request complete হলো।


**6. Fairness / Starvation**

কোনো request বা process অনির্দিষ্টকাল wait করছে কি না।


### What is the physical structure of a hard disk, and how is its capacity calculated?

* **Platter:** ঘূর্ণায়মান চৌম্বকীয় চাকতি; প্রতিটি platter-এর দুই পাশ = দুটি **surface**, প্রতিটি surface-এর জন্য একটি read/write **head** (সব head একটি **arm**-এ একসাথে নড়ে)।
* **Track:** surface-এর একটি বৃত্তাকার পথ। **Sector:** track-এর ক্ষুদ্রতম অংশ, data পড়া/লেখার একক (ঐতিহ্যগতভাবে **512 byte**, আধুনিক disk-এ 4 KB)।
* **Cylinder:** সব surface-এর **একই নম্বরের track**-গুলোর সমষ্টি — arm না সরিয়ে যতটুকু পড়া যায়। তাই disk scheduling-এ head-এর অবস্থান cylinder নম্বর দিয়ে বলা হয়।

> **Capacity = surface সংখ্যা × track/surface × sector/track × byte/sector**

**উদাহরণ:** 4টি platter (8 surface), প্রতি surface-এ 1,000 track, প্রতি track-এ 500 sector, sector = 512 byte → 8 × 1,000 × 500 × 512 = **2,048,000,000 byte ≈ 2.05 GB** (≈ 1.91 GiB)। Cylinder সংখ্যা = track/surface = **1,000**।

**Transfer rate (একটি track একটানা পড়লে):** byte/track × rotation/second = (500 × 512) × (7200 / 60) = 256,000 × 120 = **30,720,000 byte/s ≈ 30.7 MB/s**।

**Disk address:** OS disk-কে logical block-এর একটি বড় array হিসেবে দেখে (**LBA** — logical block address 0, 1, 2 …); disk controller সেটিকে (cylinder, head, sector)-এ রূপান্তর করে। বাইরের track-এ বেশি sector রাখা হয় (**zoned bit recording**), তাই বাইরের track থেকে পড়া দ্রুত।

### What is seek time, rotational latency, and transfer time, and how do they combine to form access time?

Traditional HDD-এর device service/access time roughly:

```text
Device Service Time ≈ Seek Time + Rotational Latency + Transfer Time + Controller Overhead
Total I/O Response Time ≈ Queue Time + Device Service Time
```

**Example**

```text
Seek time          = 5 ms
Rotational latency = 4 ms
Transfer time      = 1 ms

Device service time ≈ 10 ms
```

Disk scheduling mainly seek time এবং queue behavior optimize করার চেষ্টা করে। Rotational latency কিছু advanced disk/controller level scheduling দিয়ে কমানো যেতে পারে, তবে OS-level classical algorithms সাধারণত seek movement focus করে।

**Formula ও numerical:**

* **Average rotational latency = ½ × (60 / RPM)** second
* **Transfer time = data size / transfer rate**
* **Positioning time (random-access time)** = seek time + rotational latency
* **Disk bandwidth** = মোট transfer করা byte ÷ প্রথম request থেকে শেষ transfer পর্যন্ত মোট সময় — scheduling যত ভালো, bandwidth তত বেশি।

**উদাহরণ:** 7200 RPM disk, average seek 5 ms, transfer rate 100 MB/s, controller overhead 0.1 ms; একটি 4 KB block পড়তে:

| অংশ | হিসাব | সময় |
|---|---|---|
| এক rotation | 60 / 7200 s | 8.33 ms |
| Avg rotational latency | ½ × 8.33 | **4.17 ms** |
| Seek | দেওয়া | 5 ms |
| Transfer | 4 KB / 100 MB/s | ≈ 0.04 ms |
| Controller | দেওয়া | 0.1 ms |
| **মোট** | | **≈ 9.3 ms** |

শিক্ষা: ছোট random read-এ সময়ের প্রায় সবটাই **seek + rotation** (mechanical); transfer নগণ্য। তাই HDD-তে random I/O ধীর (≈ 100–200 IOPS), sequential I/O দ্রুত। 15,000 RPM disk-এ avg latency = ½ × 4 ms = **2 ms**।

### Sector-level access time numerical

* **Rotation time** = 60 / RPM second
* **Average rotational latency** = ½ × rotation time
* **এক sector-এর transfer time** = rotation time ÷ sector/track
* **k টি পরপর sector পড়ার access time** = seek + ½ rotation + (k / sector per track) × rotation

**উদাহরণ:** 7200 RPM, 500 sector/track, sector = 512 byte, average seek = 4 ms।

| ধাপ | হিসাব | সময় |
|---|---|---|
| এক rotation | 60 / 7200 s | 8.333 ms |
| Avg rotational latency | ½ × 8.333 | 4.167 ms |
| এক sector transfer | 8.333 / 500 | 0.0167 ms |
| **1টি sector পড়া** | 4 + 4.167 + 0.0167 | **≈ 8.18 ms** |
| **পুরো একটি track পড়া** | 4 + 4.167 + 8.333 | **16.5 ms** |

**Sequential বনাম random (100টি sector):**

* **Sequential** (একই track-এ পরপর): একবার seek + একবার latency + 100 sector transfer = 4 + 4.167 + 100 × 0.0167 = **≈ 9.83 ms**
* **Random** (প্রতিটি আলাদা জায়গায়): প্রতিটিতে seek + latency + transfer = 100 × 8.183 = **≈ 818.3 ms**

অর্থাৎ একই data random ভাবে পড়লে প্রায় **83 গুণ** ধীর — seek ও rotation প্রতিবার দিতে হয়।

**Exam trap:** sector transfer time-এর জন্য **পুরো rotation time** (½ নয়) ÷ sector/track নিতে হয়; ½ rotation শুধু average latency-তে। আর random read-এ seek ও latency **প্রতিটি sector-এ** যোগ হয়, sequential-এ মাত্র **একবার**।

> **SSD note:** SSD-তে mechanical seek বা rotational latency নেই। তাই HDD-style seek optimization SSD-তে ততটা গুরুত্বপূর্ণ নয়।


## 59. What is RAID, and how do the common levels differ?

```mermaid
flowchart TB
    RAID --> R0[RAID 0: striping]
    RAID --> R1[RAID 1: mirroring]
    RAID --> R5[RAID 5: distributed parity]
    RAID --> R6[RAID 6: dual parity]
    RAID --> R10[RAID 10: mirrored stripes]
```

**RAID (Redundant Array of Independent Disks)** হলো একাধিক physical disk-কে একসাথে ব্যবহার করে performance, redundancy, capacity বা availability improve করার technique।

RAID hardware controller, software RAID, বা OS/storage layer দিয়ে implement করা যেতে পারে।

RAID-এর তিনটি core idea:

* **Striping** — data একাধিক disk-এ ভাগ করে রাখা
* **Mirroring** — একই data একাধিক disk-এ copy রাখা
* **Parity** — failure হলে missing data reconstruct করার জন্য calculated redundancy রাখা


**Full form:** RAID = **Redundant Array of Independent Disks** (মূল 1988-এর paper-এ "**Inexpensive** Disks" — MCQ-তে দুটোই দেখা যায়)। মূল লক্ষ্য দুটি: **reliability** (redundancy দিয়ে) ও **performance** (striping দিয়ে parallel I/O)।

**কম ব্যবহৃত level (MCQ-তে আসে):**

| Level | কীভাবে | কেন এখন কম ব্যবহৃত |
|---|---|---|
| RAID 2 | Bit-level striping + **Hamming code** (ECC) আলাদা disk-এ | আধুনিক disk নিজেই ECC করে — অপ্রয়োজনীয় |
| RAID 3 | Byte-level striping + **একটি dedicated parity disk** | প্রতিটি I/O-তে সব disk জড়িত — একসাথে একটি request |
| RAID 4 | Block-level striping + **একটি dedicated parity disk** | প্রতিটি write-এ ওই একটি parity disk লিখতে হয় → **write bottleneck** |

**RAID 5 = RAID 4-এর সমাধান:** parity একটি disk-এ না রেখে **সব disk-এ ছড়িয়ে (distributed)** দেওয়া — তাই parity disk bottleneck থাকে না। RAID 6 = RAID 5 + দ্বিতীয় parity।

### What are the differences between RAID 0, RAID 1, RAID 5, RAID 6, and RAID 10?

#### RAID 0: Striping only

Data multiple disk-এ stripe করে ছড়িয়ে রাখা হয়।

**সুবিধা**

* high read/write performance
* full usable capacity

**অসুবিধা**

* redundancy নেই
* একটি disk fail করলেই পুরো array fail

Minimum disks: `2`


#### RAID 1: Mirroring

একই data mirror set-এর দুই বা ততোধিক disk-এ copy রাখা হয়।

**সুবিধা**

* ভালো redundancy
* read performance improve হতে পারে

**অসুবিধা**

* common two-way mirror-এ usable capacity 50%; `k`-way mirror-এ raw capacity-এর প্রায় `1/k`
* write একই data mirror-এ লিখতে হয়

Minimum disks: `2`


#### RAID 5: Striping with distributed parity

Data এবং parity multiple disk-এ distributed থাকে। একটি disk fail করলে parity ব্যবহার করে data reconstruct করা যায়।

**সুবিধা**

* capacity efficiency RAID 1-এর চেয়ে ভালো
* single disk failure tolerate করতে পারে

**অসুবিধা**

* write penalty আছে
* rebuild time দীর্ঘ হতে পারে
* rebuild চলাকালে আরেকটি disk fail করলে data loss

Minimum disks: `3`


#### RAID 6: Striping with double distributed parity

RAID 5-এর মতো, কিন্তু দুটি independent parity রাখা হয়।

**সুবিধা**

* দুইটি disk failure tolerate করতে পারে
* large disk array-তে safer than RAID 5

**অসুবিধা**

* write penalty RAID 5-এর চেয়েও বেশি
* usable capacity কম

Minimum disks: `4`


#### RAID 10: Mirroring + Striping

RAID 1 mirrors-এর উপর RAID 0 striping। অর্থাৎ mirrored pairs বানিয়ে সেগুলোর উপর stripe করা হয়।

**সুবিধা**

* high performance
* ভালো redundancy
* rebuild সাধারণত RAID 5/6-এর চেয়ে সহজ/দ্রুত

**অসুবিধা**

* usable capacity সাধারণত 50%
* minimum disk বেশি লাগে

Minimum disks: `4`


### RAID Comparison

| RAID Level | Technique | Minimum disks | Fault tolerance | Usable capacity | Write performance |
| ---------- | --------- | ------------- | --------------- | --------------- | ----------------- |
| RAID 0 | Striping | 2 | none | 100% | very good |
| RAID 1 | Mirroring | 2 | mirror set-এ অন্তত 1 healthy copy থাকলে data available | 2-way-এ ~50% | moderate |
| RAID 5 | Striping + single parity | 3 | 1 disk | `(N-1)` disks | write penalty |
| RAID 6 | Striping + double parity | 4 | 2 disks | `(N-2)` disks | higher write penalty |
| RAID 10 | Stripe of mirrors | 4 | depends on which disks fail | ~50% | very good |

> **Important:** RAID improves availability, but it is **not a backup**. Accidental deletion, corruption, ransomware, or site failure can still destroy data.



**Capacity numerical:** 6টি 2 TB disk

| Level | ব্যবহারযোগ্য capacity | কতগুলো disk fail সহ্য করে |
|---|---|---|
| RAID 0 | 6 × 2 = **12 TB** | **0** — একটি fail = সব data হারায় |
| RAID 5 | (6 − 1) × 2 = **10 TB** | **1** |
| RAID 6 | (6 − 2) × 2 = **8 TB** | **2** (যেকোনো দুটি) |
| RAID 10 | 6 / 2 × 2 = **6 TB** | **অন্তত 1, সর্বোচ্চ 3** — যদি প্রতিটি fail ভিন্ন mirror pair-এ হয়; একই pair-এর দুটি গেলে data শেষ |

(RAID 1-এ N টি disk-এর mirror হলে N − 1 টি fail সহ্য করে, capacity একটি disk-এর সমান।)

**Parity কীভাবে কাজ করে (XOR):** P = D1 ⊕ D2 ⊕ D3

```text
D1 = 1010
D2 = 0110
D3 = 0011
P  = 1010 ⊕ 0110 ⊕ 0011 = 1111

D2-এর disk নষ্ট হলে: D2 = D1 ⊕ D3 ⊕ P = 1010 ⊕ 0011 ⊕ 1111 = 0110 ✔
```

XOR-এর বৈশিষ্ট্য: যেকোনো একটি অজানা মান বাকিগুলোর XOR দিয়ে বের করা যায় — তাই parity দিয়ে **একটি** হারানো disk পুনর্গঠন হয়। RAID 6 দ্বিতীয় একটি স্বাধীন parity (Q, Reed-Solomon) রাখে, তাই দুটি।

**RAID 0+1 বনাম 1+0:** **1+0 (RAID 10)** = আগে mirror, তারপর mirror-গুলোর ওপর stripe; **0+1** = আগে stripe, তারপর পুরো stripe set mirror। একটি disk গেলে 0+1-এ **পুরো একটি stripe set** অচল, তাই দ্বিতীয় fail-এ ঝুঁকি বেশি এবং rebuild-এ পুরো set copy লাগে। **RAID 10 বেশি নিরাপদ ও প্রচলিত।**

**RAID 5 rebuild-এর ঝুঁকি:** বড় disk (যেমন 10+ TB)-এ একটি disk fail হলে rebuild-এর সময় বাকি **সব disk পুরো পড়তে** হয় — ঘণ্টা বা দিন লাগে। এই সময় দ্বিতীয় disk fail বা একটি **unrecoverable read error (URE)** হলে data হারায়। তাই বড় array-তে RAID 6 বা RAID 10 পছন্দ করা হয়। আর মনে রাখবেন: **RAID backup নয়** — ভুলে delete বা ransomware সব copy-তেই প্রতিফলিত হয়।

### What is the "write penalty" in RAID 5, and why does it occur?

RAID 5 small write করতে গেলে শুধু new data লিখলেই হয় না; parity-ও update করতে হয়।

Classic small-write read-modify-write flow:

1. old data read
2. old parity read
3. new parity calculate
4. new data write
5. new parity write

অর্থাৎ parity calculation ছাড়াও সাধারণত **4টি backend I/O** লাগে: 2 read + 2 write। এটিই classic **RAID 5 small-write penalty**। Full-stripe write করলে পুরোনো data/parity read এড়ানো যেতে পারে, তাই penalty workload ও controller implementation-এর ওপর নির্ভর করে।

RAID 6-এ দুটি parity update করতে হওয়ায় small-write penalty সাধারণত আরও বেশি।



**Write penalty — প্রতিটি logical write-এ কতগুলো physical I/O:**

| Level | Penalty | কেন |
|---|---|---|
| RAID 0 | 1 | শুধু data লেখা |
| RAID 1 / 10 | 2 | দুটি mirror-এ লেখা |
| RAID 5 | **4** | পুরনো data পড়া + পুরনো parity পড়া + নতুন data লেখা + নতুন parity লেখা |
| RAID 6 | **6** | 3 read (data, P, Q) + 3 write |

**ছোট write-এ নতুন parity:** **new P = old P ⊕ old D ⊕ new D** — পুরো stripe না পড়ে শুধু পরিবর্তিত block ও parity পড়লেই হয় (তাই 4 I/O)।

**IOPS numerical:** 4টি disk, প্রতিটি 150 IOPS → কাঁচা 600 IOPS। সম্পূর্ণ random write workload-এ:
RAID 10 → 600 / 2 = **300 write IOPS**; RAID 5 → 600 / 4 = **150 write IOPS**। এজন্য write-heavy database-এ RAID 10 পছন্দ।

## 60. What is the difference between an HDD and an SSD, and how does it affect OS-level design decisions?

```mermaid
flowchart TB
    Storage --> HDD[HDD: mechanical seek and rotation]
    Storage --> SSD[SSD: flash pages and erase blocks]
    HDD --> HS[Seek-aware scheduling]
    SSD --> SS[TRIM, wear, queue parallelism]
```

**HDD (Hard Disk Drive)** mechanical storage device। এর মধ্যে spinning platter এবং moving head থাকে।

**SSD (Solid State Drive)** flash memory-based storage। এতে moving mechanical part নেই।


### HDD vs SSD

| বিষয় | HDD | SSD |
| ----- | --- | --- |
| Mechanism | spinning platter + moving head | NAND flash memory |
| Seek time | আছে, mechanical | practically নেই |
| Rotational latency | আছে | নেই |
| Random I/O | তুলনামূলক slow | অনেক দ্রুত |
| Sequential I/O | ভালো হতে পারে | খুব দ্রুত |
| Wear | mechanical wear | write/erase cycle limit |
| OS scheduling focus | seek optimization | queueing, parallelism, wear/TRIM awareness |


### OS-level design impact

**HDD-এর জন্য**

* request reorder করে seek time কমানো useful
* sequential access performance বেশি predictable
* SCAN/C-SCAN/LOOK ধরনের algorithm historically important

**SSD-এর জন্য**

* mechanical seek নেই, তাই HDD-style disk arm scheduling কম relevant
* SSD internal parallelism exploit করতে queue depth গুরুত্বপূর্ণ
* write amplification, erase blocks, garbage collection consideration থাকে
* TRIM/discard support দরকার


### How does an SSD work internally, and why does it matter to the OS?

* **Erase-before-write:** NAND flash-এ একটি জায়গায় সরাসরি overwrite করা যায় না — আগে **erase** করতে হয়। কিন্তু **write হয় page-এ (≈ 4–16 KB), erase হয় অনেক বড় block-এ (শত শত page — ≈ 256–1024 page, কয়েক MB)**।
* **FTL (Flash Translation Layer):** SSD-র firmware logical block address (LBA) → physical page-এর mapping রাখে। Overwrite-এর বদলে নতুন data **অন্য খালি page-এ লেখে**, পুরনো page-কে **invalid** চিহ্নিত করে, mapping বদলায়।
* **Garbage collection:** block-এর বেশিরভাগ page invalid হলে বাকি valid page অন্য block-এ copy করে পুরো block erase করে — background-এ।
* **Wear leveling:** প্রতিটি flash cell সীমিত সংখ্যকবার erase করা যায় (≈ কয়েক হাজার, cell type অনুযায়ী); FTL লেখা সব block-এ সমানভাবে ছড়িয়ে দেয় যাতে কোনো অংশ আগে নষ্ট না হয়।
* **Write amplification** = flash-এ আসলে লেখা data ÷ host-এর পাঠানো data। Garbage collection-এর copy-র কারণে এটি 1-এর বেশি হয় — যত বেশি, SSD তত দ্রুত ক্ষয় হয় ও ধীর হয়।
* **Overprovisioning:** SSD-র কিছু অংশ (≈ 7–28%) user-এর কাছে লুকিয়ে রাখা — garbage collection ও wear leveling-এর জন্য খালি জায়গা।

**OS-এর জন্য তাৎপর্য:** seek নেই, তাই random ও sequential read প্রায় সমান দ্রুত; disk scheduling-এর চেয়ে গুরুত্বপূর্ণ হলো অপ্রয়োজনীয় write কমানো ও TRIM পাঠানো; endurance-এর জন্য swap ও log-এর write খেয়াল রাখা।

### What is the TRIM command, and why is it relevant for SSDs?

**TRIM/discard** হলো এমন একটি interface যার মাধ্যমে OS storage device-কে জানায় কোন logical blocks আর ব্যবহার হচ্ছে না। ATA-তে command-টি TRIM, SCSI-তে UNMAP এবং NVMe-তে deallocate semantics দিয়ে একই ধারণা প্রকাশ করা হয়।

যখন user কোনো file delete করে, OS file system metadata update করে। কিন্তু SSD নিজে না-ও জানতে পারে যে সেই old data blocks আর দরকার নেই। TRIM SSD-কে বলে:

> এই blocks আর valid data হিসেবে রাখতে হবে না।

এর ফলে SSD:

* garbage collection ভালোভাবে করতে পারে
* future write performance ভালো রাখতে পারে
* write amplification কমাতে পারে
* erase block management efficient করতে পারে

TRIM না থাকলে SSD অনেক stale data valid মনে করে ধরে রাখতে পারে, ফলে write performance degrade হতে পারে।



**TRIM আসলে কী করে:** file delete হলে file system শুধু নিজের metadata-তে block free চিহ্নিত করে — SSD জানে না। TRIM SSD-কে জানায় "এই LBA-গুলোর data আর দরকার নেই"; SSD সেগুলোকে **invalid চিহ্নিত** করে (তৎক্ষণাৎ erase করে না), ফলে garbage collection-এ সেগুলো আর copy করতে হয় না — write amplification কমে, write speed বজায় থাকে।

**দুইভাবে পাঠানো হয়:** **continuous discard** (Linux-এ `discard` mount option — প্রতিটি delete-এ সাথে সাথে; কিছু SSD-তে delete ধীর করে) বা **periodic** (`fstrim` — সাধারণত সপ্তাহে একবার systemd timer দিয়ে; বেশিরভাগ ক্ষেত্রে এটিই সুপারিশকৃত)। NVMe-তে একই কাজের নাম **Deallocate**, SCSI-তে **UNMAP**।

### How does disk scheduling differ for SSDs compared to HDDs?

SSD-তে seek time ও rotational latency নেই, তাই request reorder করার goal HDD-এর মতো head movement কমানো নয়।

SSD scheduling focus করে:

* fairness
* latency control
* queue depth management
* parallel NAND channels utilize করা
* workload ও discard/write pattern-এর মাধ্যমে device-side write amplification বা garbage-collection pressure পরোক্ষভাবে কমানো
* priority/class-based I/O control

NVMe SSD-তে multiple hardware queues থাকে। তাই modern OS I/O scheduling অনেক ক্ষেত্রে multi-queue block layer, latency target, and device parallelism-এর সাথে কাজ করে।


## 61. What is I/O scheduling, and how does it relate to disk scheduling at the OS level?

```mermaid
flowchart LR
    Apps[Application I/O] --> VFS[VFS and file system]
    VFS --> Block[Block layer queues]
    Block --> Sched[I/O scheduler]
    Sched --> Driver[Device driver]
    Driver --> Device[Storage device]
```

**I/O scheduling** হলো OS block layer-এর policy, যা storage device-এ যাওয়ার আগে pending I/O requests organize করে।

Disk scheduling ঐতিহাসিকভাবে HDD head movement optimize করার দিকে focus করত। I/O scheduling broader concept:

* request merge করা
* reorder করা
* latency guarantee দেওয়া
* fairness maintain করা
* priority handle করা
* device queue efficiently fill করা


### How do I/O schedulers differ in their goals?

Linux-এর legacy single-queue schedulers:

**NOOP (legacy)**

Minimal scheduling। Request mostly FIFO order-এ পাঠায়, কিছু merging করতে পারে।

Useful when:

* device নিজেই scheduling করে
* SSD/flash storage
* virtualization layer-এর নিচে আরেক scheduler আছে


**Deadline (legacy)**

Request starvation avoid করতে read/write request-এর deadline maintain করে। Goal হলো কোনো request যেন খুব বেশি delay না হয়।

Useful when:

* latency important
* read starvation avoid করতে হবে


**CFQ (legacy Completely Fair Queuing)**

Process/thread অনুযায়ী I/O queue ভাগ করে fairness দিতে চেষ্টা করে।

Useful historically for:

* multi-user desktop/server workloads
* per-process fairness

> **Modern note:** Linux blk-mq block layer-এ available scheduler device/configuration অনুযায়ী `mq-deadline`, `kyber`, `bfq`, বা `none` হতে পারে। Legacy `noop` আর modern `none` conceptually minimal হলেও একই implementation নয়; একইভাবে legacy `deadline` ও `mq-deadline` আলাদা implementation generation।


**Linux I/O scheduler-গুলো কীভাবে কাজ করে (multi-queue `blk-mq` যুগ):**

| Scheduler | Mechanism | কখন |
|---|---|---|
| **none** | কোনো reordering নেই — সরাসরি device queue-তে | দ্রুত NVMe SSD (device নিজেই parallel ও reorder করে; CPU overhead শূন্য) |
| **mq-deadline** | Sector অনুযায়ী sorted queue (elevator) **+** read ও write-এর আলাদা **FIFO queue with expiry** (default read ≈ 500 ms, write ≈ 5 s); কোনো request-এর deadline পেরোলে আগে সেটি — **read-কে অগ্রাধিকার** (কারণ process সাধারণত read-এর জন্য block করে থাকে) | HDD ও SATA SSD-এর সাধারণ default |
| **BFQ** (Budget Fair Queueing) | প্রতিটি process-কে একটি **budget** (sector সংখ্যা) দেয়, পালাক্রমে process-ভিত্তিক fair share; interactive process-কে অগ্রাধিকার | Desktop, ধীর disk — copy চলাকালীনও UI responsive |
| **Kyber** | Read ও synchronous write-এর latency target অনুযায়ী queue depth নিয়ন্ত্রণ | দ্রুত multi-queue device-এ latency নিয়ন্ত্রণ |

পুরনো **CFQ** (একসময় Linux-এর default) পুরনো single-queue block layer-এর সাথে সরিয়ে ফেলা হয়েছে (kernel 5.0)। বর্তমান scheduler দেখা/বদলানো: `cat /sys/block/sda/queue/scheduler`।

### Summary

| Scheduler | Main goal | Best fit |
| --------- | --------- | -------- |
| none | no elevator / minimal block-layer scheduling | fast device, virtualized storage, smart controller |
| mq-deadline | starvation control and latency-oriented ordering | general-purpose latency-sensitive I/O |
| CFQ (legacy) | per-process fairness | older single-queue Linux workloads |
| BFQ | interactive responsiveness/fairness | desktop/interactive workloads |
| Kyber | latency control on fast devices | fast SSD/NVMe workloads |

Disk scheduling is about **which request next**. Modern I/O scheduling is also about **latency, fairness, queueing, merging, and device parallelism**.
