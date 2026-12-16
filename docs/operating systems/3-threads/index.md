---
sidebar_position: 3
title: 'Threads'
---



## 15. What is a thread, and how does it differ from a process?

```mermaid
flowchart TB
    P[One process] --> Shared[Shared code, data, heap, files]
    P --> T1[Thread 1: stack and registers]
    P --> T2[Thread 2: stack and registers]
    P --> T3[Thread 3: stack and registers]
```

**Thread** হলো **CPU utilization-এর মৌলিক একক (basic unit of CPU utilization)** — একটি process-এর ভেতরের একটি স্বাধীন execution flow। প্রতিটি thread-এর নিজস্ব **thread ID, program counter, register set ও stack** থাকে; একই process-এর অন্য thread-দের সাথে সে **code, data ও OS resource** (open file, signal) share করে।
একটি process-এ **একটি বা একাধিক thread** থাকতে পারে। প্রতিটি thread-এর **নিজস্ব execution flow** থাকে, তবে তারা একই process-এর **code, data, heap, open files** ইত্যাদি resource share করে।

Thread-কে অনেক সময় **lightweight process** বলা হয়, কারণ এটি process-এর মতো execution করে, কিন্তু সাধারণত **নিজস্ব আলাদা address space তৈরি করে না**। বরং একই process-এর resources share করে।
এই কারণে thread তৈরি ও একই process-এর threadগুলোর মধ্যে context switch করা process-এর তুলনায় সাধারণত **কম খরচসাপেক্ষ**।


**Single-threaded vs Multi-threaded Process**

```text
Single-threaded Process:        Multi-threaded Process:
┌───────────────────┐          ┌───────────────────────────┐
│     Process       │          │         Process           │
│  ┌─────────────┐  │          │  ┌───────┐ ┌───────┐      │
│  │   Thread    │  │          │  │Thread │ │Thread │ ...  │
│  │  (single)   │  │          │  │  T1   │ │  T2   │      │
│  └─────────────┘  │          │  └───────┘ └───────┘      │
│                   │          │                           │
│  Code, Data,      │          │  Code, Data, Files, Heap  │
│  Files, Heap      │          │  (সব thread share করে)   │
└───────────────────┘          └───────────────────────────┘
```


**Thread এবং Process-এর পার্থক্য**

| বিষয়              | Process                                                             | Thread                                                                     |
| ------------------ | ------------------------------------------------------------------- | -------------------------------------------------------------------------- |
| **সংজ্ঞা**         | একটি চলমান program-এর instance                                      | Process-এর ভেতরে execution unit                                            |
| **Memory**         | নিজস্ব virtual address space থাকে; explicit shared mapping থাকতে পারে | একই process-এর virtual address space share করে                           |
| **তৈরির খরচ**      | বেশি                                                                | কম                                                                         |
| **Communication**  | IPC লাগে (pipe, socket, message queue ইত্যাদি)                      | Shared memory-এর মাধ্যমে সহজে data share করা যায়                          |
| **Isolation**      | এক process অন্য process থেকে আলাদা                                  | একই process-এর thread গুলো একে অপরকে প্রভাবিত করতে পারে                    |
| **Context switch** | তুলনামূলক ধীর ও ব্যয়বহুল                                           | তুলনামূলক দ্রুত                                                            |
| **Crash effect**   | একটি process crash করলে সাধারণত অন্য process সরাসরি প্রভাবিত হয় না | একটি thread-এ গুরুতর error হলে পুরো process প্রভাবিত বা terminate হতে পারে |


### What resources are shared between threads of the same process, and what is private to each thread?

Thread বোঝার জন্য এটি সবচেয়ে গুরুত্বপূর্ণ অংশ।


**Shared — একই process-এর সব thread share করে**

একই process-এর ভেতরে থাকা সব thread নিচের resource গুলো share করে:

* **Code / Text segment**
* **Data segment** (global/static variables)
* **Heap** (dynamic memory)
* **Open files / file descriptors**
* **Process address space**
* **Signal disposition/handlers ও process-level attributes** সাধারণত process-wide হিসেবে shared থাকে; তবে signal mask ও কিছু pending-signal state per-thread হতে পারে

```text
┌─────────────────────────────────────────┐
│            Process Memory               │
│                                         │
│  ┌───────────────────────────────────┐  │
│  │         Code Segment              │  │  ← একই code সবাই ব্যবহার করে
│  └───────────────────────────────────┘  │
│  ┌───────────────────────────────────┐  │
│  │         Data Segment              │  │  ← Global / static data shared
│  └───────────────────────────────────┘  │
│  ┌───────────────────────────────────┐  │
│  │         Heap                      │  │  ← Dynamic memory shared
│  │   (malloc / new এর memory)        │  │
│  └───────────────────────────────────┘  │
│  ┌───────────────────────────────────┐  │
│  │     Open File Descriptors         │  │  ← একই files access করতে পারে
│  └───────────────────────────────────┘  │
└─────────────────────────────────────────┘
```


**Private — প্রতিটি thread-এর নিজস্ব**

প্রতিটি thread-এর কিছু নিজস্ব execution-related state থাকে:

* **Thread ID**
* **Program Counter (PC)**
* **CPU Registers**
* **Stack**
* **Local variables / function call information**
* **Thread-local storage (TLS)** এবং কিছু per-thread signal/scheduling state

> প্রতিটি thread-এর stack আলাদা হলেও সেটি একই process address space-এর অংশ। তাই stack/local data automatically memory-isolated নয়—valid pointer পেলে অন্য thread সেটি access করতে পারে।

```text
┌──────────────┐  ┌──────────────┐  ┌──────────────┐
│   Thread 1   │  │   Thread 2   │  │   Thread 3   │
│              │  │              │  │              │
│ ┌──────────┐ │  │ ┌──────────┐ │  │ ┌──────────┐ │
│ │  Stack   │ │  │ │  Stack   │ │  │ │  Stack   │ │
│ │ (local   │ │  │ │ (local   │ │  │ │ (local   │ │
│ │ vars,    │ │  │ │ vars,    │ │  │ │ vars,    │ │
│ │ calls)   │ │  │ │ calls)   │ │  │ │ calls)   │ │
│ └──────────┘ │  │ └──────────┘ │  │ └──────────┘ │
│ ┌──────────┐ │  │ ┌──────────┐ │  │ ┌──────────┐ │
│ │Program   │ │  │ │Program   │ │  │ │Program   │ │
│ │Counter   │ │  │ │Counter   │ │  │ │Counter   │ │
│ └──────────┘ │  │ └──────────┘ │  │ └──────────┘ │
│ ┌──────────┐ │  │ ┌──────────┐ │  │ ┌──────────┐ │
│ │ CPU      │ │  │ │ CPU      │ │  │ │ CPU      │ │
│ │Registers │ │  │ │Registers │ │  │ │Registers │ │
│ └──────────┘ │  │ └──────────┘ │  │ └──────────┘ │
│ ┌──────────┐ │  │ ┌──────────┐ │  │ ┌──────────┐ │
│ │Thread ID │ │  │ │Thread ID │ │  │ │Thread ID │ │
│ └──────────┘ │  │ └──────────┘ │  │ └──────────┘ │
└──────────────┘  └──────────────┘  └──────────────┘
```


> **আরও যা process-wide (সব thread-এর shared):** PID, current working directory, user/group ID (credentials), signal handler, resource limit। প্রতিটি thread-এর নিজস্ব শুধু: thread ID, PC, register, stack (ও stack pointer), errno, signal mask, thread-local storage, scheduling priority।
>
> **Classic web server উদাহরণ:** একটি listener thread connection গ্রহণ করে, প্রতিটি request-এর জন্য নতুন process `fork()` না করে **একটি thread** তৈরি (বা thread pool থেকে নেয়) করে — process তৈরির চেয়ে অনেক সস্তা, আর সব thread একই cache/data share করতে পারে। Kernel নিজেও multithreaded — Linux-এ `kthreadd` ও অনেক kernel thread (`ps -ef`-এ `[kworker]` ইত্যাদি) background কাজ করে।

