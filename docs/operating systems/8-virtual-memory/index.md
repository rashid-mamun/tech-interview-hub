---
sidebar_position: 8
title: 'Virtual Memory'
---


## 51. What is virtual memory, and why is it used?

```mermaid
flowchart LR
    P[Process virtual address space] --> Map[Page table mapping]
    Map --> RAM[Resident pages in RAM]
    Map --> Disk[Non-resident pages on disk]
```

**Virtual Memory** হলো একটি **memory management technique** যা প্রতিটি process-কে এমন একটি **illusion (বিভ্রম)** দেয় যে তার নিজস্ব একটি বড়, continuous এবং private address space রয়েছে—যদিও বাস্তবে physical RAM সীমিত এবং সেটি একাধিক process-এর মধ্যে share করা হয়।

Virtual Memory-তে process শুধুমাত্র **logical (virtual) address** ব্যবহার করে। এই virtual address সরাসরি physical RAM-এর address নয়। **Memory Management Unit (MMU)** এবং Operating System একসঙ্গে virtual address-কে physical address-এ translate করে।

আধুনিক Operating System-এ Virtual Memory সাধারণত **Demand Paging** ব্যবহার করে। Process-এর পুরো code, data এবং stack একসঙ্গে RAM-এ resident থাকে না; প্রয়োজনীয় page-গুলো RAM-এ আনা হয়। Non-resident page file-backed executable/library থেকে load হতে পারে, swap-backed হতে পারে, অথবা anonymous demand-zero/COW page হিসেবে memory-তেই তৈরি হতে পারে।


### কেন Virtual Memory ব্যবহার করা হয়?

**1. Physical RAM-এর চেয়ে বড় Virtual Address Space ব্যবহার করা যায়:** Program-এর সম্পূর্ণ mapped memory একসঙ্গে RAM-এ resident রাখার প্রয়োজন হয় না। তবে actively touched/committed data-এর practical limit RAM, swap/backing store, OS commit policy এবং workload locality-এর ওপর নির্ভর করে; virtual allocation মানেই সমপরিমাণ physical storage reserved নয়।

**2. Higher Degree of Multiprogramming:** যেহেতু প্রতিটি process-এর কেবল active page-গুলো RAM-এ থাকে, তাই একই RAM-এ আরও বেশি process একসঙ্গে manage করা যায়।
ফলে system resources আরও দক্ষভাবে ব্যবহার করা সম্ভব হয়।


**3. সহজ Programming Model:** Programmer-কে physical memory কোথায় আছে বা কতটুকু free আছে তা নিয়ে চিন্তা করতে হয় না।
প্রতিটি process একটি বড় এবং continuous virtual address space ব্যবহার করতে পারে।


**4. Process Isolation এবং Security:** প্রতিটি process-এর নিজস্ব virtual address space থাকে।
ফলে একটি process অন্য process-এর memory সরাসরি access বা modify করতে পারে না।


**5. Efficient Memory Utilization:** Operating System শুধুমাত্র প্রয়োজনীয় page-গুলো RAM-এ রাখে।
ফলে RAM-এর ব্যবহার আরও efficient হয় এবং অপ্রয়োজনীয় memory occupation কমে যায়।


### How does virtual memory allow processes to use more memory than physically available?

Virtual Memory মূলত **Demand Paging** এবং **Secondary Storage** ব্যবহার করে এই সুবিধা প্রদান করে।


**1. পুরো Process একসঙ্গে RAM-এ Load হয় না:** একটি process-কে ছোট ছোট fixed-size **page**-এ ভাগ করা হয়।
Execution শুরু করার জন্য যতটুকু page প্রয়োজন, শুধুমাত্র সেই page-গুলো RAM-এ load করা হয়।


**2. Page Table প্রতিটি Page-এর অবস্থা সংরক্ষণ করে:** প্রতিটি Page Table Entry (PTE)-তে একটি **Present (Valid/Invalid) Bit** থাকে।

* Present = 1 → Page বর্তমানে RAM-এ আছে।
* Present = 0 → Page বর্তমানে RAM-এ নেই।

**3. Page Fault হলে কী হয়?**

যখন process এমন একটি page access করে যা RAM-এ নেই—

1. Hardware একটি **Page Fault** exception (trap) generate করে; CPU state save হয়।
2. Operating System page fault handler execute করে এবং দেখে address **বৈধ** কিনা (process-এর address space-এ আছে কি, permission আছে কি)। অবৈধ হলে process-কে signal দেওয়া হয় (Linux-এ `SIGSEGV`)।
3. RAM-এ একটি **free frame** খোঁজা হয়।
4. Free frame না থাকলে **Page Replacement Algorithm** (যেমন LRU approximation বা Clock) একটি **victim** page বাছাই করে; victim **dirty** হলে আগে সেটি disk/backing store-এ write-back করা হয়, তারপর তার page table entry invalid করা হয়।
5. এখন প্রস্তুত frame-এ প্রয়োজনীয় page আনা হয় — executable/mapped file বা swap থেকে disk read (I/O চলার সময় process block থাকে, CPU অন্য process পায়), অথবা disk ছাড়াই demand-zero page বা copy-on-write copy তৈরি করা হয়।
6. Page Table update করা হয় (frame number বসানো, valid bit = 1), প্রয়োজনে TLB-ও।
7. Process আবার ready হয় এবং **faulting instruction পুনরায় execute** হয়।

**Exam trap:** frame **আগে** জোগাড় করতে হয় (প্রয়োজনে victim বের করে), তারপরই disk থেকে page read করা যায় — উল্টো ক্রমে লিখলে ভুল।

Valid, recoverable page fault application-এর জন্য transparent থাকে, যদিও latency বাড়তে পারে। Invalid access বা unrecoverable I/O error হলে signal/exception দেখা যায়।


**4. ফলাফল** যেহেতু যেকোনো সময় process-এর শুধুমাত্র active page-গুলো RAM-এ থাকে, তাই process-এর মোট virtual address space physical RAM-এর চেয়ে অনেক বড় হতে পারে।

উদাহরণস্বরূপ, 2 GB RAM-এর system-এ process-গুলোর মোট mapped virtual address space সহজেই 8 GB-এর বেশি হতে পারে। তবে সব mapped page একই সময়ে resident/committed ও actively used হলে পর্যাপ্ত RAM/backing না থাকায় severe paging বা allocation failure হতে পারে।


### How does virtual memory provide isolation between processes?

Virtual Memory প্রতিটি process-কে একটি স্বাধীন virtual address space প্রদান করে এবং hardware ও Operating System একসঙ্গে সেই isolation নিশ্চিত করে।


**1. প্রতিটি Process-এর নিজস্ব Page Table থাকে:** Operating System প্রতিটি process-এর জন্য আলাদা Page Table maintain করে।
একই virtual address (যেমন **0x1000**) দুইটি process-এ সম্পূর্ণ ভিন্ন physical frame-এ map হতে পারে।
ফলে প্রতিটি process নিজের address space-ই দেখতে পায়।

**2. Process সরাসরি Physical Address ব্যবহার করে না:** Application শুধুমাত্র virtual address ব্যবহার করে।
MMU ছাড়া কোনো process সরাসরি physical memory access করতে পারে না।

**3. Protection Bits:** প্রতিটি Page Table Entry-তে সাধারণত Read, Write এবং Execute permission থাকে।
যদি কোনো process এমন page access করার চেষ্টা করে যার permission নেই বা page mapping বৈধ নয়, তাহলে hardware একটি **protection fault** বা **page fault** exception generate করে।

Operating System সেই exception handle করে। Application এটি handle করতে না পারলে সাধারণত process terminate হয় (যেমন Unix/Linux-এ segmentation fault signal পাওয়া যায়)।



**4. Kernel এবং User Space আলাদা থাকে:** Virtual Memory-এর মাধ্যমে Operating System kernel memory-কে user process থেকে আলাদা রাখে।
User mode-এ থাকা কোনো process সরাসরি kernel memory access করতে পারে না।
Kernel service ব্যবহার করতে হলে process-কে **system call** করতে হয়।


## 52. What is a Translation Lookaside Buffer (TLB), and how does it speed up address translation?

```mermaid
flowchart LR
    VA[Virtual page number] --> T{TLB lookup}
    T -->|hit| F[Frame number]
    T -->|miss| PT[Page-table walk]
    PT --> U[Update TLB]
    U --> F
```

**Translation Lookaside Buffer (TLB)** হলো একটি ছোট, অত্যন্ত দ্রুতগতির (**high-speed**) **hardware cache**, যা সাধারণত **MMU (Memory Management Unit)**-এর অংশ হিসেবে বা CPU-এর memory management hardware-এর মধ্যে implement করা হয়।

এর কাজ হলো সাম্প্রতিক ব্যবহৃত **virtual page number → physical frame number** translation-গুলো cache করে রাখা, যাতে বারবার page table access করতে না হয়।

সহজভাবে বললে, **TLB হলো Page Table-এর একটি cache**।
এখানে পুরো Page Table থাকে না; বরং শুধুমাত্র সাম্প্রতিক বা frequently used কিছু Page Table Entry (PTE)-এর translation সংরক্ষিত থাকে।


### TLB কীভাবে Address Translation Speed Up করে?

Paging ব্যবস্থায় CPU যখনই কোনো virtual address access করে, তখন সেটিকে physical address-এ translate করতে হয়।
Page Table সাধারণত main memory (RAM)-এ থাকে।
Single-level page table ধরে নিলে TLB ছাড়া প্রতিটি memory access-এর জন্য সাধারণত—

1. Page Table থেকে Frame Number বের করতে একটি memory access।
2. এরপর Actual Data বা Instruction access করতে আরেকটি memory access।

Multi-level page table হলে cold page-table walk-এ একাধিক dependent memory access লাগতে পারে, তারপর actual data access হয়। Page-walk cache এই cost কিছুটা কমাতে পারে।


#### TLB কীভাবে এই সমস্যা সমাধান করে?

**1. CPU প্রথমে TLB-তে খোঁজে:** CPU যখন একটি virtual address generate করে, তখন MMU প্রথমে TLB-তে সেই page number-এর translation খোঁজে।

**2. TLB Hit:** যদি translation TLB-তে পাওয়া যায় (**TLB Hit**)—
* সরাসরি Frame Number পাওয়া যায়।
* Page Table access করার প্রয়োজন হয় না।
* দ্রুত Physical Address তৈরি করা যায়।
* এরপর RAM থেকে Actual Data access করা হয়।

যেহেতু TLB অত্যন্ত দ্রুত hardware cache, তাই TLB hit হলে address translation খুব কম সময়ে সম্পন্ন হয়।



**3. কেন এটি কার্যকর?:** Program-গুলো সাধারণত **temporal locality** প্রদর্শন করে।
অর্থাৎ, সম্প্রতি ব্যবহৃত page আবার ব্যবহৃত হওয়ার সম্ভাবনা বেশি।
TLB এই বৈশিষ্ট্যের সুবিধা নিয়ে সাম্প্রতিক translation-গুলো cache করে রাখে।

শুধু temporal নয়, **spatial locality**-ও সমান গুরুত্বপূর্ণ: একটি TLB entry পুরো একটি page (যেমন 4 KB) cover করে, তাই একই page-এর পাশাপাশি address-গুলো (array traversal, sequential code) সবাই একই entry ব্যবহার করে। Textbook-এর ভাষায় TLB **locality of reference**-এর ওপর কাজ করে।

ফলে অধিকাংশ memory access-এ Page Table পর্যন্ত যেতে হয় না এবং system performance উল্লেখযোগ্যভাবে বৃদ্ধি পায়।

**TLB-এর গঠন:** TLB হলো **associative memory** — প্রতিটি entry একটি (key = page number, value = frame number) জোড়া, এবং সব entry **parallel-এ একসাথে** খোঁজা হয়, তাই lookup অত্যন্ত দ্রুত। ব্যয়বহুল বলে আকারে ছোট (সাধারণত 32–1024 entry)। কিছু entry **wired down** করা থাকে (যেমন kernel code-এর) — যেগুলো কখনো replace হয় না। TLB পূর্ণ হলে replacement policy সাধারণত LRU বা random।

### How do you calculate Effective Access Time (EAT) with a TLB?

**Hit ratio (h)** = কত শতাংশ access-এ translation TLB-তে পাওয়া যায়।

> **EAT = h × (t + m) + (1 − h) × (t + 2m)**
> t = TLB lookup time, m = একটি memory access time। TLB miss-এ page table-এর জন্য একটি অতিরিক্ত memory access লাগে (single-level page table)।

**উদাহরণ:** m = 100 ns, TLB lookup time নগণ্য (t ≈ 0) ধরি:

| Hit ratio | হিসাব | EAT | Slowdown |
|---|---|---|---|
| 80% | 0.80 × 100 + 0.20 × 200 | **120 ns** | 20% |
| 99% | 0.99 × 100 + 0.01 × 200 | **101 ns** | 1% |

t = 20 ns ও h = 80% ধরলে: 0.80 × 120 + 0.20 × 220 = 96 + 44 = **140 ns**।

**Multi-level page table:** n-level page table-এ TLB miss হলে n বার page table access + 1 বার data access = **n + 1** memory access। যেমন 4-level (x86-64)-এ miss-এ 5 access — তাই সেখানে উচ্চ hit ratio আরও জরুরি।

**TLB reach** = TLB entry সংখ্যা × page size। 64 entry × 4 KB = 256 KB; process-এর working set এর চেয়ে বড় হলে TLB miss বাড়ে। **Huge page** (2 MB/1 GB) ব্যবহার করলে একই entry সংখ্যায় reach অনেক বেড়ে যায় — database ও JVM-এ এজন্য huge page চালু করা হয়।


### What happens on a TLB miss, and how is the page table consulted afterward?

**TLB Miss** ঘটে যখন চাওয়া page-এর translation TLB-তে পাওয়া যায় না।

**TLB Miss-এর ধাপগুলো:**

**1. Page Table Walk:** x86-এর মতো hardware-managed TLB architecture-এ MMU page table walk করে; multi-level table হলে প্রয়োজনীয় level traverse করে mapping বের করে। কিছু architecture-এ TLB miss software handler refill করে। Exact mechanism architecture-dependent।


**2. Translation পাওয়া গেলে:** যদি Page Table-এ বৈধ mapping পাওয়া যায়—

* সংশ্লিষ্ট Frame Number পাওয়া যায়।
* নতুন translation TLB-তে insert করা হয়।
* এরপর Actual Data access করা হয়।

যদি TLB পূর্ণ থাকে, তাহলে কোনো একটি পুরোনো entry replacement policy অনুযায়ী সরিয়ে নতুন entry রাখা হয়।


**3. যদি Page Memory-তে না থাকে**: যদি Page Table দেখায় যে page বর্তমানে RAM-এ নেই, তাহলে **Page Fault** ঘটে।

এক্ষেত্রে Operating System—

1. Page Fault handler execute করে এবং access বৈধ কিনা দেখে।
2. একটি free frame নেয়; না থাকলে একটি page replace করে (dirty হলে আগে write-back)।
3. Page-টি executable file অথবা swap space থেকে সেই frame-এ নিয়ে আসে।
4. Page Table update করে।
5. TLB update করে।
6. Faulting instruction পুনরায় execute করে।


#### TLB Miss-এর Cost:

TLB Miss হলে—