### Why is creating a thread generally cheaper than creating a process?

Thread process-এর তুলনায় সস্তা হওয়ার মূল কারণ হলো — **thread-এর জন্য পুরো নতুন execution environment তৈরি করতে হয় না**।

**আলাদা address space তৈরি করতে হয় না**

নতুন **process** তৈরি করলে OS-কে সাধারণত একটি **নতুন address space**, **process metadata**, **page table**, **memory management structure** ইত্যাদি সামলাতে হয়।

কিন্তু নতুন **thread** তৈরি করলে সাধারণত:

* একই process-এর **code**
* **data**
* **heap**
* **open files**

এগুলো নতুন করে তৈরি করতে হয় না।
শুধু নতুন thread-এর জন্য মূলত **stack** এবং **thread control information** তৈরি করতে হয়।

```text
নতুন Process তৈরিতে:              নতুন Thread তৈরিতে:
┌──────────────────────┐          ┌──────────────────────┐
│ নতুন address space   │          │ address space shared │
│ নতুন page table      │          │ code/data shared     │
│ নতুন process info    │          │ heap shared          │
│ নতুন stack           │          │ নতুন stack           │
│ নতুন PCB             │          │ নতুন TCB             │
└──────────────────────┘          └──────────────────────┘
```


**Memory overhead কম**

Process-এর জন্য পুরো নতুন memory space management দরকার হতে পারে।
Thread-এর ক্ষেত্রে আলাদা পুরো memory space লাগে না, কারণ thread একই process-এর resources share করে।

তাই:

* memory allocation overhead কম
* memory management overhead কম
* resource duplication কম

**Context switch তুলনামূলক দ্রুত**

**Process context switch**-এ OS-কে সাধারণত:

* CPU registers save/restore করতে হয়
* process state বদলাতে হয়
* memory management context change করতে হয়
* address space switch করতে হয়

কিন্তু **একই process-এর দুই thread-এর মধ্যে context switch** হলে address space একই থাকে।
তাই ভিন্ন process-এর thread-এ switch করার তুলনায় **memory-management overhead কম হতে পারে**, ফলে একই process-এর thread switch সাধারণত দ্রুত হয়। এটি absolute guarantee নয়; actual cost OS, architecture ও cache state-এর ওপর নির্ভর করে।

```text
Process Context Switch:           Thread Context Switch:
┌────────────────────────┐       ┌────────────────────────┐
│ Registers save         │       │ Registers save         │
│ Address space switch   │       │ Same address space     │
│ Memory context change  │       │ কম overhead            │
│ Registers restore      │       │ Registers restore      │
└────────────────────────┘       └────────────────────────┘
```


**Communication সহজ ও দ্রুত**

দুটি **process** যদি একে অপরের সাথে data exchange করতে চায়, তাহলে সাধারণত **IPC (Inter-Process Communication)** ব্যবহার করতে হয়, যেমন:

* pipe
* socket
* shared memory
* message queue

এগুলো তুলনামূলক complex হতে পারে।

কিন্তু একই process-এর **thread** গুলো যেহেতু একই memory share করে, তাই data আদান-প্রদান অনেক সহজ হয়।
যেমন একটি global variable, shared buffer, shared object ইত্যাদি ব্যবহার করে thread গুলো communicate করতে পারে।

```text
Process-এ Communication (IPC):    Thread-এ Communication:

Process A      Process B          Thread 1    Thread 2
   │               │                  │           │
   │──Pipe/──────►│                  │◄─ Shared ─►│
   │  Socket/     │                  │   Memory   │
   │  Queue       │                  │            │
   (more complex)                    (faster, simpler)
```

> তবে shared memory ব্যবহারের সময় **synchronization** না করলে **race condition** হতে পারে।


ধরুন একটি **web server process** আছে। সেখানে একাধিক thread থাকতে পারে:

* **Thread 1** → নতুন client request accept করছে
* **Thread 2** → database query handle করছে
* **Thread 3** → log লিখছে
* **Thread 4** → background task করছে

এভাবে একই process-এর ভেতরে একাধিক thread একসাথে কাজ করলে application আরও responsive এবং efficient হতে পারে।

আরও একটি উদাহরণ:
একটি application-এর মধ্যে:

* একটি thread UI handle করছে
* আরেকটি thread network request handle করছে
* আরেকটি thread file download করছে

ফলে UI freeze না হয়ে application responsive থাকতে পারে।


> **একই process-এর thread switch কেন সস্তা — মূল কারণ:** address space বদলায় না, তাই **page table switch হয় না, TLB flush লাগে না**, আর CPU cache-এ shared data গরম থাকে। Process switch-এ এগুলোর সবই লাগতে পারে। (Textbook-এর পুরনো measurement: Solaris-এ process তৈরি thread তৈরির চেয়ে প্রায় 30 গুণ ধীর, process context switch প্রায় 5 গুণ ধীর।)

### Thread-এর সুবিধা

**Responsiveness**: একটি thread block হলেও অন্য thread কাজ চালিয়ে যেতে পারে — **যদি OS/kernel সেই thread-গুলোকে আলাদা scheduling entity হিসেবে handle করতে পারে**।
যেমন UI thread আলাদা থাকলে background download চলার সময়ও application responsive থাকতে পারে।

**Resource sharing**: একই process-এর thread গুলো shared memory ব্যবহার করে সহজে data share করতে পারে।

**Economy**: Thread তৈরি, terminate করা এবং context switch করা process-এর তুলনায় কম খরচসাপেক্ষ।

**Scalability / Parallelism**: Multi-core CPU থাকলে একাধিক thread সত্যিকারের parallel execution পেতে পারে — **যদি underlying threading model ও OS support তা allow করে**।


### Thread-এর সমস্যা

**Race Condition**: দুটি বা তার বেশি thread একই shared data একসাথে modify করলে unexpected result হতে পারে।

**Deadlock**: একাধিক thread যদি একে অপরের resource release-এর জন্য অপেক্ষা করতে থাকে, তাহলে তারা আটকে যেতে পারে।

**Synchronization Complexity**: Shared data safe রাখার জন্য mutex, semaphore, lock ইত্যাদি ব্যবহার করতে হয়। এগুলো ভুলভাবে ব্যবহার করলে bug হতে পারে।

**Debugging কঠিন**: Concurrent program-এ bug reproduce করা কঠিন হতে পারে, কারণ timing-এর উপর behavior বদলে যেতে পারে।

**একটি thread-এর গুরুতর error পুরো process-কে প্রভাবিত করতে পারে**: যেহেতু thread গুলো একই process-এর memory space share করে, তাই memory corruption বা segmentation fault-এর মতো error পুরো process-কে ক্ষতিগ্রস্ত করতে পারে।


## 16. What is the difference between user-level threads and kernel-level threads?

```mermaid
flowchart TB
    subgraph UserLevel
        U1[User thread] --> L[User thread library]
        U2[User thread] --> L
        L --> K1[Kernel thread]
    end
    subgraph KernelLevel
        A[User thread] --> KA[Kernel thread A]
        B[User thread] --> KB[Kernel thread B]
    end
```

**মূল প্রশ্ন: OS কি thread-এর অস্তিত্ব জানে?**

User-level threads এবং kernel-level threads-এর পার্থক্যের মূল ভিত্তি হলো:

> **OS kernel কি প্রতিটি thread-এর অস্তিত্ব জানে, নাকি জানে না?**

```text
User-level Thread (ULT):          Kernel-level Thread (KLT):

  User Space                         User Space
┌─────────────────┐               ┌─────────────────┐
│  Thread Library │               │   Application   │
│  T1  T2  T3     │               │   T1  T2  T3    │
│ (OS জানে না)   │               │                 │
└────────┬────────┘               └──┬───┬───┬──────┘
         │ (একটি scheduling entity)   │   │   │
─────────┼───────────────────────  ───┼───┼───┼────────
 Kernel  │                     Kernel │   │   │
┌────────┴────────┐               ┌──┴───┴───┴──────┐
│   Process P     │               │   KT1 KT2 KT3   │
│ Kernel-এর কাছে │               │ OS সবাইকে জানে  │
│ একটাই entity   │               │                 │
└─────────────────┘               └─────────────────┘
```