* Page Table Walk করতে হয়।
* অতিরিক্ত memory access লাগে।

আর যদি Page Fault-ও ঘটে, তাহলে disk access লাগার কারণে delay অনেক বেড়ে যায়।


### What is a TLB flush, and when does it need to happen?
**TLB Flush** হলো এমন একটি operation যেখানে TLB-এর সব entry অথবা নির্দিষ্ট কিছু entry invalidate করা হয়।
এর ফলে পুরোনো translation আর ব্যবহার করা যায় না।



**কেন TLB Flush প্রয়োজন হয়?** TLB-এর প্রতিটি entry একটি নির্দিষ্ট address space-এর জন্য valid।
কারণ প্রতিটি process-এর নিজস্ব Page Table থাকে।
একই virtual address দুইটি process-এ সম্পূর্ণ ভিন্ন physical frame-এ map হতে পারে।

তাই পুরোনো translation ভুল process-এর ক্ষেত্রে ব্যবহার করা গেলে memory corruption বা security সমস্যা হতে পারে।

**কখন TLB Flush করা হয়?**


**1. Context Switch:** একটি process থেকে অন্য process-এ switch হলে address space পরিবর্তিত হয়।
পুরোনো translation নতুন process-এর জন্য সাধারণত valid থাকে না।
অনেক architecture-এ তাই Context Switch-এর সময় TLB flush করা হয়।

তবে আধুনিক processor-এ **ASID (Address Space Identifier)** বা **PCID (Process-Context Identifier)** ব্যবহৃত হলে প্রতিবার পুরো TLB flush করার প্রয়োজন হয় না। প্রতিটি TLB entry নির্দিষ্ট address space-এর সঙ্গে tag করা থাকে।

**2. Page Table পরিবর্তন হলে:** যদি কোনো page—
* Unmap করা হয়,
* Permission পরিবর্তন করা হয়,
* অথবা নতুন Frame-এ remap করা হয়,

তাহলে সংশ্লিষ্ট TLB entry invalidate করতে হয়।
নইলে stale translation ব্যবহৃত হতে পারে।


**3. Address-space destruction/reuse:** Process শেষ হলে তার page table আর valid থাকে না। OS architecture অনুযায়ী targeted invalidation, ASID/PCID generation change বা lazy invalidation ব্যবহার করতে পারে; প্রতিবার synchronous full-TLB flush বাধ্যতামূলক নয়।

**4. Kernel Memory Mapping পরিবর্তন হলে:** Operating System যদি Kernel-এর memory mapping পরিবর্তন করে, তাহলে সংশ্লিষ্ট TLB entry invalidate করতে হতে পারে।


**TLB Flush-এর Cost**

TLB Flush-এর পরে TLB-তে খুব কম translation থাকে।
ফলে কিছু সময়ের জন্য অনেক **TLB Miss** ঘটে।
একে অনেক সময় **Cold TLB** অবস্থা বলা হয়।
এই সময় address translation তুলনামূলক ধীর হয়।
এই কারণেই আধুনিক processor-গুলো **ASID/PCID** ব্যবহার করে অপ্রয়োজনীয় TLB Flush এড়ানোর চেষ্টা করে।


## 53. What is demand paging, and how does a page fault work end-to-end?

```mermaid
sequenceDiagram
    participant P as Process
    participant K as OS
    participant D as Disk
    participant M as RAM
    P->>K: access non-resident page
    K->>D: read page from backing store
    D-->>M: load into free or replaced frame
    K->>K: update page table and TLB
    K-->>P: restart faulting instruction
```

**Demand Paging** হলো **Virtual Memory** বাস্তবায়নের একটি technique, যেখানে কোনো page **শুধুমাত্র তখনই RAM-এ load করা হয় যখন সেটি প্রথমবার সত্যিই প্রয়োজন হয় (on demand)**।

অর্থাৎ, process শুরু হওয়ার সময় তার পুরো memory image একসঙ্গে RAM-এ load করা হয় না। বরং **lazy loading** ব্যবহার করা হয়—শুধুমাত্র execution-এর জন্য প্রয়োজনীয় page-গুলো RAM-এ আনা হয়।

**মূল ধারণা**

* Process-এর virtual address space ছোট ছোট fixed-size **page**-এ বিভক্ত থাকে।
* শুরুতে অনেক page RAM-এ থাকে না; Page Table-এ সেগুলোর **Present (Valid) Bit = 0** থাকে।
* CPU যখন এমন কোনো page access করে যা RAM-এ নেই, তখন **Page Fault** exception ঘটে।
* Operating System তখন প্রয়োজনীয় page RAM-এ load করে এবং execution পুনরায় শুরু করে।


### Demand Paging-এর সুবিধা

**1. কম Memory ব্যবহার:** যেসব page কখনো access-ই করা হয় না, সেগুলো RAM-এ load করার প্রয়োজন হয় না।
ফলে memory সাশ্রয় হয়।

**2. দ্রুত Process Startup:** Execution শুরু করার জন্য যতটুকু page প্রয়োজন, শুধুমাত্র সেটুকুই load করা হয়।
ফলে process দ্রুত শুরু করা যায়।

**3. Higher Degree of Multiprogramming:** প্রতিটি process কম RAM ব্যবহার করায় একই RAM-এ আরও বেশি process manage করা সম্ভব হয়।

**4. Efficient Memory Utilization:** RAM-এ শুধুমাত্র active page-গুলো থাকে।
অপ্রয়োজনীয় page RAM দখল করে রাখে না।

**Demand Paging-এর trade-off:** প্রথমবার কোনো page access করলে page fault হতে পারে। Page fault handle করতে disk I/O লাগলে delay অনেক বেশি হয়। তাই demand paging memory save করলেও page fault rate বেশি হলে performance কমে যায়।

**Key terms:**

* **Pure demand paging:** process শুরু হয় RAM-এ **একটিও page ছাড়া**; প্রথম instruction-ই page fault ঘটায়, তারপর প্রতিটি নতুন page প্রথম ব্যবহারে আসে।
* **Lazy swapper / pager:** দরকার না হলে কোনো page আনে না। পুরো process swap করা "swapper", একটি একটি page নিয়ে কাজ করা "pager"।
* **প্রয়োজনীয় hardware support:** (১) page table-এ **valid–invalid bit**, (২) **secondary memory/swap space** (non-resident page রাখার জায়গা), (৩) **instruction restart** — page fault-এর পর একই instruction আবার শুরু করার ক্ষমতা।
* **Instruction restart-এর সমস্যা:** একটি instruction যদি অনেক byte একসাথে move করে (যেমন block copy) এবং মাঝপথে fault হয়, অর্ধেক কাজ হয়ে গেছে — আবার শুরু করলে ভুল হতে পারে (source ও destination overlap হলে)। সমাধান: instruction শুরুর আগে দুই প্রান্তের page-ই access করে নিশ্চিত হওয়া, অথবা পুরনো মান temporary register-এ রেখে fault হলে ফিরিয়ে আনা।

### How does the page-fault rate affect Effective Access Time?

Page fault rate **p** (0 ≤ p ≤ 1) হলে:

> **EAT = (1 − p) × ma + p × page fault service time**
> ma = memory access time

**উদাহরণ:** ma = 200 ns, page fault service time = 8 ms = 8,000,000 ns

* EAT = (1 − p) × 200 + p × 8,000,000 = **200 + 7,999,800 × p** ns
* p = 1/1000 (প্রতি 1000 access-এ একটি fault) → EAT ≈ 200 + 8000 = **8.2 µs** — অর্থাৎ **40 গুণ ধীর**!
* Slowdown 10%-এর কম রাখতে: 220 > 200 + 7,999,800 × p → p < 20 / 7,999,800 → **p < 1 / 399,990** — প্রায় 4 লাখ access-এ একটির বেশি fault চলবে না।