**User-Level Threads (ULT)**

**User-level thread** হলো এমন thread যাকে **user space-এর thread library** manage করে।
Pure many-to-one ULT model-এ thread তৈরি, user-thread scheduling, resume এবং user-thread context switch মূলত **user space-এ** হয়। Many-to-many runtime-এ underlying kernel thread management বা blocking operation-এর জন্য kernel interaction লাগতে পারে।

Kernel সাধারণত জানে না যে ওই process-এর মধ্যে একাধিক user thread আছে।
Many-to-one model-এ kernel-এর কাছে পুরো process-টি **একটি single schedulable entity** হিসেবে দেখা যায়। তবে বাস্তবে ULT/KLT behavior mapping model-এর ওপর নির্ভর করে, যা পরের section-এ এসেছে।



**ULT কীভাবে কাজ করে**

```text
User Space:
┌────────────────────────────────────────────┐
│           Thread Library                   │
│                                            │
│  ┌────────┐  ┌────────┐  ┌────────┐        │
│  │Thread 1│  │Thread 2│  │Thread 3│        │
│  │(Ready) │  │(Run)   │  │(Wait)  │        │
│  └────────┘  └────────┘  └────────┘        │
│                                            │
│  Library নিজেই scheduling করে             │
│  Library নিজেই context switch করে         │
└──────────────────┬─────────────────────────┘
                   │
═══════════════════╪════════════════════════════
Kernel Space:      │
              ┌────┴───────┐
              │ Process P  │
              │ Kernel-এর   │
              │ কাছে একটাই │
              │ entity     │
              └────────────┘
```

ULT-এ সাধারণত:

* thread library ready queue maintain করে
* কোন thread run করবে তা library ঠিক করে
* context switch library code-এর মাধ্যমেই হয়
* kernel শুধু পুরো process-টিকে schedule করে



**Kernel-Level Threads (KLT)**

**Kernel-level thread** হলো এমন thread যাকে **OS kernel সরাসরি manage করে**।
প্রতিটি thread OS-এর কাছে আলাদা scheduling entity হিসেবে পরিচিত থাকে। Kernel সরাসরি প্রতিটি thread-কে CPU দিতে পারে।


```text
User Space:
┌────────────────────────────────────────────┐
│  ┌────────┐  ┌────────┐  ┌────────┐        │
│  │Thread 1│  │Thread 2│  │Thread 3│        │
│  └───┬────┘  └───┬────┘  └───┬────┘        │
└──────┼───────────┼───────────┼─────────────┘
       │ system    │ system    │ system
       │ call      │ call      │ call
═══════╪═══════════╪═══════════╪════════════
Kernel:│           │           │
  ┌────┴──┐   ┌────┴──┐   ┌───┴───┐
  │  KT1  │   │  KT2  │   │  KT3  │
  └───────┘   └───────┘   └───────┘

Kernel প্রতিটি thread আলাদাভাবে schedule করে
```


**ULT বনাম KLT — মূল পার্থক্য**

| বিষয়                        | ULT                                       | KLT                                               |
| ---------------------------- | ----------------------------------------- | ------------------------------------------------- |
| **OS thread সম্পর্কে জানে?** | সাধারণত না                                | হ্যাঁ                                             |
| **কে manage করে?**           | User-space thread library                 | Kernel                                            |
| **Scheduling কে করে?**       | Library                                   | Kernel                                            |
| **Context switch**           | দ্রুত হতে পারে                            | তুলনামূলক ব্যয়বহুল                               |
| **Thread block হলে**         | অনেক ক্ষেত্রে পুরো process block হতে পারে | শুধু ঐ thread block হয়                           |
| **Multi-core parallelism**   | Pure ULT (many-to-one)-এ **নেই** — একটি kernel entity, তাই এক সময়ে এক core | সম্ভব                                             |
| **Kernel features**          | সরাসরি সব সুবিধা পায় না                  | Kernel scheduling, priority, signals ইত্যাদি পায় |


### What are the advantages and disadvantages of each?

**ULT-এর সুবিধা**

#### i. Thread তৈরি ও switch দ্রুত

ULT context switch user space-এ হওয়ায় system call ছাড়াই হতে পারে।

```text
ULT context switch:
Library function call
→ registers save
→ next thread নির্বাচন
→ registers restore

(অনেক ক্ষেত্রে kernel involvement লাগে না)
```

#### ii. Portable

Thread library অনেক OS-এ চলতে পারে। তাই implementation তুলনামূলক portable হতে পারে।

#### iii. Custom scheduling সম্ভব

Application নিজেই তার দরকারমতো scheduling policy ব্যবহার করতে পারে।

#### iv. Kernel resource কম লাগে

যদি kernel প্রতিটি user thread-এর জন্য আলাদা kernel structure না রাখে, তাহলে অনেক ULT তৈরি করা তুলনামূলক সস্তা হতে পারে।


**ULT-এর অসুবিধা**

#### i. একটি blocking operation পুরো process-কে আটকে দিতে পারে

যদি threading model many-to-one ধরনের হয় এবং একটি thread blocking system call করে, তাহলে **পুরো process-টিই block হয়ে যায়** — অন্য thread ready থাকলেও চলতে পারে না।

```text
T1 block (I/O wait):
┌─────────────────────────────┐
│  T1 (blocked - file read)   │
│  T2 (ready - কিন্তু আটকা)   │
│  T3 (ready - কিন্তু আটকা)   │
└─────────────────────────────┘
```

#### ii. True parallelism সীমিত হতে পারে

যদি kernel একটিমাত্র scheduling entity দেখে (pure user-level/many-to-one), তাহলে thread-গুলো **কখনোই parallel-এ চলতে পারে না** — এক সময়ে শুধু একটি thread kernel-এ ঢুকতে পারে, তাই multi-core থাকলেও একটি core-ই ব্যবহার হয়।

#### iii. Kernel scheduling সুবিধা সরাসরি পাওয়া যায় না

Kernel প্রতিটি thread-কে আলাদা entity হিসেবে না দেখলে per-thread priority বা kernel-level scheduling সুবিধা সীমিত হয়।


**KLT-এর সুবিধা ও অসুবিধা**

**সুবিধা**

#### i. True parallelism সম্ভব

Kernel প্রতিটি thread-কে আলাদা entity হিসেবে দেখে, তাই multi-core CPU-তে একাধিক thread একসাথে চলতে পারে।

```text
Multi-core CPU:
Core 1 → KT1
Core 2 → KT2
Core 3 → KT3
```

#### ii. একটি thread block হলেও অন্যরা চলতে পারে

একটি kernel thread blocked হলেও kernel অন্য ready thread-কে schedule করতে পারে।

```text
T1 block (I/O wait):
┌──────────────────────────────────┐
│  KT1 (blocked)                   │
│  KT2 (running) ✓                 │
│  KT3 (running) ✓                 │
└──────────────────────────────────┘
```

#### iii. Kernel-এর scheduling সুবিধা পাওয়া যায়

Priority scheduling, CPU accounting, signals, real-time support ইত্যাদি সুবিধা thread-level-এ পাওয়া যায়।


**অসুবিধা**

#### i. Thread তৈরি ও switch ব্যয়বহুল

কারণ kernel-কে প্রতিটি thread-এর জন্য metadata maintain করতে হয় এবং অনেক ক্ষেত্রে system call involve হয়।

```text
Possible KLT context switch:
Interrupt / system call / scheduling event
→ kernel scheduler decision
→ current thread state save
→ next thread state restore
→ selected thread resume
```

Kernel-level thread switch-এ kernel scheduler involvement লাগে। তবে প্রতিবার আলাদা করে `user mode → kernel mode` transition হবেই—এমন নয়; CPU আগে থেকেই kernel mode-এ থাকতে পারে।

#### ii. Kernel resource বেশি লাগে

প্রতিটি kernel thread-এর জন্য kernel data structure, scheduling info, stack ইত্যাদি maintain করতে হতে পারে।

#### iii. খুব বেশি thread তৈরি করলে overhead বাড়ে

প্রতিটি thread kernel-এর কাছে visible হওয়ায় scale বাড়লে overhead-ও বাড়তে পারে।




**ULT ও KLT — আরও গুরুত্বপূর্ণ point:**

| বিষয় | User-level thread (ULT) | Kernel-level thread (KLT) |
|---|---|---|
| OS-এর thread support লাগে? | **না** — thread-support ছাড়া OS-এও library দিয়ে চলে, kernel বদলাতে হয় না | হ্যাঁ |
| Process-এর ভেতরে preemption | **সাধারণত নেই** — kernel library-কে timer interrupt দেয় না, তাই একটি thread নিজে `yield` না করলে বাকিরা চলতে পারে না (library চাইলে `SIGALRM`/`SIGVTALRM` timer signal দিয়ে কৃত্রিম preemption করতে পারে, তবে তা অদক্ষ) | আছে — kernel প্রতিটি thread আলাদাভাবে preempt করে |
| একটি thread-এর **page fault** | **পুরো process block** (kernel একটিই entity দেখে) | শুধু সেই thread block; অন্য thread চলে |
| Blocking system call | পুরো process block | শুধু সেই thread block |
| উদাহরণ | GNU Portable Threads, পুরনো Java "Green threads" | Linux (NPTL pthreads), Windows, macOS, Solaris-এর thread |

**ULT-এর blocking সমস্যার workaround:** (1) **jacketing** — blocking call-এর আগে library দেখে নেয় call block করবে কিনা (non-blocking wrapper, যেমন `select()`), করলে অন্য thread চালায়; (2) **scheduler activations** — kernel blocking হওয়ার আগে library-কে **upcall** দিয়ে জানায়, library তখন অন্য thread-কে নতুন kernel entity (LWP)-তে চালায়।

**Thread library** (Pthreads, Windows threads, Java threads) user-level বা kernel-level — দুইভাবেই implement করা যায়। Pthreads একটি **specification** (API), implementation নয় — Linux-এ এটি kernel thread দিয়ে (one-to-one) implement করা।

## 17. What are the multithreading models, and how do they differ?

```mermaid
flowchart LR
    U[User threads] --> O[Many-to-one: one kernel thread]
    U --> One[One-to-one: one kernel thread per user thread]
    U --> M[Many-to-many: multiplex over kernel threads]
```

User-level threads (ULT) এবং kernel-level threads (KLT)-এর মধ্যে **mapping** কীভাবে হবে, সেটাই **multithreading model** নির্ধারণ করে।

মূল প্রশ্ন:

> **কতগুলো user thread (ULT) কতগুলো kernel thread (KLT)-এর সাথে map হবে?**

এর ভিত্তিতে তিনটি classical model দেখা যায়:

* **Many-to-One**
* **One-to-One**
* **Many-to-Many**


**Many-to-One Model**


```text
        User Space
┌──────────────────────────────────────┐
│         Thread Library               │
│                                      │
│   T1      T2      T3      T4      T5 │
│   │       │       │       │       │  │
│   └───────┴───────┴───────┴───────┘  │
│                   │                  │
│           (সব ULT map হয়            │
│            একটিমাত্র KLT-এ)          │
└───────────────────┼──────────────────┘
                    │
════════════════════╪═════════════════════
        Kernel Space│
               ┌────┴────┐
               │   KT1   │
               └────┬────┘
                    │
                   CPU
```


**কীভাবে কাজ করে**

সমস্ত user thread একটিমাত্র kernel thread-এর উপর map হয়। Thread library সম্পূর্ণ user space-এ thread management করে। Kernel শুধু একটি single schedulable entity দেখে।

```text
Execution Timeline:

Time →  1    2    3    4    5    6    7    8
        ─────────────────────────────────────
CPU:   [T1] [T1] [T2] [T3] [T3] [T2] [T4] [T5]

Library নিজেই একের পর এক thread চালায়
```


**সমস্যা — Blocking**

যদি T1 I/O-র জন্য blocking system call করে, তাহলে underlying একমাত্র kernel thread-ও **block হয়ে যায়** — ফলে অন্য ULT-গুলো ready থাকলেও তারা চলতে পারে না।

```text
T1 যদি I/O-র জন্য block হয়:

User Space:  T1(block)  T2(ready)  T3(ready)
                │
                ▼
Kernel:         KT1 → BLOCKED

ফলে T2, T3-ও অপেক্ষা করবে
```


**সুবিধা ও অসুবিধা**

| ✅ সুবিধা                | ❌ অসুবিধা                                       |
| ----------------------- | ----------------------------------------------- |
| Thread switch দ্রুত     | একটি blocking call পুরো progress আটকে দিতে পারে |
| Thread তৈরি সস্তা       | Multi-core parallelism পাওয়া যায় না           |
| Portable                | Kernel-level scheduling সুবিধা সীমিত            |
| Custom scheduling সম্ভব | True parallelism নেই                            |


**One-to-One Model**



```text
        User Space
┌──────────────────────────────────────┐
│                                      │
│   T1      T2      T3      T4         │
│   │       │       │       │          │
└───┼───────┼───────┼───────┼──────────┘
    │       │       │       │
════╪═══════╪═══════╪═══════╪══════════
    │       │       │       │
Kernel:
   KT1     KT2     KT3     KT4
    │       │       │       │
    ▼       ▼       ▼       ▼
  Core1   Core2   Core3   Core4
```

> Diagram-এ সরলতার জন্য প্রতিটি kernel thread-কে একটি core-এর নিচে দেখানো হয়েছে। বাস্তবে kernel যেকোনো kernel thread-কে যেকোনো free core-এ schedule করে; core-এর চেয়ে বেশি kernel thread থাকলে তারা time-share করে।


**কীভাবে কাজ করে**

প্রতিটি user thread-এর জন্য একটি corresponding kernel thread থাকে। Kernel প্রতিটি thread-কে আলাদাভাবে schedule করতে পারে।


**Blocking situation**

T1 block হলেও T2, T3, T4 চলতে পারে — কারণ প্রতিটির জন্য আলাদা kernel thread আছে।

```text
T1 যদি block হয়:

User Threads:  T1(block)  T2(ready)  T3(ready)
Kernel:        KT1        KT2        KT3
              blocked    running    running
```


**সুবিধা ও অসুবিধা**

| ✅ সুবিধা                             | ❌ অসুবিধা                                 |
| ------------------------------------ | ----------------------------------------- |
| True parallelism সম্ভব               | Thread তৈরি ব্যয়বহুল                     |
| একটি thread block হলে অন্যরা চলে     | Kernel resource বেশি লাগে                 |
| Kernel scheduling সুবিধা পাওয়া যায় | Context switch তুলনামূলক costly           |
| Modern OS-এ practical                | Thread সংখ্যা খুব বেশি হলে overhead বাড়ে |

**আধুনিক Linux, Windows, macOS** মূলত one-to-one ধরনের kernel-managed threading model ব্যবহার করে।


**Many-to-Many Model**


```text
        User Space
┌──────────────────────────────────────────┐
│                                          │
│  T1   T2   T3   T4   T5   T6   T7   T8   │
│  │    │    │    │    │    │    │    │    │
└──┼────┼────┼────┼────┼────┼────┼────┼────┘
   └────┴──┬─┴────┴────┴─┬──┴────┴────┘
           │ flexible mapping │
═══════════╪══════════════════╪════════════
Kernel:   KT1    KT2         KT3
           │      │           │
         Core1  Core2       Core3
```