**শিক্ষা:** disk access memory-র চেয়ে কয়েক হাজার থেকে লক্ষ গুণ ধীর (এই উদাহরণে 8 ms / 200 ns = **40,000 গুণ**), তাই page fault rate অত্যন্ত কম রাখা জরুরি — এজন্যই ভালো replacement algorithm ও যথেষ্ট frame দরকার। Page fault service time-এর তিনটি অংশ: interrupt সামলানো, page read (সবচেয়ে বড় অংশ), process restart।

### Combined EAT numerical (TLB + page table + page fault + dirty page)

**প্রশ্ন:** TLB lookup = 20 ns, memory access = 100 ns, TLB hit ratio = 80%, page fault rate p = 0.0001। Victim page clean হলে fault service = 8 ms, dirty হলে 16 ms (আগে write-back, তারপর read); 70% victim dirty। EAT কত?

**ধরে নেওয়া (assumptions):**

* Single-level page table, TLB lookup ও memory access পরপর (parallel নয়)।
* Fault হলে service time-এর পর instruction restart হয়, তখন আবার একটি সাধারণ access (≈ 140 ns) লাগে।
* Fault ধরা পড়ার আগের TLB/page-table check-এর কয়েক ns, ms-এর পাশে নগণ্য বলে বাদ।

**ধাপ 1 — গড় fault service time (dirty page সহ):**

* = 0.3 × 8 + 0.7 × 16 = 2.4 + 11.2 = **13.6 ms = 13,600,000 ns**

**ধাপ 2 — fault না হলে access time (TLB সহ):**

* TLB hit = 20 + 100 = 120 ns; TLB miss = 20 + 100 (page table) + 100 (data) = 220 ns
* = 0.8 × 120 + 0.2 × 220 = 96 + 44 = **140 ns**

**ধাপ 3 — মোট EAT:**

* EAT = (1 − p) × 140 + p × (13,600,000 + 140)
* = 0.9999 × 140 + 0.0001 × 13,600,140 = 139.986 + 1,360.014 = **1,500 ns (1.5 µs)**
* অর্থাৎ fault ছাড়া 140 ns-এর তুলনায় প্রায় **10.7 গুণ ধীর** — 10,000-এ মাত্র একটি fault-ই EAT-এর বেশিরভাগ খরচ।

**Multi-level হলে (এক লাইনে):** 4-level page table, TLB hit 98%, t = 20 ns, m = 100 ns → hit = 120 ns, miss = 20 + 4 × 100 + 100 = 520 ns → EAT = 0.98 × 120 + 0.02 × 520 = 117.6 + 10.4 = **128 ns**।

**Exam trap:** dirty victim-এর service time দ্বিগুণ (write + read) — শুধু 8 ms ধরলে উত্তর ভুল হবে; আর প্রশ্নে "TLB lookup time" দেওয়া থাকলে hit ও miss **দুটিতেই** t যোগ করুন; ms ও ns মেশানোর আগে একই unit-এ (ns) আনুন।

### What steps does the OS take when a page fault occurs?

**Page Fault** হলো একটি **hardware exception**, যা address translation বা permission check সফলভাবে সম্পন্ন না হলে ঘটে—যেমন page non-present, write-protected COW page-এ write, অথবা invalid/protected address access। Demand paging-এর non-present fault স্বাভাবিক ও recoverable হতে পারে; সব page fault স্বাভাবিক বা disk-backed নয়।


#### Page Fault End-to-End কীভাবে কাজ করে?

**Step 1: Virtual Address Generate:** CPU একটি instruction execute করার সময় একটি virtual address generate করে।
MMU cached translation/permission check করে এবং প্রয়োজন হলে Page Table consult করে। Mapping absent থাকলে বা requested access permission violate করলে hardware Page Fault তোলে।


**Step 2: Page Fault Exception:** Hardware একটি **Page Fault Exception** generate করে।
CPU control Operating System-এর Page Fault Handler-এর কাছে চলে যায়।
Process-এর execution context (যেমন Program Counter, Registers ইত্যাদি) সংরক্ষণ করা হয়।


**Step 3: Access বৈধ কিনা যাচাই:** Operating System প্রথমে পরীক্ষা করে—

* Addressটি process-এর address space-এর মধ্যে আছে কিনা।
* Process-এর সেই page access করার অনুমতি আছে কিনা।

যদি access অবৈধ হয়, তাহলে Operating System exception report করে (যেমন Unix/Linux-এ segmentation fault signal), এবং সাধারণত process terminate হয়।
যদি access বৈধ হয়, তাহলে পরবর্তী ধাপে যাওয়া হয়।


**Step 4: Free Frame খোঁজা:** Operating System RAM-এ একটি free frame খোঁজে।
* যদি free frame থাকে, সেটি ব্যবহার করা হয়।
* যদি free frame না থাকে, তাহলে একটি **Page Replacement Algorithm** ব্যবহার করা হয় (যেমন FIFO, Clock বা LRU approximation)।

Victim page dirty হলে সেটিকে আগে disk-এ write-back করা হয়।


**Step 5: Page Materialize করা:** Major fault হলে Operating System page executable/mapped file বা swap থেকে RAM-এ load করে; disk/storage I/O চলার সময় process block করে এবং scheduler অন্য task চালায়। Minor fault-এ demand-zero page allocate বা COW copy তৈরি করা যায়, যেখানে storage I/O ও দীর্ঘ blocking প্রয়োজন নাও হতে পারে।


**Step 6: Page Table Update:** Page সফলভাবে RAM-এ আসার পরে—

* সংশ্লিষ্ট Frame Number Page Table Entry-তে লেখা হয়।
* Present (Valid) Bit = 1 করা হয়।
* প্রয়োজনীয় অন্যান্য status bit-ও update করা হয়।

নতুন translation পরবর্তীতে TLB-তেও cache হতে পারে।

**Step 7: Process runnable হয়:** Major fault-এর I/O complete হলে process ready/runnable হয়। Minor fault handler completion-এর পর kernel সরাসরি একই task-এ ফেরতও যেতে পারে।


**Step 8: Faulting Instruction পুনরায় Execute:** যখন Process আবার CPU পায়, তখন যে instruction Page Fault ঘটিয়েছিল, সেটি পুনরায় execute করা হয়।

এবার Page RAM-এ থাকায় Address Translation সফল হয় এবং execution স্বাভাবিকভাবে চলতে থাকে।


**পুরো Flow**

নিচের diagram-টি non-present, storage-backed **major page fault**-এর simplified path দেখায়। Demand-zero/COW minor fault বা protection fault-এর path কিছু ধাপে আলাদা হতে পারে।

```text
CPU Virtual Address
        │
        ▼
     TLB Lookup
        │
        ▼
    TLB Miss
        │
        ▼
   Page Table Lookup
        │
        ▼
 Present Bit = 0 ?
        │
      Yes
        │
        ▼
 Page Fault Exception
        │
        ▼
 Operating System
        │
        ▼
 Legal Access?
   │           │
  No          Yes
   │           │
Terminate   Find Free Frame
                │
 Free Frame আছে?
    │          │
   Yes         No
    │          │
    │     Page Replacement
    │          │
    │     Dirty Page?
    │       │        │
    │      Yes       No
    │       │        │
    │   Write Back   │
    │       │        │
    └───────┴────────┘
            │
            ▼
Load Required Page
        │
        ▼
Update Page Table
        │
        ▼
Ready Queue
        │
        ▼
Restart Faulting Instruction
```





## 54. What are the common page replacement algorithms?

```mermaid
flowchart TB
    F[Page fault with no free frame] --> A{Replacement policy}
    A --> FIFO[Evict oldest loaded page]
    A --> LRU[Evict least recently used page]
    A --> OPT[Evict page used farthest in future]
    A --> Clock[Approximate LRU with reference bit]
```