> Diagram-এ সরলতার জন্য প্রতিটি kernel thread-কে একটি core-এর নিচে দেখানো হয়েছে। বাস্তবে kernel যেকোনো kernel thread-কে যেকোনো free core-এ schedule করে; core-এর চেয়ে বেশি kernel thread থাকলে তারা time-share করে।


**কীভাবে কাজ করে**

এখানে অনেকগুলো ULT অনেকগুলো KLT-এর সাথে map হয়।
অর্থাৎ user thread সংখ্যা kernel thread সংখ্যার চেয়ে বেশি হতে পারে, আর user-level runtime/library একটি kernel thread pool-এর উপর user threadগুলো multiplex করে। Runtime প্রয়োজন হলে OS-এর কাছে আরও kernel thread চাইতে পারে।

এই model-এর উদ্দেশ্য হলো:

* ULT-এর flexibility রাখা
* আবার KLT-এর parallelism-ও পাওয়া


**সুবিধা ও অসুবিধা**

| ✅ সুবিধা                          | ❌ অসুবিধা                     |
| --------------------------------- | ----------------------------- |
| True parallelism সম্ভব            | Implementation জটিল           |
| একটি block হলে অন্যরা চলতে পারে   | Debugging কঠিন                |
| ULT-এর flexibility + KLT-এর power | OS support সবসময় নেই         |
| Resource usage optimize করা যায়  | Runtime mapping logic complex |


**তিনটি Model-এর পাশাপাশি তুলনা**

| Feature                       | Many-to-One                          | One-to-One             | Many-to-Many       |
| ----------------------------- | ------------------------------------ | ---------------------- | ------------------ |
| **ULT : KLT mapping**         | অনেক : 1                             | 1 : 1                  | অনেক : অনেক        |
| **True parallelism**          | ❌                                    | ✅                      | ✅                  |
| **একটি thread block হলে**     | অনেক ক্ষেত্রে সবাই আটকে যায়         | শুধু ঐ thread block    | অন্যরা চলতে পারে   |
| **Thread creation cost**      | কম                                   | বেশি                   | মাঝারি             |
| **Implementation complexity** | কম                                   | কম/মাঝারি              | বেশি               |
| **Kernel visibility**         | Kernel সাধারণত একটিমাত্র entity দেখে | প্রতিটি thread visible | একাধিক KLT visible |
| **Modern usage**              | বিরল (পুরনো Green threads)           | খুবই common (Linux, Windows, macOS) | Kernel level-এ বিরল; কিন্তু language runtime-এ জনপ্রিয় — Go goroutine, Java 21 virtual thread, Erlang process |


**ULT, KLT এবং Multithreading Model-এর সম্পর্ক**

এখন পুরো picture-টা একসাথে দেখি।

* **ULT** মানে thread management user space-এ হচ্ছে
* **KLT** মানে kernel প্রতিটি thread-কে জানে ও manage করছে
* **Multithreading model** বলে **ULT আর KLT-এর mapping কেমন হবে**

> **Modern note:** Linux, Windows এবং macOS-এর mainstream application threads সাধারণত one-to-one kernel-managed threading model ব্যবহার করে। Many-to-many model historically গুরুত্বপূর্ণ, কিন্তু today সাধারণ application development-এ তুলনামূলক কম দেখা যায়।






**Model-গুলোর আরও detail:**

* **Many-to-one-এর উদাহরণ:** Solaris Green Threads, GNU Portable Threads। আজ প্রায় অপ্রচলিত, কারণ multi-core-এর সুবিধা নিতে পারে না।
* **One-to-one-এর মূল দুর্বলতা:** প্রতিটি user thread-এর জন্য একটি kernel thread তৈরি করতে হয় (kernel memory, kernel scheduling খরচ) — তাই অনেক system মোট thread সংখ্যা সীমিত রাখে। Linux-এ দেখা: `cat /proc/sys/kernel/threads-max`।
* **Many-to-many:** n টি user thread-কে **সমান বা কম** (m ≤ n) kernel thread-এ multiplex করে; kernel thread-এর সংখ্যা application বা machine (core সংখ্যা) অনুযায়ী হয়। উদাহরণ: Solaris 9-এর আগে, Windows ThreadFiber package।
* **Two-level model:** many-to-many-এর একটি রূপ, যেখানে চাইলে একটি নির্দিষ্ট user thread-কে **একটি kernel thread-এ স্থায়ীভাবে bind** করা যায় (যেমন real-time thread-এর জন্য)। উদাহরণ: IRIX, HP-UX, Tru64 UNIX।
* **LWP (Lightweight Process):** many-to-many ও two-level model-এ user thread library ও kernel thread-এর মাঝে একটি virtual processor — library user thread-কে LWP-তে schedule করে, kernel LWP-র নিচের kernel thread-কে CPU-তে।

**আধুনিক M:N — interview-এ খুব জিজ্ঞেস করে:**

| Runtime | কীভাবে | সুবিধা |
|---|---|---|
| **Go goroutine** | লক্ষ লক্ষ goroutine OS thread-এর ওপর multiplex; একসাথে সর্বোচ্চ `GOMAXPROCS` (default = CPU সংখ্যা) টি thread Go code চালায় (system call-এ block হওয়া goroutine-এর জন্য বাড়তি OS thread তৈরি হতে পারে); goroutine-এর stack শুরুতে মাত্র ~2 KB, দরকারমতো বাড়ে | এক machine-এ লক্ষ লক্ষ concurrent connection |
| **Java 21 virtual thread** | অনেক virtual thread অল্প কয়েকটি **carrier (platform) thread**-এ চলে; blocking I/O-তে virtual thread carrier থেকে **unmount** হয়, carrier অন্য কাজ করে | Thread-per-request code লেখা যায়, scalability async code-এর কাছাকাছি |
| **Erlang/Elixir process** | VM-এর নিজের scheduler, প্রতি core-এ একটি | লক্ষ লক্ষ হালকা process, fault isolation |

এগুলো আসলে **many-to-many model-এর আধুনিক রূপ** — kernel thread one-to-one থাকে, তার ওপরে runtime নিজের scheduler চালায়।

### How do you create threads (Pthreads, Java), and how does Linux represent them?

```c
#include <pthread.h>
#include <stdio.h>

void *worker(void *arg) {               // thread-এর entry function
    int id = *(int *)arg;
    printf("worker %d\n", id);
    return NULL;
}

int main(void) {
    pthread_t tid;
    int id = 1;
    pthread_create(&tid, NULL, worker, &id);   // নতুন thread তৈরি
    pthread_join(tid, NULL);                   // শেষ হওয়া পর্যন্ত অপেক্ষা (process-এর wait()-এর মতো)
    return 0;
}
```

```java
// Java — দুই উপায়
class Task implements Runnable {                 // ১. Runnable implement (পছন্দনীয় — অন্য class extend করার সুযোগ থাকে)
    public void run() { System.out.println("running"); }
}
public class Main {
    public static void main(String[] args) throws InterruptedException {   // join() checked exception দেয়
        Thread t = new Thread(new Task());
        t.start();       // নতুন thread তৈরি হয়ে তার ভেতরে run() চলে
        t.join();
    }
}
// ২. class MyThread extends Thread { public void run() { ... } }
```

* **Java trap:** `start()` নতুন thread তৈরি করে তাতে `run()` চালায়; সরাসরি `t.run()` call করলে **কোনো নতুন thread হয় না** — বর্তমান thread-এই সাধারণ method-এর মতো চলে। একই `Thread` object-এ দুবার `start()` → `IllegalThreadStateException`।
* **Linux-এ thread আলাদা কিছু নয়:** kernel সবকিছুকে **task** বলে; process ও thread দুটোই **`clone()`** দিয়ে তৈরি — পার্থক্য শুধু কতটা share হয় তার flag-এ: `CLONE_VM` (memory), `CLONE_FS` (cwd/root), `CLONE_FILES` (open file table), `CLONE_SIGHAND` (signal handler)। সব flag দিলে thread-এর মতো (সব share; প্রকৃত POSIX thread হতে আরও `CLONE_THREAD` লাগে — একই thread group, অর্থাৎ একই PID/TGID; NPTL `CLONE_SYSVSEM`, `CLONE_SETTLS` ইত্যাদিও দেয়), কোনো flag না দিলে `fork()`-এর মতো (সব আলাদা copy)।
* **Contention scope (PCS বনাম SCS):** `PTHREAD_SCOPE_PROCESS` / `PTHREAD_SCOPE_SYSTEM` — বিস্তারিত CPU Scheduling chapter-এর multiprocessor প্রশ্নে; Linux ও Windows (one-to-one) শুধু SCS সমর্থন করে।


## 18. What is the difference between concurrency and parallelism?

```mermaid
flowchart TB
    C[Concurrency] --> C1[Tasks overlap in time]
    C1 --> C2[Possible on one CPU by interleaving]
    P[Parallelism] --> P1[Tasks execute at the same instant]
    P1 --> P2[Requires multiple execution units]
```

**Concurrency** হলো এমন একটি অবস্থা বা execution model যেখানে **একাধিক task একই সময়কালে progress করতে পারে**, যদিও তারা **একই মুহূর্তে** necessarily execute নাও করতে পারে।

অর্থাৎ task-গুলো এমনভাবে run করে যে **তাদের কাজের সময় overlap করে**। একটি task কিছুক্ষণ চলে, তারপর আরেকটি task চলে, তারপর আবার আগের task চলে — এভাবে পালাক্রমে একাধিক task-এর progress হয়।

> **মূল কথা:** Concurrency হলো **multiple tasks-এর progress overlap করা**।
> এটি অনেক সময় **time-sharing, scheduling, context switching, async I/O, event-driven execution** ইত্যাদির মাধ্যমে অর্জন করা হয়।


**Parallelism (সমান্তরালতা)**

**Parallelism** হলো এমন execution যেখানে **একাধিক task সত্যিকার অর্থে একই মুহূর্তে execute হয়** — সাধারণত **একাধিক CPU core বা processor** ব্যবহার করে।

অর্থাৎ এখানে task-গুলো শুধু পালাক্রমে না, বরং **literally একই সময়ে** run করে।

> **মূল কথা:** Parallelism হলো **multiple tasks actually একই instant-এ run করা**।
> এটি true simultaneous execution, যা সাধারণত **multi-core system**-এ সম্ভব হয়।


```text
Concurrency:                    Parallelism:

   Time →                          Time →
   ──────────────────              ──────────────────
   [A][A][B][B][A][B]             Core 1: [A][A][A][A]
    ↑   ↑                         Core 2: [B][B][B][B]
   Switch করছে                      ↑
   (একটি CPU)                    একই সময়ে চলছে
                                  (দুটি CPU core)

A ও B দুটোই progress করছে      A ও B literally
কিন্তু একসাথে নয়               একই সময়ে চলছে
```


### তিনটি প্রধান execution pattern


#### i) Sequential Execution

একটি task পুরো শেষ হবে, তারপর আরেকটি task শুরু হবে।

```text
[A][A][A][B][B][B]
```

* **Concurrency:** ❌ না
* **Parallelism:** ❌ না

এখানে task A শেষ না হওয়া পর্যন্ত task B শুরুই হচ্ছে না।


#### ii) Concurrent but not Parallel

একটি **single-core** system-এ task A ও B **পালাক্রমে** চলছে।

```text
[A][B][A][B][A][B]
```

* **Concurrency:** ✅ হ্যাঁ
* **Parallelism:** ❌ না

এখানে A ও B দুটোরই progress হচ্ছে, কিন্তু একই মুহূর্তে নয়।
CPU interleave করছে।


#### iii) Concurrent and Parallel

একাধিক core-এ একাধিক task **একই সময়ে** চলছে।

```text
Core 1: [A][A][A][A]
Core 2: [B][B][B][B]
```

* **Concurrency:** ✅ হ্যাঁ
* **Parallelism:** ✅ হ্যাঁ

এখানে multiple task একই সময়েও চলছে, এবং সবার progress-ও হচ্ছে।


### Can a single-core system exhibit concurrency? Can it exhibit parallelism?

**হ্যাঁ, সম্পূর্ণভাবে সম্ভব।**

Single-core CPU-তে একটিমাত্র core থাকলেও OS এমনভাবে scheduling করতে পারে যে **একাধিক task-এর progress overlap** করে।

```text
Single-core CPU:

[Browser][Browser][Editor][Editor][Music][Browser][Editor][Music]...
      ↑                 ↑                 ↑
   switch            switch            switch
```

এখানে CPU একবার browser-কে, তারপর editor-কে, তারপর music player-কে সময় দিচ্ছে।
প্রতিটি task কিছুটা করে এগোচ্ছে।

**কীভাবে এটা সম্ভব হয়?**

Single-core concurrency সাধারণত নিচের উপায়ে হয়:

* **Time-sharing**
* **CPU scheduling**
* **Context switching**
* **Interrupt handling**
* **Async / non-blocking I/O**
* **Event loop / event-driven execution**

**কেন “একসাথে চলছে” মনে হয়?**

কারণ CPU খুব দ্রুত task switch করে।
যেমন যদি OS প্রতি **কয়েক millisecond** পর task switch করে, তাহলে মানুষের কাছে মনে হয় সবকিছু একসাথে চলছে।

অর্থাৎ এটি **true simultaneous execution** না, বরং **interleaved execution**।


**Single-core system-এ parallelism কি সম্ভব?**

একটি মাত্র **logical execution context** থাকলে একাধিক independent software thread-এর true task-level parallelism সম্ভব নয়।

কারণ একই সময়ে একাধিক independent software thread execute করার জন্য একাধিক logical processor/execution context প্রয়োজন। তাই একটি single logical CPU-তে task-গুলো interleave করতে পারে, কিন্তু একই instant-এ একাধিক task instruction execute করতে পারে না।

> **Nuance:** একটি physical core-এ SMT/hardware-threading থাকলে OS সেটিকে একাধিক logical CPU হিসেবে দেখতে পারে। এছাড়া instruction-level parallelism ও SIMD একটি core-এর ভেতরে থাকতে পারে; এখানে আলোচনা হচ্ছে independent software task/thread-এর parallelism নিয়ে।

> **সারকথা:**
> **Single-core → Concurrency সম্ভব**
> **Single logical execution context → True task-level parallelism সম্ভব নয়**


### Concurrency এবং Parallelism — সম্পর্ক

```text
Concurrency
│
├─ Multiple tasks-এর progress overlap করে
│
└─ এর একটি বিশেষ ক্ষেত্র হলো Parallelism,
   যেখানে task-গুলো একই সময়ে execute-ও হয়
```

অর্থাৎ:

* **Concurrency** মানে একাধিক task-এর progress overlap করা
* **Parallelism** মানে সেই task-গুলো সত্যিকার অর্থে একই মুহূর্তে run করাও

#### গুরুত্বপূর্ণ সম্পর্ক

* **Parallelism সাধারণত concurrency-ও তৈরি করে**, কারণ multiple task একই সময়ে progress করছে
* কিন্তু **Concurrency থাকলেই parallelism হবে না**
* একটি single logical execution context concurrency দিতে পারে, কিন্তু independent software task-এর true parallelism দিতে পারে না


#### বাস্তব উদাহরণ দিয়ে পার্থক্য


#### উদাহরণ 1 — Web Server

##### Concurrent Web Server (single core / event-driven model)

ধরুন একটি web server একসাথে অনেক request handle করছে।

```text
Request 1 → process → DB wait → process → respond
Request 2 → process → DB wait → process → respond
Request 3 → process → DB wait → process → respond
```

এখানে যদি Request 1 database-এর response-এর জন্য wait করে, তাহলে CPU সেই সময় Request 2 বা Request 3 handle করতে পারে।