যখন একটি **page fault** ঘটে এবং physical memory-তে কোনো **free frame** না থাকে, তখন OS-কে RAM-এ থাকা কোনো একটি existing page বেছে সরিয়ে ফেলতে হয়। এই page-কে **victim page** বলা হয়। কোন page সরানো হবে, সেটি ঠিক করার strategy-ই হলো **page replacement algorithm**।

ভালো page replacement algorithm-এর লক্ষ্য:

* **page fault rate** কমানো
* dirty page write-back কমানো
* frequently used page RAM-এ রাখা
* implementation overhead reasonable রাখা


### FIFO, LRU, Optimal, এবং LFU/MFU — তুলনামূলক আলোচনা

#### 1. FIFO (First-In-First-Out)

* **ধারণা:** যে page সবচেয়ে আগে RAM-এ এসেছিল, সেটিকে আগে সরানো হয়।
* **বাস্তবায়ন:** একটি simple queue maintain করা হয়।
* **সুবিধা:** implement করা সহজ এবং overhead কম।
* **অসুবিধা:** পুরোনো page এখনো frequently used হতে পারে। FIFO usage pattern দেখে না, তাই decision খারাপ হতে পারে। এছাড়া এটি **Belady's Anomaly**-তে ভুগতে পারে।

#### 2. LRU (Least Recently Used)

* **ধারণা:** যে page সবচেয়ে দীর্ঘ সময় ধরে access হয়নি, সেটিকে সরানো হয়।
* **ভিত্তি:** temporal locality — সম্প্রতি ব্যবহৃত page আবার ব্যবহৃত হওয়ার সম্ভাবনা বেশি।
* **সুবিধা:** সাধারণত FIFO-এর চেয়ে ভালো performance দেয়।
* **অসুবিধা:** Exact LRU implement করা costly, কারণ প্রতিটি page access-এর recency track করতে হয়।

#### 3. Optimal (OPT / MIN)

* **ধারণা:** যে page ভবিষ্যতে সবচেয়ে দেরিতে ব্যবহৃত হবে, বা আর ব্যবহৃতই হবে না, সেটিকে সরানো হয়।
* **বৈশিষ্ট্য:** theoretically সবচেয়ে কম page fault rate দেয়।
* **সীমাবদ্ধতা:** বাস্তবে implement করা যায় না, কারণ future reference string আগে থেকে জানা থাকে না। এটি benchmark হিসেবে ব্যবহৃত হয়।

#### 4. LFU (Least Frequently Used)

* **ধারণা:** যে page সবচেয়ে কমবার ব্যবহৃত হয়েছে, সেটিকে সরানো হয়।
* **যুক্তি:** কম ব্যবহৃত page ভবিষ্যতেও কম দরকার হতে পারে।
* **অসুবিধা:** নতুন দরকারি page-এর count কম থাকায় সেটি ভুলভাবে remove হতে পারে। পুরোনো page historically বেশি ব্যবহৃত হলেও এখন useless হতে পারে।

#### 5. MFU (Most Frequently Used)

* **ধারণা:** LFU-এর বিপরীত — যে page সবচেয়ে বেশি ব্যবহৃত হয়েছে, সেটিকে সরানো হয়।
* **যুক্তি:** page অনেকবার ব্যবহার হয়ে গেলে তার কাজ শেষ হয়ে থাকতে পারে।
* **বাস্তবে ব্যবহার:** LFU/MFU সাধারণ-purpose OS page replacement-এ খুব কম ব্যবহৃত হয়, কারণ counter maintain costly এবং access pattern predict করা কঠিন।

#### সারসংক্ষেপ তুলনা

| Algorithm | ভিত্তি | Performance | Practical Implementation |
| --- | --- | --- | --- |
| FIFO | Age (কতক্ষণ আগে এসেছে) | সাধারণত খারাপ | সহজ, কম overhead |
| LRU | Recency (কতক্ষণ আগে ব্যবহার হয়েছে) | ভালো; এর approximations widely ব্যবহৃত | Exact implementation costly |
| Optimal | Future knowledge | সর্বোত্তম (theoretical) | বাস্তবে সম্ভব না |
| LFU | Frequency (কতবার ব্যবহার হয়েছে) | মাঝারি, কিছু সমস্যা আছে | Costly, কম ব্যবহৃত |
| MFU | Frequency (উল্টো logic) | সাধারণত খারাপ | কম ব্যবহৃত |


### Worked example: FIFO, LRU, and Optimal on the same reference string

Exam-এর সবচেয়ে common numerical। Reference string (20টি reference), **3 frame**, শুরুতে সব frame খালি। **F** = page fault। (প্রথম 3টি reference খালি frame ভরায় — এগুলো **compulsory/cold miss**, সব algorithm-এই fault।)

**FIFO** — সবচেয়ে আগে আসা page বের হয়:

```text
Ref     7  0  1  2  0  3  0  4  2  3  0  3  2  1  2  0  1  7  0  1
Frame1  7  7  7  2  2  2  2  4  4  4  0  0  0  0  0  0  0  7  7  7
Frame2  -  0  0  0  0  3  3  3  2  2  2  2  2  1  1  1  1  1  0  0
Frame3  -  -  1  1  1  1  0  0  0  3  3  3  3  3  2  2  2  2  2  1
Fault   F  F  F  F     F  F  F  F  F  F        F  F        F  F  F
```

**মোট 15 fault** (hit 5)। লক্ষ্য করুন index 5-এ (ref 3) FIFO page 0-কে বের করে দেয় — যদিও 0 ঠিক আগের reference-এ (index 4) ব্যবহৃত হয়েছে, সে সবচেয়ে আগে এসেছিল বলে; ফলে পরের ref 0 (index 6)-এ আবার fault। FIFO ব্যবহার দেখে না।

**LRU** — সবচেয়ে দীর্ঘ সময় ব্যবহার না হওয়া page বের হয় (অতীতের দিকে তাকান):

```text
Ref     7  0  1  2  0  3  0  4  2  3  0  3  2  1  2  0  1  7  0  1
Frame1  7  7  7  2  2  2  2  4  4  4  0  0  0  1  1  1  1  1  1  1
Frame2  -  0  0  0  0  0  0  0  0  3  3  3  3  3  3  0  0  0  0  0
Frame3  -  -  1  1  1  3  3  3  2  2  2  2  2  2  2  2  2  7  7  7
Fault   F  F  F  F     F     F  F  F  F        F     F     F
```

**মোট 12 fault**। উদাহরণ: ref 4-এ (index 7) frame-এ 2, 0, 3 আছে; শেষ ব্যবহার — 2 (index 3), 3 (index 5), 0 (index 6) → সবচেয়ে পুরনো ব্যবহার **2** → 2 বের হয়।

**Optimal** — ভবিষ্যতে সবচেয়ে দেরিতে লাগবে এমন page বের হয় (সামনের দিকে তাকান):

```text
Ref     7  0  1  2  0  3  0  4  2  3  0  3  2  1  2  0  1  7  0  1
Frame1  7  7  7  2  2  2  2  2  2  2  2  2  2  2  2  2  2  7  7  7
Frame2  -  0  0  0  0  0  0  4  4  4  0  0  0  0  0  0  0  0  0  0
Frame3  -  -  1  1  1  3  3  3  3  3  3  3  3  1  1  1  1  1  1  1
Fault   F  F  F  F     F     F        F        F           F
```

**মোট 9 fault** — যেকোনো algorithm-এর পক্ষে এর চেয়ে কম সম্ভব নয়। উদাহরণ: ref 2 (index 3)-এ frame-এ 7, 0, 1; সামনে 0 লাগবে index 4-এ, 1 লাগবে index 13-এ, 7 লাগবে index 17-এ → সবচেয়ে দেরিতে **7** → 7 বের হয়।

| Algorithm | Fault (3 frame) | Hit ratio |
|---|---|---|
| FIFO | 15 | 25% |
| LRU | 12 | 40% |
| Optimal | **9** | 55% |

**Exam traps:**

* Optimal-এ একাধিক page ভবিষ্যতে আর কখনো না লাগলে তাদের যেকোনোটি victim হতে পারে (সাধারণত FIFO ক্রমে) — উত্তরের fault সংখ্যা একই থাকে।
* LRU-তে "সবচেয়ে কম বার ব্যবহৃত" নয়, "**সবচেয়ে আগে শেষবার** ব্যবহৃত" page বের হয় (কম বার = LFU)।
* Hit হলে FIFO-র ক্রম বদলায় না, কিন্তু LRU-র recency বদলায়।

### Belady's Anomaly কী, এবং কোন Algorithm এতে ভোগে?

**Belady's Anomaly** হলো counter-intuitive একটি পরিস্থিতি, যেখানে physical memory-তে **frame-এর সংখ্যা বাড়ানো হলেও page fault-এর সংখ্যা কমার বদলে বেড়ে যায়**।

সাধারণ যুক্তি অনুযায়ী মনে হওয়া উচিত যে বেশি frame দিলে বেশি page RAM এ রাখা যাবে, তাই fault কমবে — কিন্তু কিছু নির্দিষ্ট algorithm এ এবং কিছু নির্দিষ্ট reference string এ, বাস্তবে উল্টোটা ঘটে।

**কোন Algorithm এতে ভোগে:**

**FIFO** algorithm এই anomaly-তে ভুগতে পারে। এর কারণ হলো FIFO শুধুমাত্র page কতক্ষণ আগে RAM-এ এসেছে সেটা বিবেচনা করে, page কতটা useful বা recently used সেটি বিবেচনা করে না।

**গুরুত্বপূর্ণ তথ্য:**

* **LRU এবং Optimal** algorithm Belady's Anomaly-তে ভোগে না। এদের **stack property** আছে।
* Stack property মানে, `N` frame-এর সাথে যে pageগুলো RAM-এ থাকে, সেগুলো `N+1` frame-এর সাথে RAM-এ থাকা pageগুলোর subset হবে।
* FIFO-এর এই stack property নেই, তাই এটি anomaly-তে পড়তে পারে।


**Belady's anomaly-র classic উদাহরণ (FIFO):** reference string `1 2 3 4 1 2 5 1 2 3 4 5`

```text
3 frames → 9 faults
Ref     1  2  3  4  1  2  5  1  2  3  4  5
Frame1  1  1  1  4  4  4  5  5  5  5  5  5
Frame2  -  2  2  2  1  1  1  1  1  3  3  3
Frame3  -  -  3  3  3  2  2  2  2  2  4  4
Fault   F  F  F  F  F  F  F        F  F

4 frames → 10 faults   (frame বাড়ল, অথচ fault বাড়ল!)
Ref     1  2  3  4  1  2  5  1  2  3  4  5
Frame1  1  1  1  1  1  1  5  5  5  5  4  4
Frame2  -  2  2  2  2  2  2  1  1  1  1  5
Frame3  -  -  3  3  3  3  3  3  2  2  2  2
Frame4  -  -  -  4  4  4  4  4  4  3  3  3
Fault   F  F  F  F        F  F  F  F  F  F
```

4 frame-এ 5 আসার সময় সবচেয়ে পুরনো 1 বের হয়, ঠিক পরেই 1, তারপর 2 লাগে — একের পর এক দরকারি page বের হতে থাকে।

* Second-chance/Clock algorithm-ও stack algorithm নয়, তাই তাতেও anomaly ঘটতে পারে।


### বাস্তবে LRU কীভাবে approximate করা হয়?

Pure LRU implement করতে হলে প্রতিটি page access-এর জন্য timestamp বা linked list/stack maintain করতে হয়। প্রতিটি memory reference-এ এই structure update করা costly। তাই practical systems সাধারণত LRU approximation ব্যবহার করে।

**Exact LRU-র দুটি implementation:**

* **Counter/timestamp:** প্রতিটি memory reference-এ CPU clock মান সেই page-এর page table entry-তে লেখা হয়; victim = সবচেয়ে ছোট timestamp-এর page। সমস্যা: replacement-এ পুরো table search, এবং প্রতি access-এ memory write।
* **Stack (doubly linked list):** page ব্যবহৃত হলেই তাকে stack-এর top-এ সরানো হয়; victim = bottom-এর page। Victim খুঁজতে search লাগে না, কিন্তু প্রতিটি reference-এ কয়েকটি pointer বদলাতে হয়।

দুটোই প্রতিটি memory access-এ hardware support চায় — যা বাস্তবে খুব ব্যয়বহুল। তাই approximation:

**Additional-reference-bits algorithm:** প্রতিটি page-এর জন্য একটি 8-bit shift register। নির্দিষ্ট interval-এ (যেমন প্রতি 100 ms) timer interrupt-এ OS প্রতিটি register **ডানে shift** করে এবং reference bit-কে সবচেয়ে বাঁয়ের bit-এ বসায়, তারপর reference bit মুছে দেয়। Register-কে unsigned সংখ্যা ধরলে **সবচেয়ে ছোট মান = LRU-র সবচেয়ে কাছাকাছি**। যেমন `11000100` (সম্প্রতি ব্যবহৃত) > `01110111` (একটু আগে বেশি ব্যবহৃত, সম্প্রতি নয়) → দ্বিতীয়টি আগে বের হবে।

#### Clock Algorithm (Second-Chance Algorithm)

এটি সবচেয়ে common LRU approximation technique-এর একটি।

**কীভাবে কাজ করে:**

1. প্রতিটি page-এর জন্য একটি **reference bit** বা **use bit** রাখা হয়।
2. কোনো page access হলে hardware সেই page-এর reference bit `1` করে।
3. pageগুলো circular list/queue আকারে থাকে, এবং একটি pointer বা clock hand ঘুরতে থাকে।
4. page replace দরকার হলে pointer pageগুলো check করে:
   * reference bit `0` হলে pageটি victim হিসেবে বেছে নেওয়া হয়।
   * reference bit `1` হলে pageটিকে second chance দেওয়া হয়, bit `0` করা হয়, এবং pointer সামনে যায়।
5. এই প্রক্রিয়া চলতে থাকে যতক্ষণ না reference bit 0 থাকা একটা page খুঁজে পাওয়া যায়।

**কেন এটা LRU এর একটা ভালো Approximation:**

* এটি exact recency track না করলেও recent use-এর rough signal দেয়।
* এটি implement করা সহজ: reference bit এবং circular pointer দরকার, exact timestamp/linked list দরকার হয় না।


**ছোট উদাহরণ:** 4 frame-এ page A, B, C, D (reference bit যথাক্রমে 1, 0, 1, 1), clock hand A-তে। নতুন page E আনতে হবে:

```text
A(1) → bit 0 করুন, সামনে যান
B(0) → victim! B-এর জায়গায় E বসে (E-এর bit 1), hand C-তে যায়
```

**যদি সব page-এর bit 1 হয়:** hand পুরো এক চক্কর ঘুরে সবার bit 0 করে, তারপর প্রথম page-টিই victim হয় — অর্থাৎ Clock তখন **FIFO-র মতো** আচরণ করে।

**Enhanced Second-Chance-এর চারটি class** (reference bit, modify/dirty bit):