অর্থাৎ:

* একটি request I/O wait-এ আছে
* সেই সময় অন্য request progress করছে
* ফলে overall system একাধিক request একসাথে manage করতে পারছে

এটাই **Concurrency**।

এটি হতে পারে:

* async I/O দিয়ে
* event loop দিয়ে
* non-blocking server model দিয়ে
* scheduling/interleaving দিয়ে


##### Parallel Web Server (multi-core)

যদি server-এর একাধিক core থাকে, তাহলে:

```text
Core 1 → Request 1 handle করছে
Core 2 → Request 2 handle করছে
Core 3 → Request 3 handle করছে
```

এখানে একাধিক request **একই সময়ে** execute হতে পারে।

এটি **Parallelism**।


#### উদাহরণ 2 — Video Rendering

##### Concurrent only (single core)

একটি single-core system-এ যদি একাধিক frame render করতে হয়, তাহলে CPU frame 1, frame 2, frame 3 — এভাবে পালাক্রমে কাজ করবে।

```text
Frame 1: [░░██░░░░██░░]
Frame 2: [██░░░░██░░░░]
Frame 3: [░██░░░░██░░░]
```

সব frame-এর progress হচ্ছে, কিন্তু একসাথে নয়।


##### Parallel rendering (multi-core)

যদি 4টি core থাকে, তাহলে:

```text
Core 1 → Frame 1
Core 2 → Frame 2
Core 3 → Frame 3
Core 4 → Frame 4
```

এখানে 4টি frame একই সময়ে render হতে পারে।
এটি **Parallelism**, এবং সাধারণত rendering time কমিয়ে দেয়।


### Concurrency ও Parallelism-এর লক্ষ্য আলাদা

#### Concurrency-এর লক্ষ্য

Concurrency-এর মূল উদ্দেশ্য সবসময় speedup না।
বরং এটি বেশি useful হয় যখন আপনি চান:

* system responsive রাখতে
* I/O wait-এর সময় CPU idle না রাখতে
* multiple user/request efficiently manage করতে
* resource utilization improve করতে
* event-driven application smoothly চালাতে

##### উদাহরণ:

* UI responsive রাখা
* browser-এ একসাথে tab/network/download handle করা
* web server-এ বহু request manage করা
* background কাজ চলতে থাকা অবস্থায় foreground কাজ চালানো


#### Parallelism-এর লক্ষ্য

Parallelism-এর মূল উদ্দেশ্য সাধারণত **speedup** এবং **throughput** বাড়ানো।

এটি useful হয় যখন:

* CPU-bound বড় কাজ দ্রুত শেষ করতে হবে
* বড় calculation অনেক core-এ ভাগ করে চালাতে হবে
* heavy computation একসাথে করতে হবে

##### উদাহরণ:

* video rendering
* image processing
* machine learning training
* scientific simulation
* large-scale data processing


**গুরুত্বপূর্ণ পর্যবেক্ষণ**

#### i) Concurrency মানেই faster execution নয়

Concurrency system-কে responsive ও efficient করতে সাহায্য করে, কিন্তু সবসময় program faster হবে — এমন না।

কারণ concurrency-এর সাথে আসতে পারে:

* context-switch overhead
* synchronization cost
* locking complexity
* race condition handling


#### ii) Parallelism speedup দিতে পারে

যদি কাজটি এমন হয় যা কার্যকরভাবে ভাগ করা যায়, তাহলে multiple core ব্যবহার করে কাজ দ্রুত শেষ হতে পারে। তবে serial অংশ, contention এবং coordination overhead-এর কারণে speedup নিশ্চিত নয় এবং core সংখ্যার সঙ্গে linearly বাড়ে না।

তবে parallelism-এরও overhead আছে:

* task splitting
* synchronization
* communication cost
* load balancing


#### iii) CPU-bound vs I/O-bound কাজ

##### I/O-bound কাজের জন্য concurrency খুব useful

যেমন:

* file read/write
* database call
* network request
* API call

##### CPU-bound কাজের জন্য parallelism বেশি useful

যেমন:

* matrix multiplication
* rendering
* simulation
* data processing


| বিষয়                               | Concurrency                                            | Parallelism                                 |
| ---------------------------------- | ------------------------------------------------------ | ------------------------------------------- |
| মূল ধারণা                          | একাধিক task-এর progress overlap করা                    | একাধিক task একই মুহূর্তে execute হওয়া       |
| একই সময়ে execute হওয়া বাধ্যতামূলক? | না                                                     | হ্যাঁ                                       |
| একটি single-thread core-এ সম্ভব?   | হ্যাঁ (time-slicing / context switch দিয়ে)            | না                                          |
| একাধিক processing unit দরকার?      | না                                                     | হ্যাঁ — multi-core, multiprocessor, বা SMT (hyper-threading)-এর একাধিক logical CPU |
| সাধারণ কৌশল                        | scheduling, interleaving, context switching, async I/O | multiple cores / processors                 |
| প্রধান লক্ষ্য                      | responsiveness, overlap, resource utilization          | speedup, throughput                         |
| I/O-bound task-এ useful?           | খুব বেশি                                               | কখনো কখনো                                   |
| CPU-bound task-এ useful?           | সীমিত                                                  | খুব বেশি                                    |

### What is the difference between data parallelism and task parallelism?

| | **Data parallelism** | **Task parallelism** |
|---|---|---|
| কী ভাগ হয় | **Data** — একই কাজ data-র বিভিন্ন অংশে | **Task** — ভিন্ন ভিন্ন কাজ (একই বা ভিন্ন data-তে) |
| উদাহরণ | N element-এর array-র যোগফল: core 0 যোগ করে [0 … N/2−1], core 1 যোগ করে [N/2 … N−1] | একটি core statistics হিসাব করে, আরেকটি একই data দিয়ে graph আঁকে |
| ব্যবহার | GPU, MapReduce/Spark, image processing | Pipeline, web server-এর বিভিন্ন component |

বাস্তবে প্রায় সব application দুটোর মিশ্রণ।

### What is Amdahl's law?

একটি program-এর কিছু অংশ সবসময় **serial** (parallel করা যায় না) — সেই অংশ পুরো speedup-কে সীমিত করে:

> **Speedup ≤ 1 / (S + (1 − S) / N)** — S = serial অংশের ভগ্নাংশ, N = core সংখ্যা

**উদাহরণ:** S = 25% (0.25)

| Core (N) | হিসাব | Speedup |
|---|---|---|
| 2 | 1 / (0.25 + 0.75/2) = 1 / 0.625 | **1.6×** |
| 4 | 1 / (0.25 + 0.75/4) = 1 / 0.4375 | **≈ 2.29×** |
| ∞ | 1 / 0.25 | **সর্বোচ্চ 4×** |

**শিক্ষা:** core যত বাড়াই, serial অংশের কারণে speedup কখনো **1/S**-এর বেশি হবে না — তাই performance বাড়াতে আগে serial অংশ (lock contention, single-threaded bottleneck) কমাতে হয়। (Amdahl's law-এর একটি সীমাবদ্ধতা: এটি ধরে নেয় problem size স্থির; core বাড়ার সাথে problem বড় করলে — **Gustafson's law** — লাভ বেশি দেখা যায়।)

### What are the challenges of multicore programming?

1. **Identifying tasks** — কোন অংশ স্বাধীনভাবে চলতে পারে খুঁজে বের করা।
2. **Balance** — সব task-এর কাজের পরিমাণ যেন কাছাকাছি হয়; একটি core অলস বসে থাকলে লাভ কমে।
3. **Data splitting** — data-কেও task অনুযায়ী ভাগ করা।
4. **Data dependency** — এক task অন্যটির ফলের ওপর নির্ভর করলে synchronization লাগে।
5. **Testing and debugging** — বহু সম্ভাব্য execution ক্রম; race condition নির্দিষ্ট timing-এ শুধু মাঝে মাঝে দেখা দেয়।

---