| (ref, dirty) | অর্থ | Victim হিসেবে |
|---|---|---|
| (0, 0) | সম্প্রতি ব্যবহৃত নয়, পরিবর্তিতও নয় | **সবচেয়ে ভালো** — সরাসরি বাদ, write লাগে না |
| (0, 1) | সম্প্রতি ব্যবহৃত নয়, কিন্তু dirty | দ্বিতীয় — বাদ দিতে আগে disk-এ লিখতে হবে |
| (1, 0) | সম্প্রতি ব্যবহৃত, clean | তৃতীয় — শীঘ্রই আবার লাগতে পারে |
| (1, 1) | সম্প্রতি ব্যবহৃত এবং dirty | **সবচেয়ে খারাপ** |

Victim খুঁজতে clock-কে সর্বনিম্ন non-empty class পেতে **কয়েকবার ঘুরতে** হতে পারে। Dirty page-কে কম পছন্দ করা হয়, কারণ তাকে বাদ দিলে একটি অতিরিক্ত disk write লাগে।

**LFU/MFU (counting-based):** প্রতিটি page কতবার ব্যবহৃত হয়েছে তার counter রাখা হয়। LFU-র সমস্যা: শুরুতে খুব বেশি ব্যবহৃত page পরে অপ্রয়োজনীয় হলেও তার বড় count তাকে বহুদিন RAM-এ রাখে। সমাধান: নিয়মিত interval-এ সব count **ডানে 1 bit shift** (অর্থাৎ অর্ধেক) করা — পুরনো ব্যবহারের গুরুত্ব ধীরে ধীরে কমে (**aging**)।

**Page buffering:** অনেক OS সবসময় কিছু free frame-এর একটি pool রাখে। Page fault-এ নতুন page সাথে সাথে free frame-এ পড়া হয়, victim-কে পরে অবসর সময়ে লেখা হয় — ফলে fault-handling দ্রুত হয়। Victim আবার দরকার হলে এবং তার frame তখনো overwrite না হলে, disk ছাড়াই ফেরত পাওয়া যায়।

**সংক্ষেপে:** Clock/Second-Chance Algorithm pure LRU-এর মতো নিখুঁত না হলেও কম overhead-এ ভালো practical result দেয়।


### Thrashing কী, এবং page replacement-এর সাথে এর সম্পর্ক কী?

**Thrashing** হলো এমন অবস্থা যেখানে system useful work করার চেয়ে page fault handle করা এবং page swap in/out করাতেই বেশি সময় ব্যয় করে।

এটি সাধারণত ঘটে যখন:

* RAM-এর তুলনায় active process/page demand অনেক বেশি
* process-এর **working set** RAM-এ ধরছে না
* OS অতিরিক্ত multiprogramming করছে
* page replacement algorithm বারবার দরকারি page-ই বের করে দিচ্ছে

**Working set** বলতে একটি process সাম্প্রতিক সময়ে যে pageগুলো actively ব্যবহার করছে সেই set বোঝায়। যদি কোনো process-এর working set RAM-এ রাখা না যায়, তাহলে সে বারবার page fault করবে।

Thrashing-এর লক্ষণ:

* CPU utilization কমে যায়
* disk I/O খুব বেড়ে যায়
* page fault rate অনেক বেশি হয়
* system sluggish হয়ে যায়

**সমাধান/Control**

* multiprogramming degree কমানো
* process-এর resident set/frame allocation বাড়ানো
* working-set based বা page-fault-frequency based control ব্যবহার করা
* বেশি RAM যোগ করা


**Thrashing-এর দুষ্টচক্র (কেন এটি নিজে থেকে খারাপ হতে থাকে):**

```text
Process-এর frame কম → বেশি page fault → process-গুলো I/O-র জন্য block
        ↑                                              ↓
OS নতুন process ঢোকায় ← OS দেখে "CPU utilization কম" ← CPU অলস
(degree of multiprogramming বাড়ায়)
```

Degree of multiprogramming বাড়ালে শুরুতে CPU utilization বাড়ে, একটি সীমার পর হঠাৎ **খাড়াভাবে পড়ে যায়** — সেই বিন্দু থেকে thrashing শুরু। **Locality model:** process এক locality (একসাথে ব্যবহৃত page-এর set, যেমন একটি function-এর code ও data) থেকে আরেকটিতে যায়; বর্তমান locality-র সব page RAM-এ না ধরলে thrashing হয়।

**Working-set model:**

* **Δ (working-set window):** সর্বশেষ Δ সংখ্যক page reference।
* **WSSᵢ:** process i-এর সর্বশেষ Δ reference-এ যতগুলো **আলাদা** page ব্যবহৃত হয়েছে।
* **D = Σ WSSᵢ** = মোট চাহিদা। মোট frame **m** হলে, **D > m → thrashing** — তখন OS একটি process **suspend** (swap out) করে তার frame অন্যদের দেয়।
* Δ খুব ছোট হলে পুরো locality ধরা পড়ে না; খুব বড় হলে একাধিক locality মিশে যায় (অতিরিক্ত frame দাবি)।
* উদাহরণ: Δ = 10, সর্বশেষ 10 reference `1 2 1 5 7 7 7 7 5 1` → working set `{1, 2, 5, 7}`, WSS = 4।
* Exact হিসাব ব্যয়বহুল, তাই approximation: timer interrupt + reference bit (প্রতি interval-এ reference bit দেখে বোঝা হয় page window-এর মধ্যে ব্যবহৃত হয়েছে কিনা)।

**Page-Fault Frequency (PFF):** সরাসরি fault rate নিয়ন্ত্রণ — আরও সহজ পদ্ধতি।

* Fault rate **upper bound-এর উপরে** গেলে → process-কে **আরও frame** দিন।
* **Lower bound-এর নিচে** নামলে → process-এর কাছ থেকে **frame নিয়ে নিন** (তার বেশি আছে)।
* বাড়তি frame দেওয়ার মতো free frame না থাকলে → একটি process suspend করুন।

### How are frames allocated among processes?

* **Minimum frame সংখ্যা:** architecture ঠিক করে — একটি instruction যতগুলো আলাদা page ছুঁতে পারে (instruction নিজে ও তার operand), অন্তত ততগুলো frame না দিলে instruction কখনো শেষই হবে না।
* **Equal allocation:** m frame, n process → প্রত্যেকে m/n। যেমন 93 frame, 5 process → প্রত্যেকে 18, বাকি 3 free pool-এ।
* **Proportional allocation:** process-এর size অনুযায়ী — **aᵢ = (sᵢ / S) × m**, S = সব process-এর size-এর যোগফল।
  * উদাহরণ: m = 62, P1 = 10 page, P2 = 127 page, S = 137 → a₁ = ⌊10/137 × 62⌋ = ⌊4.53⌋ = **4**, a₂ = ⌊127/137 × 62⌋ = ⌊57.47⌋ = **57**।
  * Size-এর বদলে (বা সাথে) priority অনুযায়ীও ভাগ করা যায়।

**Global বনাম local replacement:**

| | Global | Local |
|---|---|---|
| Victim কোথা থেকে | সব process-এর frame থেকে | শুধু নিজের frame থেকে |
| সুবিধা | বেশি throughput, flexible — সাধারণত ব্যবহৃত | একটি process-এর আচরণ অন্যকে প্রভাবিত করে না |
| অসুবিধা | একটি process-এর fault rate অন্যের আচরণের ওপর নির্ভর করে | অব্যবহৃত frame অন্য process ব্যবহার করতে পারে না |

**NUMA:** বহু-socket system-এ OS process যে CPU-তে চলছে, তার কাছের memory node থেকে frame দেওয়ার চেষ্টা করে।

সংক্ষেপে, page replacement algorithm ভালো হলেও RAM যদি active working set ধরে রাখতে না পারে, তাহলে thrashing হতে পারে।

---

## 55. What are copy-on-write and memory-mapped files?

### How does copy-on-write (COW) make fork() fast?