## 19. What is a thread pool, and why is it used?

**Thread pool** হলো আগে থেকে তৈরি করে রাখা একদল **worker thread**, যারা একটি **task queue** থেকে কাজ নিয়ে চালায়। Request এলে নতুন thread তৈরি না করে task queue-তে দেওয়া হয়; একটি free worker সেটি তুলে নেয়, শেষ করে আবার পরের task-এর জন্য অপেক্ষা করে।

```text
Requests ──► [ Task Queue ] ──► Worker 1
                             ──► Worker 2      (নির্দিষ্ট সংখ্যক thread, বারবার reuse)
                             ──► Worker 3
```

### Why not create a new thread for every request?

| প্রতি request-এ নতুন thread | Thread pool |
|---|---|
| প্রতিবার thread তৈরি ও ধ্বংসের খরচ | Thread একবার তৈরি, বারবার ব্যবহার — দ্রুত সাড়া |
| Request বেড়ে গেলে thread-ও সীমাহীন বাড়ে → memory শেষ, অতিরিক্ত context switch, system crash | **Thread সংখ্যার upper bound** — overload-এ request queue-তে অপেক্ষা করে, system বাঁচে |
| Task ও execution policy একসাথে বাঁধা | Task কী করবে আর কীভাবে চলবে (delay, periodic, priority) আলাদা — producer-consumer pattern |

### How do you choose the thread pool size?

* **CPU-bound task:** **≈ core সংখ্যা** (বা core + 1)। বেশি দিলে শুধু context switch বাড়ে, কাজ দ্রুত হয় না।
* **I/O-bound task:** thread-গুলো বেশিরভাগ সময় অপেক্ষা করে, তাই বেশি thread দরকার — প্রচলিত সূত্র: **threads ≈ cores × (1 + wait time / compute time)**। যেমন 8 core, প্রতিটি task 90 ms অপেক্ষা ও 10 ms compute করে → 8 × (1 + 9) = **80 thread**।
* বাস্তবে load test করে ঠিক করতে হয়; queue-এর আকারও সীমিত রাখা উচিত (unbounded queue-তে memory শেষ হতে পারে)।

**Java উদাহরণ:**

```java
ExecutorService pool = Executors.newFixedThreadPool(
        Runtime.getRuntime().availableProcessors());

Future<Integer> result = pool.submit(() -> heavyComputation());   // task জমা
System.out.println(result.get());                                  // ফলের জন্য অপেক্ষা

pool.shutdown();   // নতুন task নেওয়া বন্ধ, চলমান task শেষ হতে দেয়
```

Production-এ `ThreadPoolExecutor` সরাসরি ব্যবহার করে **bounded queue** ও **rejection policy** (যেমন `CallerRunsPolicy` — queue পূর্ণ হলে caller নিজেই task চালায়, ফলে স্বয়ংক্রিয় backpressure) দেওয়া হয়।

**অন্যান্য implicit threading পদ্ধতি:** **Fork-join** (বড় কাজ recursively ভাগ, তারপর ফল একত্র — Java `ForkJoinPool`, **work stealing**: অলস thread ব্যস্ত thread-এর queue থেকে কাজ চুরি করে), **OpenMP** (C/C++-এ `#pragma omp parallel` দিয়ে loop parallel করা), Grand Central Dispatch (macOS/iOS)।

---

## 20. What issues arise in multithreaded programs (fork/exec, signals, cancellation, thread-local storage)?

### What happens if a thread calls fork() or exec()?

* **`fork()`**: POSIX-এ child process-এ **শুধু যে thread `fork()` call করেছে সেটিই** copy হয়। বিপদ: অন্য কোনো thread তখন একটি mutex ধরে ছিল → child-এ সেই mutex চিরকাল locked থাকে, কারণ যে thread ছাড়বে সে child-এ নেই। তাই multithreaded program-এ `fork()`-এর পর child-এ শুধু async-signal-safe কাজ করে তাড়াতাড়ি `exec()` করা উচিত।
* **`exec()`**: পুরো process-এর program image বদলে যায় — **সব thread শেষ**, শুধু নতুন program-এর একটি thread চলে।

**Silberschatz-এর উত্তর:** কিছু UNIX system-এ `fork()`-এর **দুটি version** — একটি **সব thread copy** করে, আরেকটি শুধু **call করা thread**। `fork()`-এর পরপরই `exec()` হলে শুধু calling thread copy করাই যথেষ্ট (বাকিরা তো exec-এ মুছেই যাবে); exec না হলে সব thread copy করা উচিত।

### How are signals delivered in a multithreaded process?

Signal দুই রকম: **synchronous** (যে thread ঘটিয়েছে তাকেই দিতে হয় — যেমন `SIGSEGV`, `SIGFPE`) ও **asynchronous** (বাইরে থেকে — যেমন Ctrl+C-র `SIGINT`)। Asynchronous signal process-এর **যেকোনো একটি thread**-এ যায়, যে সেটি block করেনি। ভালো practice: সব worker thread-এ signal block করে একটি **dedicated thread**-এ `sigwait()` দিয়ে signal সামলানো। নির্দিষ্ট thread-কে signal পাঠাতে `pthread_kill()`।

**Signal কাকে দেওয়া হবে — চারটি option (Silberschatz):** (1) যে thread-এর জন্য signal প্রযোজ্য শুধু তাকে, (2) process-এর **সব** thread-কে, (3) নির্দিষ্ট কিছু thread-কে, (4) একটি নির্ধারিত thread-কে, যে process-এর সব signal গ্রহণ করে। Synchronous signal → যে thread ঘটিয়েছে তাকে; Ctrl+C-এর মতো process terminate করা signal → সব thread-কে।

### How is a thread cancelled safely?

| | **Asynchronous cancellation** | **Deferred cancellation** (default) |
|---|---|---|
| কখন বন্ধ হয় | **সাথে সাথে** | Thread নিজে একটি **cancellation point** (যেমন `read()`, `sleep()`, `pthread_testcancel()`)-এ পৌঁছালে |
| ঝুঁকি | Lock ধরা অবস্থায় বা data অর্ধেক update করার সময় মারা যেতে পারে → leak ও inconsistent state | নিরাপদ — cleanup handler চালানো যায় |

Java-তে `Thread.stop()` এই কারণেই deprecated; বদলে **interrupt** (cooperative cancellation) — thread নিজে `isInterrupted()` দেখে পরিষ্কারভাবে বের হয়।

### What is thread-local storage (TLS)?

প্রতিটি thread-এর **নিজস্ব copy**-যুক্ত variable — global-এর মতো সব function থেকে access করা যায়, কিন্তু thread-ভেদে আলাদা মান। Local variable থেকে আলাদা কারণ এটি function call পেরিয়েও টিকে থাকে।

* ব্যবহার: প্রতিটি thread-এর `errno`, transaction/request ID, database connection, `SimpleDateFormat`-এর মতো non-thread-safe object।
* API: C11 `_Thread_local`, GCC `__thread`, Java `ThreadLocal<T>`।
* **Thread pool-এ বিপদ:** worker thread reuse হয়, তাই আগের task-এর ThreadLocal মান পরের task-এ ফাঁস হতে পারে এবং memory leak হতে পারে — task শেষে **`remove()`** করতে হয়।

### What do thread-safe and reentrant mean?

* **Thread-safe:** একাধিক thread একসাথে call করলেও সঠিক ফল দেয় (সাধারণত lock দিয়ে)।
* **Reentrant:** execution-এর মাঝে interrupt হয়ে (যেমন signal handler থেকে) আবার call হলেও সঠিক — কোনো static/global state পরিবর্তন করে না, lock-ও নেয় না।
* Reentrant function সাধারণত thread-safe, কিন্তু উল্টোটা সবসময় নয় — lock-ব্যবহারকারী thread-safe function signal handler থেকে call হলে deadlock করতে পারে। যেমন `strtok()` কোনোটিই নয় (static state), `strtok_r()` reentrant।