`fork()`-এ parent-এর পুরো address space copy করলে বড় process-এর জন্য তা খুব ধীর হতো — বিশেষ করে child যদি সাথে সাথে `exec()` করে (তখন copy পুরোটাই অপচয়)। **Copy-on-write:**

1. `fork()`-এর সময় কোনো page copy হয় না; parent ও child **একই physical page share** করে, দুজনের page table-এ সেগুলো **read-only + COW** চিহ্নিত।
2. যতক্ষণ দুজন শুধু পড়ে, share চলতেই থাকে।
3. কেউ একটি page-এ **লিখতে** গেলে protection fault হয় → kernel সেই **একটি page-এর copy** বানায়, লেখকের page table-এ নতুন copy-টি writable করে map করে, তারপর instruction restart করে।

```text
fork() এর পর:    Parent PT ──┐
                              ├──► Page X (read-only, shared)
                 Child PT  ──┘

Child লিখল:      Parent PT ──► Page X  (এখন parent-এর)
                 Child PT  ──► Page X' (নতুন copy, writable)
```

ফলে শুধু যেসব page আসলে পরিবর্তিত হয়, সেগুলোই copy হয়। Code page (read-only) কখনো copy হয় না। নতুন page লাগলে OS **zero-fill-on-demand** page দেয় (আগের data মুছে শূন্য করা, যাতে অন্য process-এর data ফাঁস না হয়)। `vfork()` আরও এক ধাপ এগিয়ে — child parent-এর address space সরাসরি ব্যবহার করে এবং parent ততক্ষণ suspend থাকে, শুধু সাথে সাথে `exec()` করার জন্য।

**Interview example:** Redis-এর background snapshot (`BGSAVE`) `fork()` করে — child পুরনো data disk-এ লেখে, parent নতুন request সামলায়; COW-এর কারণে শুধু পরিবর্তিত page-গুলোর জন্য অতিরিক্ত memory লাগে।

### What is a memory-mapped file (mmap)?

**Memory mapping** একটি file-কে process-এর virtual address space-এর একটি অংশের সাথে যুক্ত করে — তারপর file পড়া/লেখা হয় সাধারণ memory access দিয়ে, `read()`/`write()` system call ছাড়া।

* শুরুতে কিছুই load হয় না; প্রথম access-এ **page fault → file-এর সেই অংশ page cache-এ আসে** → page table-এ map হয় (demand paging-এর মতোই)।
* লেখা প্রথমে memory-তে হয়; OS পরে disk-এ লেখে (বা `msync()` দিয়ে জোর করা যায়)।
* `MAP_SHARED`: একাধিক process একই file map করলে **একই physical page share** করে — একজনের লেখা অন্যজন দেখে। এটাই shared-memory IPC-র একটি উপায়।
* `MAP_PRIVATE`: লেখা হলে copy-on-write — file বদলায় না।

| বিষয় | `read()`/`write()` | `mmap()` |
|---|---|---|
| Data copy | Kernel buffer → user buffer (অতিরিক্ত copy) | Copy নেই — page cache সরাসরি map |
| System call | প্রতি read/write-এ | শুধু map করার সময় |
| Random access | `lseek` + `read` | Pointer arithmetic |
| ঝুঁকি | — | File ছোট হয়ে গেলে access-এ `SIGBUS`; I/O error ধরা কঠিন |

**ব্যবহার:** executable ও shared library (`.so`/`.dll`) load করা, database (LMDB, SQLite-এর mmap mode), বড় file-এ random access। **Memory-mapped I/O** আলাদা জিনিস — সেখানে device-এর register নির্দিষ্ট memory address-এ map থাকে।

---

## 56. What other factors affect virtual-memory performance (page size, prepaging, program structure, OOM)?

### How does page size affect performance?

| ছোট page | বড় page |
|---|---|
| কম internal fragmentation (গড়ে অর্ধেক page নষ্ট) | বেশি internal fragmentation |
| বড় page table | ছোট page table |
| বেশি page fault ও TLB miss | কম page fault, বড় TLB reach |
| শুধু দরকারি অংশ আনা যায় (ভালো resolution) | প্রতি disk I/O-তে বেশি data (I/O efficient) |

সময়ের সাথে page size বাড়ার প্রবণতা আছে; x86-64-এ default 4 KB, সাথে huge page 2 MB ও 1 GB।

### What is prepaging?

Pure demand paging-এ process শুরু বা resume হওয়ার সময় অনেকগুলো page fault একসাথে হয়। **Prepaging** আগে থেকেই দরকারি page-গুলো আনে — যেমন suspend হওয়া process ফিরলে তার পুরো working set, বা sequential file পড়ার সময় **read-ahead**। লাভজনক কিনা: s টি page আগে আনা হলো, তার α ভগ্নাংশ আসলে ব্যবহৃত হলো — s·α টি fault বাঁচানোর লাভ যদি s·(1 − α) টি অপ্রয়োজনীয় page আনার খরচের চেয়ে বেশি হয়, তবেই prepaging সার্থক।

### How does program structure affect page faults?

Page = 128 word, `int data[128][128]` (প্রতিটি row ঠিক একটি page, row-major memory layout), process-এর frame 128-এর কম:

```c
// কলাম ধরে — প্রতিটি access ভিন্ন row = ভিন্ন page
for (j = 0; j < 128; j++)
    for (i = 0; i < 128; i++)
        data[i][j] = 0;          // 128 × 128 = 16,384 page fault

// সারি ধরে — একটি page শেষ করে পরেরটায়
for (i = 0; i < 128; i++)
    for (j = 0; j < 128; j++)
        data[i][j] = 0;          // মাত্র 128 page fault
```

**শিক্ষা:** data যেভাবে memory-তে সাজানো, সেভাবে traverse করলে locality ভালো থাকে — page fault, TLB miss ও cache miss সবই কমে। C-এ 2D array row-major; Java-তে 2D array আসলে array-of-arrays (প্রতিটি row আলাদা object, পাশাপাশি থাকা নিশ্চিত নয়), তবে একটি row-এর ভেতরের element পাশাপাশি থাকে — তাই দুই ভাষাতেই বাইরের loop row-এর ওপর হওয়া উচিত।

### What is page locking (I/O interlock)?

কোনো page-এ I/O (বিশেষত **DMA**) চলাকালীন সেই page replace হলে device ভুল frame-এ data লিখবে। তাই এমন page-এ একটি **lock bit** দিয়ে তাকে **pin** করা হয় — replacement algorithm locked page বাছবে না। Kernel-এর নিজের অনেক page, এবং real-time process-এর page (Linux `mlock()`)-ও এভাবে locked থাকে।

### What is the Linux OOM killer?

Linux সাধারণত **memory overcommit** করে — `malloc()` virtual memory দেয়, physical memory দেয় প্রথম ব্যবহারে। সবাই একসাথে আসলে ব্যবহার শুরু করলে RAM ও swap দুটোই শেষ হতে পারে। তখন **OOM (Out-Of-Memory) killer** একটি process বেছে `SIGKILL` পাঠায়:

* প্রতিটি process-এর একটি `oom_score` থাকে — মূলত সে কতটা memory ব্যবহার করছে; `oom_score_adj` (−1000 থেকে 1000) দিয়ে প্রভাবিত করা যায় (−1000 = কখনো মারবে না)।
* Container-এ memory limit (cgroup) পার হলে শুধু সেই cgroup-এর ভেতরেই OOM kill হয়।

**Interview point:** Kubernetes/Docker-এ container **exit code 137** দেখলে বুঝতে হবে 128 + 9 = `SIGKILL` — প্রায়ই **OOMKilled**। সমাধান: memory limit বাড়ানো, leak খোঁজা, বা JVM-এর heap limit (`-Xmx`) container limit-এর চেয়ে কম রাখা।
