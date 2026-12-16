---
sidebar_position: 2
title: 'Processes'
---



## 8. What is a process, and how does it differ from a program?

```mermaid
flowchart LR
    P[Program executable on disk] -->|load and execute| Proc[Process]
    Proc --> Code[Code]
    Proc --> Data[Data and heap]
    Proc --> Stack
    Proc --> PCB[PCB and resources]
```

একটি **program** হলো disk বা secondary storage-এ সংরক্ষিত **static set of instructions**—যেমন একটি executable file (`.exe`, ELF binary, script file ইত্যাদি)।
এটি নিজে চলমান নয়; এটি শুধু code এবং related data-এর একটি stored form।

> উদাহরণ: `chrome.exe` বা `/usr/bin/python3` disk-এ পড়ে আছে — এটি একটি **program**।



একটি **process** হলো **program in execution**—আরও নির্ভুলভাবে বললে, এটি কোনো program-এর একটি OS-managed execution instance, যার নিজস্ব execution state, virtual address space এবং associated resources থাকে। Process-টি বর্তমানে CPU-তে চলতে পারে, আবার Ready বা Waiting অবস্থাতেও থাকতে পারে।

সহজভাবে:

* **Program** = passive code on disk
* **Process** = active running instance of that code

একই program থেকে একাধিক process তৈরি হতে পারে।
যেমন, আপনি Chrome-এর একাধিক window বা renderer চালালে OS-এ একাধিক Chrome-related process থাকতে পারে।


**একটি process-এর সাথে কী কী জড়িত থাকে?**

একটি process শুধু executable code না; এর সাথে execution context ও resources-ও থাকে। সাধারণত একটি process-এর সাথে associated থাকে:

* **Text / Code segment** — executable instructions
* **Data segment** — global and static variables
* **Heap** — dynamically allocated memory
* **Stack** — function calls, local variables, return addresses
* **CPU execution context** — program counter, CPU registers, flags
* **OS resources** — open files, sockets, signals, scheduling info, security credentials ইত্যাদি


**Process memory layout** (একটি program **memory-তে load হলে** তবেই process হয়):

```text
High address  ┌──────────────────────┐
              │ Stack  ↓ (নিচে বাড়ে) │  function call frame, local variable
              │          ...          │  ← মাঝের ফাঁকা জায়গা; stack ও heap
              │ Heap   ↑ (উপরে বাড়ে) │    একে অপরের দিকে বাড়ে
              ├──────────────────────┤
              │ BSS                   │  uninitialized global/static (0 দিয়ে শুরু)
              │ Data                  │  initialized global/static
Low address   │ Text (Code)           │  read-only executable instruction
              └──────────────────────┘
```

Stack ও heap একে অপরের দিকে বাড়ে — মাঝে ফাঁকা জায়গা শেষ হলে (বা stack limit পেরোলে) **stack overflow**। প্রতিটি thread-এর নিজস্ব stack, কিন্তু heap, data ও text সবার shared।


| বৈশিষ্ট্য      | Program                                           | Process                                                |
| -------------- | ------------------------------------------------- | ------------------------------------------------------ |
| প্রকৃতি        | Passive / static                                  | Active / dynamic                                       |
| কোথায় থাকে     | Disk / secondary storage                          | Virtual address space + kernel metadata; প্রয়োজনীয় page RAM-এ থাকে |
| কাজ            | শুধু instructions stored থাকে                     | instructions execute হয়                                |
| Resource usage | execution resource ব্যবহার করে না; storage-এ থাকে | CPU time, RAM, file handles, I/O resources ব্যবহার করে |
| Lifetime       | file হিসেবে থাকতে পারে যতক্ষণ delete না হয়        | execution চলাকালীন থাকে; terminate হলে শেষ             |
| Multiplicity   | একটি program থেকে অনেকগুলো process চালানো যায় (যেমন একাধিক Chrome window) | প্রতিটি process এক সময়ে ঠিক একটি program image চালায় (`exec()` দিয়ে বদলাতে পারে) |

ধরুন **VS Code** install করা আছে।
Disk-এ থাকা VS Code-এর executable file হলো **program**।
আপনি যখন VS Code open করলেন, OS সেটিকে memory-তে load করল, resources দিল, CPU time দিল—এখন এটি একটি **process**।


### What information is stored in a Process Control Block (PCB)?

**Process Control Block (PCB)** হলো operating system kernel-এর একটি **per-process data structure** যেখানে একটি process-কে manage করার জন্য প্রয়োজনীয় তথ্য রাখা হয়।
প্রতিটি process-এর জন্য OS একটি PCB (বা equivalent process descriptor) maintain করে। PCB context switching, scheduling, memory management, এবং resource tracking-এর জন্য অত্যন্ত গুরুত্বপূর্ণ।

PCB-কে process-এর **“identity card”** বা **“kernel-side record”** বলা যায়।



#### PCB-তে সাধারণত কী কী থাকে?

**i) Process Identification Information**

* PID (Process ID)
* Parent PID (PPID)
* User / Group ID
* process credentials / ownership information



**ii) Process State**
Process বর্তমানে কোন অবস্থায় আছে:

* New
* Ready
* Running
* Waiting / Blocked
* Terminated


**iii) CPU Context / Register State**

* Program Counter (next instruction pointer)
* CPU registers
* Stack pointer
* Processor status / flags

এগুলো context switch-এর সময় save/restore করা হয়।


**iv) Scheduling Information**

* process priority
* scheduling class / policy
* time slice / CPU usage info
* ready-queue related links/pointers


**v) Memory Management Information**

* page table / virtual memory mapping info
* address space information
* code / data / stack / heap boundaries
* protection / memory limit related info



**vi) I/O and Resource Information**

* open file descriptors / handles
* allocated devices
* pending I/O status
* sockets / pipes / IPC-related handles



**vii) Accounting / Statistics**

* CPU time consumed
* creation/start time
* resource usage statistics
* quotas / limits / accounting info


> **PCB-তে আরও যা থাকে (exam-এ জিজ্ঞেস করে):** memory-management তথ্য — **base ও limit register**-এর মান বা page/segment table-এর pointer; **queue-তে পরের PCB-র pointer** (ready queue ও device queue আসলে PCB-গুলোর linked list); accounting তথ্য (CPU time used, time limit)। Linux-এ PCB-র নাম **`task_struct`** (`<linux/sched.h>`)। Queue তিন রকম: **job queue** (system-এ admitted সব process/job), **ready queue** (RAM-এ থাকা, চলার জন্য প্রস্তুত), এবং প্রতিটি device-এর জন্য আলাদা **device (I/O) queue**।

### How does the OS keep track of multiple processes?

Operating system kernel সাধারণত সব process-এর জন্য **PCB/process descriptor** maintain করে।
এই PCB-গুলোকে kernel internally **process table** বা equivalent scheduling/resource-management structures-এ track করে।

OS process-গুলোকে তাদের state অনুযায়ী বিভিন্ন queue-তেও রাখে, যেমন:

* **Ready queue** → CPU পাওয়ার জন্য প্রস্তুত process
* **Wait / blocked queue** → I/O বা কোনো event-এর জন্য অপেক্ষমাণ process
* কিছু textbook-এ **job queue**-এর কথাও বলা হয়, যা system-এ admitted process/job set বোঝাতে ব্যবহৃত হয়



**Context Switch-এ PCB-এর ভূমিকা:**

যখন OS CPU-কে এক process থেকে অন্য process-এ দেয়, তখন **context switch** হয়।

**তখন OS কী করে?**

1. বর্তমানে চলমান process-এর **CPU context** (যেমন registers, program counter, stack pointer, state) save করে তার PCB/process structure-এ রাখে
2. next process-এর PCB থেকে saved context restore করে
3. CPU execution নতুন process-এ resume করে

এইভাবেই OS বহু process manage করে।



**Single-core vs Multi-core note**

* একটি **logical CPU**-তে একসময়ে একটি software thread/task execute হয়; OS rapid switching করে concurrency তৈরি করে
* একাধিক logical CPU/core থাকলে একাধিক thread/task সত্যিই parallel-এ চলতে পারে


```text
┌────────────────────────────┐
│ PCB / Process Descriptor   │
├────────────────────────────┤
│ PID / PPID / UID           │
│ Process State              │
│ Program Counter / Registers│
│ Scheduling Info            │
│ Memory Mapping Info        │
│ Open Files / I/O Status    │
│ Accounting / Usage Info    │
└────────────────────────────┘
```

## 9. What are the different states in the process lifecycle?

```mermaid
stateDiagram-v2
    [*] --> New
    New --> Ready: admitted
    Ready --> Running: dispatch
    Running --> Ready: interrupt (preempt / time slice)
    Running --> Waiting: I/O or event
    Waiting --> Ready: event completes
    Running --> Terminated: exit
    Terminated --> [*]
```

একটি process তার lifetime-এ সাধারণত কয়েকটি **state**-এর মধ্য দিয়ে যায়।
এই state-গুলো OS-কে বোঝাতে সাহায্য করে:

* process এখন **CPU-তে চলছে কিনা**
* CPU পাওয়ার জন্য **অপেক্ষা করছে কিনা**
* নাকি **I/O / event-এর জন্য blocked** আছে

Classic OS model-এ সাধারণত **5টি মূল process state** ব্যবহার করা হয়:

* **New**
* **Ready**
* **Running**
* **Waiting / Blocked**
* **Terminated**

কিছু OS/textbook model-এ এর সাথে **Suspended Ready** বা **Suspended Blocked** state-ও দেখানো হয়, বিশেষ করে swapping বা memory pressure বোঝানোর সময়। তবে interview fundamentals-এর জন্য নিচের 5-state model সবচেয়ে common।

> **Modern OS note:** এই model-টি process lifecycle বোঝানোর জন্য ব্যবহৃত হয়। বাস্তবে Linux, Windows-এর মতো modern OS scheduling state সাধারণত individual thread/task-এর জন্যও maintain করে।


**i) New**

Process সদ্য তৈরি হয়েছে। OS তার জন্য প্রয়োজনীয় kernel data structure (যেমন PCB/process descriptor) তৈরি করছে এবং execution-এর জন্য setup করছে।
এখনো এটি CPU scheduling-এর জন্য ready queue-তে যায়নি।


**ii) Ready**

Process **CPU পাওয়ার জন্য প্রস্তুত**, কিন্তু এখনো CPU পায়নি।
অর্থাৎ, এটি আর কোনো I/O বা event-এর জন্য অপেক্ষা করছে না—শুধু scheduler-এর কাছ থেকে CPU time পাওয়ার অপেক্ষায় আছে।

> **Ready state-এর মূল কথা:**
> Process এখনই চলতে পারবে, যদি CPU তাকে দেওয়া হয়।



**iii) Running**

Process-এর অন্তত একটি thread বর্তমানে CPU-তে instructions execute করছে। একটি logical CPU একসময়ে একটি software thread/task execute করতে পারে; multiple logical CPU/core থাকলে একই বা ভিন্ন process-এর একাধিক thread parallel-এ চলতে পারে।



**iv) Waiting / Blocked**

Process এখন CPU দিয়ে কিছু করতে পারবে না, কারণ এটি কোনো **event / I/O completion / synchronization condition**-এর জন্য অপেক্ষা করছে।

যেমন:

* disk I/O complete হওয়া
* network response আসা
* sleep timer শেষ হওয়া
* lock / semaphore available হওয়া
* child process শেষ হওয়া

এই সময়ে OS CPU অন্য ready process-কে দিতে পারে।



**v) Terminated**

Process execution শেষ করেছে বা OS সেটিকে terminate করেছে।
এরপর OS process-এর ব্যবহৃত resource release করে। Unix-like system-এ parent process exit status collect না করা পর্যন্ত process-এর ছোট bookkeeping entry **zombie process** হিসেবে সাময়িকভাবে থাকতে পারে, তারপর পুরোপুরি remove হয়।



```text
                  admit
      New -----------------> Ready
                               |
                               | dispatch
                               v
                            Running
                            /   |   \
                           /    |    \
                          /     |     \
                         v      v      v
                    Waiting   Ready  Terminated
                    (I/O /   (preempted,  (exit /
                     event)   time slice) killed)

Waiting -- event/I/O complete --> Ready
```


### What is the 7-state process model (suspended states)?

Memory কম পড়লে medium-term scheduler কিছু process-কে RAM থেকে swap out করে। তখন দুটি অতিরিক্ত state লাগে:

```mermaid
stateDiagram-v2
    [*] --> New
    New --> Ready: admit
    Ready --> Running: dispatch
    Running --> Ready: timeout / interrupt
    Running --> Blocked: wait for event
    Blocked --> Ready: event occurs
    Running --> Exit: release
    Ready --> ReadySuspend: suspend (swap out)
    ReadySuspend --> Ready: activate (swap in)
    Blocked --> BlockedSuspend: suspend (swap out)
    BlockedSuspend --> Blocked: activate
    BlockedSuspend --> ReadySuspend: event occurs
    New --> ReadySuspend: admit (memory কম)
    Running --> ReadySuspend: preempt + swap out
    Exit --> [*]
```

| State | অর্থ |
|---|---|
| **Ready-Suspend** | চলার জন্য প্রস্তুত, কিন্তু disk-এ (swap-এ) আছে — আগে RAM-এ ফিরতে হবে |
| **Blocked-Suspend** | Event-এর জন্য অপেক্ষা করছে এবং disk-এ আছে |

গুরুত্বপূর্ণ transition: **Blocked-Suspend → Ready-Suspend** — process disk-এ থাকা অবস্থাতেই তার event ঘটে গেছে; এখন সে প্রস্তুত, কিন্তু এখনো disk-এ। Blocked process-কে suspend করাই বেশি লাভজনক, কারণ সে এমনিতেও চলতে পারছে না।

**Exam traps:**

* **Waiting → Running সরাসরি কোনো transition নেই।** Event শেষ হলে process আগে **Ready**-তে যায়, তারপর scheduler dispatch করলে Running।
* **Ready → Waiting-ও নেই** — শুধু running process-ই কোনো কিছুর জন্য block হতে পারে।
* যেকোনো মুহূর্তে প্রতিটি CPU-তে **সর্বোচ্চ একটি** process Running থাকে; কিন্তু অনেকগুলো Ready বা Waiting থাকতে পারে।
* **Voluntary (process নিজে):** Running → Waiting (I/O, `wait()`), Running → Terminated (`exit()`)। **Involuntary (preemption):** Running → Ready — **timer interrupt** বা বেশি priority-র process আসায়। Textbook-এ এই transition-এর label **"interrupt"**।

### What transitions exist between new, ready, running, waiting, and terminated states?

| Transition                         | From → To            | কারণ                                                                               |
| ---------------------------------- | -------------------- | ---------------------------------------------------------------------------------- |
| **Admit / Create**                 | New → Ready          | OS process-টিকে scheduling-এর জন্য প্রস্তুত করে ready queue-তে রাখে                |
| **Dispatch**                       | Ready → Running      | Scheduler process-টিকে CPU দেয়                                                    |
| **Preemption / Time Slice Expiry** | Running → Ready      | CPU অন্য process-কে দেওয়ার জন্য current process-কে ready queue-তে ফেরত পাঠানো হয় |
| **I/O or Event Wait**              | Running → Waiting    | Process I/O, lock, timer, child completion, বা অন্য event-এর জন্য অপেক্ষা করে      |
| **I/O / Event Complete**           | Waiting → Ready      | যে event-এর জন্য process blocked ছিল, তা complete হয়েছে                           |
| **Normal Exit / Crash**            | Running → Terminated | Running process execution শেষ করেছে বা unrecoverable error ঘটেছে                   |
| **External Termination**           | New/Ready/Running/Waiting → Terminated* | OS বা অন্য authorized process termination initiate করেছে                 |

\* বাস্তব OS-এ cleanup ও signal delivery-এর কারণে intermediate internal state থাকতে পারে; table-টি conceptual lifecycle দেখায়।


### What causes a process to move from "running" to "waiting"?

এটি process lifecycle-এর সবচেয়ে গুরুত্বপূর্ণ transition-গুলোর একটি।
একটি running process নিচের কারণগুলোতে **blocked / waiting** state-এ যেতে পারে:



**i) I/O Request**

Process disk, file system, printer, বা অন্য I/O device-এর সাথে কাজ করতে চায়।
I/O operation CPU execution-এর তুলনায় ধীর, তাই process wait করে।

**উদাহরণ:**

* file read / write
* database থেকে data fetch
* disk access



**ii) Network Request / Response Wait**

Process network-এর মাধ্যমে data পাঠিয়েছে বা response-এর জন্য অপেক্ষা করছে।

**উদাহরণ:**

* HTTP request পাঠিয়ে response-এর জন্য অপেক্ষা
* socket receive operation



**iii) Sleep / Timer Wait**

Process নিজেই কিছু সময়ের জন্য execution pause করতে পারে।

**উদাহরণ:**

* `sleep(5)`
* timer wait



**iv) Synchronization Wait**

Process কোনো shared resource access করতে চায়, কিন্তু lock/mutex/semaphore এখনো available না।

**উদাহরণ:**

* mutex lock-এর জন্য অপেক্ষা
* semaphore signal-এর জন্য blocked থাকা



**v) Child Process / Event Wait**

Parent process child process শেষ হওয়ার জন্য বা অন্য কোনো event-এর জন্য অপেক্ষা করতে পারে।

**উদাহরণ:**

* `wait()` / `waitpid()`
* signal/event completion wait



**vi) User / Console Input Wait**

কিছু interactive program terminal বা user input-এর জন্য blocked থাকতে পারে।


**vii) Page Fault (disk I/O লাগলে)**

Process এমন page access করল যা RAM-এ নেই; OS disk থেকে page আনা পর্যন্ত process **blocked** থাকে, CPU অন্য process পায়। (Demand paging-এর বিস্তারিত Virtual Memory chapter-এ।)

> **মনে রাখুন:** Running → Waiting transition **process নিজেই ঘটায়** (সে কিছু চেয়েছে যা এখনো প্রস্তুত নয়) — এটি preemption নয়। তাই non-preemptive scheduling-এও এই transition ঘটে।

| বিষয়                           | Ready     | Waiting / Blocked                                 |
| ------------------------------- | --------- | ------------------------------------------------- |
| CPU পেলে কি এখনই চলতে পারবে?    | **হ্যাঁ** | **না**                                            |
| কীসের জন্য অপেক্ষা করছে?        | শুধু CPU  | I/O, event, timer, lock, child completion ইত্যাদি |
| Scheduler কি একে CPU দিতে পারে? | হ্যাঁ     | না, event complete না হওয়া পর্যন্ত না            |




## 10. What is context switching, and what overhead does it introduce?

```mermaid
sequenceDiagram
    participant A as Process A
    participant K as Kernel scheduler
    participant B as Process B
    A->>K: interrupt or block
    K->>K: save A registers into PCB
    K->>K: choose B and restore its context
    K->>B: resume execution
```

যখন operating system CPU-র execution **একটি running task** (process বা thread) থেকে **অন্য একটি task**-এ স্থানান্তর করে, তখন সেই প্রক্রিয়াকে **context switch** বলে।

এখানে **context** বলতে বোঝায় সেই task-এর execution state — যেমন:

* program counter / instruction pointer
* CPU registers
* stack pointer
* processor flags / status
* scheduling state
* প্রয়োজনে address-space / memory-management context

সহজভাবে, context switch হলো:

> **বর্তমান task কোথায় থেমেছিল তা save করা, এবং অন্য task কোথায় থেমেছিল তা restore করে তাকে CPU-তে চালানো।**


### Context switch vs mode switch

এটি খুব গুরুত্বপূর্ণ:

**Mode switch**

CPU privilege level বদলায়:

* **user mode → kernel mode**
* **kernel mode → user mode**

এখানে একই process/thread চলতে পারে।

**Context switch**

CPU execution এক task থেকে অন্য task-এ চলে যায়।


* `getpid()` system call → kernel-এ গিয়ে same process-এ ফিরে এলো → **mode switch, but no context switch**
* blocking `read()` → process wait-এ গেল, scheduler অন্য process চালাল → **context switch**


**Context switch কখন হতে পারে?**

Context switch সাধারণত তখন হয় যখন scheduler সিদ্ধান্ত নেয় বর্তমান running task-এর বদলে অন্য task চালানো হবে। সাধারণ কারণগুলো হলো:

| কারণ                                    | ব্যাখ্যা                                                                   |
| --------------------------------------- | -------------------------------------------------------------------------- |
| **Time slice / quantum expiry**         | running task-এর allotted CPU time শেষ হয়েছে                                |
| **Blocking I/O / blocking system call** | task I/O, sleep, lock, child wait ইত্যাদির জন্য blocked হয়েছে              |
| **Higher-priority runnable task**       | বেশি priority-র task ready হয়েছে এবং preemption policy অনুযায়ী CPU পাবে    |
| **Yield / voluntary relinquish**        | current task নিজেই CPU ছেড়ে দিয়েছে                                         |
| **Interrupt-driven rescheduling**       | timer interrupt বা অন্য kernel event-এর পর scheduler অন্য task বেছে নিয়েছে |


**Interrupt হলেই কি context switch হয়?**

**না।**

Interrupt এলে CPU প্রথমে interrupt handler-এ যায়।
কিন্তু interrupt handle করার পর OS চাইলে **same task**-এ ফিরে যেতে পারে।
শুধু তখনই context switch হবে যখন kernel/scheduler সিদ্ধান্ত নেবে যে অন্য task চালানো উচিত।


**System call হলেই কি context switch হয়?**

**না।**

System call সাধারণত **mode switch** ঘটায়, কারণ CPU user mode থেকে kernel mode-এ যায়।
কিন্তু system call শেষে একই process-এ ফিরে আসা সম্ভব।

Context switch হবে তখনই যদি system call-এর কারণে process **block** হয়, sleep করে, wait করে, বা scheduler অন্য task চালানোর সিদ্ধান্ত নেয়।


### What information must be saved and restored during a context switch?

**Save করা হয় (বর্তমান running task-এর জন্য)**

সাধারণত kernel বর্তমান task-এর execution context save করে তার PCB / task structure-এ:

* **Program Counter / Instruction Pointer**
* **CPU Registers**
* **Stack Pointer**
* **Processor Flags / Status Register**
* **Scheduling state**
* প্রয়োজনে architecture-specific execution state

**Restore করা হয় (পরবর্তী task-এর জন্য)**

নতুন task-এর saved execution context load করা হয়:

* program counter
* registers
* stack pointer
* flags / status
* task state

যদি next task ভিন্ন address space-এর process হয়, তাহলে OS/MMU-কে সেই process-এর memory mapping context-এ switch করতে হয়।


#### ধাপে ধাপে Context Switch

```text
Process/Thread A running
        │
        ▼
1) Timer / block / scheduler event occurs
        │
        ▼
2) Kernel gains control
        │
        ▼
3) A-এর CPU context save করা হয়
        │
        ▼
4) Scheduler next runnable task B নির্বাচন করে
        │
        ▼
5) B-এর saved context restore করা হয়
        │
        ▼
6) CPU B-কে execute করতে শুরু করে
```

**PCB / Task Structure-এর ভূমিকা**

প্রতিটি process (বা thread/task)-এর জন্য OS একটি kernel-side structure maintain করে, যেখানে scheduling এবং execution state রাখা হয়।
Context switch-এর সময় এই structure-এই current task-এর state save করা হয় এবং next task-এর state restore করা হয়।


### Context switch overhead কেন হয়?

Context switch useful application work নয়; এটি **management overhead**।
এই সময়ে CPU actual application logic না চালিয়ে switching-এর কাজ করে।



**i) Direct overhead**

এগুলো context switch-এর immediate cost:

* current task-এর registers save করা
* next task-এর registers restore করা
* kernel scheduler run করা
* task state update করা
* প্রয়োজনে address-space switch setup করা



**ii) Indirect overhead**

এগুলো প্রায়ই আরও বড় performance impact তৈরি করে:

**Cache locality loss**

নতুন task-এর working set আগের task-এর থেকে আলাদা হতে পারে। ফলে CPU cache-এ আগের data কম useful হয়ে যায়, এবং cache miss বাড়ে।

**TLB effects**

যদি ভিন্ন address space-এ switch হয়, memory translation cache (TLB)-এর কিছু entry invalid হতে পারে বা less useful হয়ে যেতে পারে। modern CPU-র ASID/PCID mechanism এই cost কিছুটা কমাতে পারে।

**Branch predictor / pipeline / CPU state effects**

নতুন execution stream-এ CPU-র prediction/locality সুবিধা কমে যেতে পারে, ফলে performance penalty হয়।


### Process switch vs thread switch

সব context switch একই cost-এর হয় না।

**Process switch**

যদি scheduler এক process থেকে অন্য unrelated process-এ যায়:

* address space বদলাতে হতে পারে
* TLB/cache locality loss বেশি হতে পারে

**Thread switch within same process**

যদি একই process-এর দুই thread-এর মধ্যে switch হয়:

* address space সাধারণত একই থাকে
* কিছু memory-management overhead কম হতে পারে

তবে এটাও context switch — কারণ execution context বদলাচ্ছে।


### How does the frequency of context switches affect system performance?

**বেশি context switch হলে**

* responsiveness ভালো হতে পারে
* fairness বাড়তে পারে
* কিন্তু overhead বাড়ে
* throughput কমতে পারে

**কম context switch হলে**

* overhead কম
* throughput বাড়তে পারে
* কিন্তু interactive response খারাপ হতে পারে
* একটি task বেশি সময় CPU ধরে রাখতে পারে


### What triggers a context switch, and how expensive is it?

**কখন context switch হয়:**

| Trigger | ধরন |
|---|---|
| Timer interrupt — time quantum শেষ | Involuntary (preemption) |
| বেশি priority-র process ready হলো | Involuntary |
| Process I/O, lock, `sleep()`, `wait()`-এ block হলো | Voluntary |
| Process `exit()` করল | Voluntary |
| Process নিজে `yield` করল (`sched_yield()`) | Voluntary |

**খরচ:** context switch **pure overhead** — এই সময়ে কোনো useful কাজ হয় না। সাধারণত **কয়েক microsecond** (direct cost), কিন্তু cache ও TLB ঠান্ডা হয়ে যাওয়ার indirect cost এর চেয়ে অনেক বেশি হতে পারে। সময় নির্ভর করে hardware-এর ওপর — কিছু CPU-তে **একাধিক register set** থাকে, তখন শুধু register-set pointer বদলালেই হয় (খুব দ্রুত)।

**Switch-এর সময় আরেকটি কাজ:** process kernel-এ ঢুকলে **kernel stack**-এ চলে; context switch-এ kernel stack pointer-ও বদলাতে হয়।

**Round Robin-এর সাথে সম্পর্ক:** quantum যত ছোট, প্রতি সেকেন্ডে তত বেশি switch। Quantum অবশ্যই switch time-এর চেয়ে অনেক বড় হতে হবে — যেমন quantum 10 ms ও switch 10 µs হলে overhead মাত্র ~0.1%, কিন্তু quantum 100 µs হলে 10/110 ≈ 9%।

**Linux-এ দেখা:** `vmstat 1`-এর `cs` column (প্রতি সেকেন্ডে context switch সংখ্যা); `pidstat -w` দেখায় কোন process কতবার voluntary/involuntary switch করছে — involuntary বেশি মানে CPU contention।

## 11. What is the difference between fork() and exec()?

```mermaid
flowchart LR
    Parent[Parent process] -->|fork| Child[Child process copy]
    Child -->|exec new program| New[Same PID, replaced address space]
    Parent -->|continues| P2[Parent execution]
```

`fork()` হলো একটি Unix/Linux **system call** যা calling process-এর ভিত্তিতে একটি নতুন **child process** তৈরি করে।

Child process parent-এর **অনেক state inherit করে** এবং শুরুতে parent-এর execution state-এর খুব কাছাকাছি অবস্থায় থাকে। `fork()` call শেষ হওয়ার পর parent এবং child—দুই process-ই `fork()`-এর পরের instruction থেকে চলতে থাকে।

> **Note:** `fork()` POSIX/Unix-like OS-এর concept। Windows-এ process creation সাধারণত `CreateProcess()` API দিয়ে হয়, যেখানে fork-exec model-এর মতো exact split নেই।

```c
pid_t pid = fork();

if (pid == 0) {
    // child process
} else if (pid > 0) {
    // parent process
} else {
    // error
}
```

**`fork()` return value**

* **Parent process-এ** → child-এর PID
* **Child process-এ** → `0`
* **Error হলে** → **parent-এ** `-1`, এবং কোনো child তৈরি হয় না


**`fork()`-এর পরে কী inherit হয়?**

Child process সাধারণত parent থেকে inherit করে:

* program code / address space-এর logical copy
* open file descriptors
* current working directory
* environment
* user/group credentials-এর relevant অংশ
* signal disposition-এর অনেক সেটিং

তবে child-এর **নিজস্ব PID** থাকে, এবং তার execution identity parent থেকে আলাদা।


**`fork()`-এর পরে memory কীভাবে কাজ করে?**

ধারণাগতভাবে child process parent-এর address space-এর একটি copy পায়।
কিন্তু modern OS সাধারণত **Copy-on-Write (COW)** ব্যবহার করে।

এর মানে:

* parent এবং child শুরুতে একই physical memory pages share করতে পারে
* কোনো process write করতে গেলে তখনই OS সেই page-এর private copy তৈরি করে

এতে `fork()` অনেক দ্রুত হয়, কারণ শুরুতেই পুরো memory copy করতে হয় না।


**`fork()`-এর পরে file descriptor কী হয়?**

Child parent-এর file descriptor table-এর copy পায়, কিন্তু এই descriptors সাধারণত একই **open file description**-কে refer করে।
তাই:

* একই file offset share হতে পারে
* একজন read/write করলে offset অন্যজনের দিকেও প্রভাব ফেলতে পারে
* pipe/socket inheritance-এর মাধ্যমে parent-child communication করা যায়




`exec()` family of functions বর্তমান process-এর **পুরোনো program image replace** করে সেখানে একটি **নতুন program** load করে। POSIX-এ এই family শেষ পর্যন্ত `execve()`-এর মতো underlying system call invoke করে।

এটি **নতুন process তৈরি করে না**। বরং **same process**, same PID, but **new program image**।

```c
execl("/bin/ls", "ls", "-l", NULL);
perror("execl failed");   // exec fail করলে তবেই এখানে আসবে
```

**`exec()` successful হলে:**

* পুরোনো code, data, heap, stack replace হয়
* নতুন executable load হয়
* PID একই থাকে
* কিছু process attributes বজায় থাকে
* open file descriptors সাধারণত খোলা থাকে, **যদি close-on-exec flag set না থাকে**
* multithreaded process-এ successful `exec()`-এর পর calling thread-টিই নতুন program image চালায়; অন্য thread-গুলো আর থাকে না


**`fork()` vs `exec()`**

| বিষয়                  | `fork()`                             | `exec()`                                     |
| --------------------- | ------------------------------------ | -------------------------------------------- |
| কাজ                   | নতুন child process তৈরি করে          | বর্তমান process-এর program image replace করে |
| নতুন process তৈরি হয়? | হ্যাঁ                                | না                                           |
| PID                   | child নতুন PID পায়                   | PID একই থাকে                                 |
| Memory image          | parent-এর logical copy দিয়ে শুরু     | পুরোপুরি নতুন program image load হয়          |
| Return behavior       | parent ও child—দুই জায়গায় return করে | successful হলে return করে না                 |


### How many processes does fork() create? (numerical)

**মূল নিয়ম:** প্রতিটি `fork()` call-এ সেই মুহূর্তে চলমান **প্রতিটি** process নিজের একটি copy তৈরি করে — তাই process সংখ্যা **দ্বিগুণ** হয়।

> **n টি `fork()` পরপর (শর্ত ছাড়া) → মোট 2ⁿ process, যার মধ্যে 2ⁿ − 1 টি child।**

```c
fork();
fork();
printf("hello\n");          // কতবার? → 2² = 4 বার
```

```c
for (int i = 0; i < 3; i++)
    fork();                 // মোট 2³ = 8 process (7টি নতুন)
```

```c
for (int i = 0; i < 3; i++) {
    fork();
    printf("x\n");          // কতবার? → 2 + 4 + 8 = 14 বার (n = 3 → 2^(n+1) − 2)
}
```

```text
প্রথম fork-এর পর 2 process  → প্রত্যেকে 1 বার print → 2
দ্বিতীয় fork-এর পর 4 process → 4
তৃতীয় fork-এর পর 8 process  → 8          মোট = 14
```

**Tricky — short-circuit evaluation:**

```c
fork() && fork() || fork();     // মোট কতগুলো process? → 5
```

* মূল process P: প্রথম `fork()` parent-এ > 0 (true) → দ্বিতীয় `fork()` চলে। সেটিও parent-এ true হলে `A && B` true → `|| fork()` চলে **না**।
* দ্বিতীয় fork-এর child: B = 0 → `A && B` false → তৃতীয় `fork()` চলে → আরও একটি।
* প্রথম fork-এর child: A = 0 → `&&` short-circuit, B চলেই না → তৃতীয় `fork()` চলে → আরও একটি।
* মোট: P + 2 child + 2 grandchild = **5**।

**Output buffering trap:**

```c
printf("hello");            // কোনো \n নেই — stdout buffer-এ থেকে গেছে, এখনো print হয়নি
fork();
// program শেষে output: "hellohello"
```

`fork()` user-space memory copy করে — **print না হওয়া buffer-ও** child পায়, তাই দুজনেই শেষে flush করে। `printf("hello\n")` হলে (terminal-এ line-buffered) একবারই print হতো; কিন্তু output file-এ redirect করলে (fully buffered) আবারও দুবার! সমাধান: `fork()`-এর আগে `fflush(stdout)`।

**অন্যান্য exam point:**

* `fork()` সফল হলে **parent ও child কে আগে চলবে তা নির্দিষ্ট নয়** (scheduler-নির্ভর) — output-এর ক্রম ধরে নেওয়া যাবে না।
* `-1` return হয় **parent-এ**, এবং তখন **কোনো child তৈরিই হয় না** (যেমন process limit বা memory শেষ)।
* Child যা **inherit করে না:** নিজের PID ও PPID আলাদা; pending signal; file lock (`fcntl` lock); timer/alarm; resource usage counter শূন্য থেকে শুরু।
* **`vfork()`**: child parent-এর memory সরাসরি ব্যবহার করে (copy নেই), parent ততক্ষণ suspend — শুধু সাথে সাথে `exec()`-এর জন্য। **`clone()`** (Linux): কতটুকু share হবে নির্দিষ্ট করা যায় — thread ও process দুটোই এটি দিয়ে তৈরি হয়। **`posix_spawn()`**: fork + exec একসাথে, বড় process-এর জন্য দ্রুত।

**Process creation-এর textbook option:** **Execution** — parent child-এর সাথে **concurrently** চলতে থাকে, অথবা child শেষ না হওয়া পর্যন্ত **wait** করে। **Resource sharing** — parent ও child **সব** resource share করে, **কিছু অংশ** share করে, অথবা **কিছুই** share করে না। **Address space** — child parent-এর duplicate (Unix `fork()`), অথবা child-এ নতুন program load হয় (Windows `CreateProcess()`)।

**`exec` family-র অক্ষরের অর্থ:** `execl`, `execlp`, `execle`, `execv`, `execvp`, `execve` — **l** = argument আলাদা আলাদা **list** হিসেবে, **v** = argument একটি array (**vector**), **p** = program খুঁজতে **PATH** ব্যবহার করে (শুধু নাম দিলেই হয়), **e** = নতুন **environment** দেওয়া যায়। এগুলো সব library wrapper; আসল system call একটিই — **`execve()`**।

### Why are fork() and exec() often used together?

Unix shell নতুন program চালাতে সাধারণত এই pattern ব্যবহার করে:

i. **Parent** `fork()` করে child তৈরি করে

ii. **Child** প্রয়োজনীয় setup করে

   * stdin/stdout redirect
   * pipe attach
   * environment adjust

iii. **Child** `exec()` call করে নতুন program চালায়

iv. **Parent** চাইলে `wait()` দিয়ে child-এর জন্য অপেক্ষা করে

এটিই classic **fork-exec model**।



## 12. What is process scheduling, and what are the roles of the long-term, short-term, and medium-term schedulers?

```mermaid
flowchart LR
    Jobs[Job pool] -->|long-term admits| Ready[Ready queue]
    Ready -->|short-term dispatches| CPU
    CPU -->|time slice expires| Ready
    CPU -->|I/O or event wait| Wait[Waiting queue]
    Wait -->|I/O completes| Ready
    Ready -->|medium-term swaps out| RS[Ready-Suspend on disk]
    Wait -->|medium-term swaps out| BS[Blocked-Suspend on disk]
    BS -->|event occurs| RS
    BS -->|swap in| Wait
    RS -->|swap in| Ready
```

Process scheduling হলো OS-এর সেই mechanism যার মাধ্যমে OS সিদ্ধান্ত নেয় **ready অবস্থায় থাকা runnable task/thread-গুলোর মধ্যে কে CPU পাবে, কখন পাবে, এবং কতক্ষণ পাবে**। Textbook-এ একে process scheduling বলা হলেও mainstream modern OS সাধারণত individual thread/task schedule করে। এই chapter-এ scheduler-এর role বোঝানো হচ্ছে; individual CPU scheduling algorithm chapter 4-এ বিস্তারিত আছে।

একটি **logical CPU** এক সময়ে একটি runnable thread/task execute করতে পারে। তাই multiple runnable task থাকলে scheduler CPU time ভাগ করে দেয়; mainstream modern OS-এ scheduling unit সাধারণত thread/task, পুরো process নয়।


**Scheduler-এর classic তিন ভাগ**

Textbook operating systems-এ scheduler-কে সাধারণত তিন ভাগে বোঝানো হয়:

i. **Long-term scheduler**

ii. **Short-term scheduler (CPU scheduler)**

iii. **Medium-term scheduler**


**i) Long-term Scheduler (Job Scheduler)**

এর কাজ হলো system-এ নতুন job/process admit করা — অর্থাৎ job pool থেকে কোন process memory-তে এনে runnable set-এর অংশ করা হবে তা ঠিক করা।

**Role**

* system load control
* multiprogramming degree control
* CPU-bound vs I/O-bound workload balance

**Note**

Modern Linux/Windows/macOS-এ textbook-style separate long-term scheduler স্পষ্টভাবে নাও থাকতে পারে; admission/load control অন্য mechanism-এ handle হতে পারে।


**ii) Short-term Scheduler (CPU Scheduler)**

এটি ready queue থেকে **পরবর্তী runnable task** নির্বাচন করে CPU দেয়।
এটাই সবচেয়ে frequent scheduler।

**এর লক্ষ্য**

* CPU utilization
* throughput
* fairness
* response time
* turnaround time

**Common algorithms**

* FCFS
* SJF / SRTF
* Round Robin
* Priority scheduling
* Multilevel queue / feedback queue


**Dispatcher কী?**

**Scheduler** সিদ্ধান্ত নেয় **কাকে** CPU দেওয়া হবে।
**Dispatcher** সেই সিদ্ধান্ত বাস্তবে কার্যকর করে:

* context switch করে
* CPU mode/state prepare করে
* selected task-কে resume/run করায়

সংক্ষেপে:

> **Scheduler chooses; dispatcher hands over the CPU.**


**iii) Medium-term Scheduler**

Classic model-এ medium-term scheduler memory pressure কমানোর জন্য কিছু process-কে temporarily memory থেকে সরিয়ে **suspended** অবস্থায় রাখতে পারে, পরে আবার ফিরিয়ে আনতে পারে।

এটি **swapping** ধারণার সাথে সম্পর্কিত।


**Swapping কী?**

Swapping ঐতিহাসিকভাবে বোঝাতো কোনো process-কে RAM থেকে disk swap space-এ সরিয়ে রাখা, পরে দরকার হলে ফিরিয়ে আনা।

তবে modern OS-এ সাধারণত পুরো process swap করার বদলে **virtual memory paging** ব্যবহৃত হয়, যেখানে:

* individual pages evict করা হয়
* swap-backed page storage ব্যবহার হয়
* demand paging হয়

তাই classic swapping model এখন মূলত conceptual explanation হিসেবে বেশি ব্যবহৃত হয়।


**তিন scheduler-এর refined comparison**

| বিষয়             | Long-term Scheduler                   | Short-term Scheduler                     | Medium-term Scheduler                           |
| ---------------- | ------------------------------------- | ---------------------------------------- | ----------------------------------------------- |
| মূল কাজ          | System-এ job/process admit করা        | Ready task থেকে CPU allocation           | Memory pressure কমাতে suspended/swapping policy |
| Frequency        | কম                                    | খুব বেশি                                 | মাঝে মাঝে / memory-pressure dependent           |
| Focus            | Multiprogramming degree, workload mix | CPU efficiency, responsiveness, fairness | Memory management / resident set control        |
| Modern relevance | Separate component হিসেবে কম visible  | সব OS-এ central                          | Classic form কম, VM subsystem বেশি গুরুত্বপূর্ণ |

**আরও যা জানা দরকার:**

* **I/O-bound vs CPU-bound process:** I/O-bound process সময়ের বেশিরভাগ I/O করে, CPU burst ছোট; CPU-bound উল্টো। Long-term scheduler-এর কাজ দুই ধরনের **ভালো mix** রাখা — সব I/O-bound হলে ready queue প্রায় খালি (CPU অলস), সব CPU-bound হলে I/O device অলস।
* **কত ঘন ঘন চলে:** short-term scheduler প্রায় **প্রতি 100 ms বা তারও কম**-এ চলে, তাই এটিকে খুব দ্রুত হতে হয় (10 ms সিদ্ধান্তে লাগলে 10/110 ≈ 9% CPU শুধু scheduling-এ নষ্ট)। Long-term scheduler মিনিটে একবারও চলতে পারে — সাধারণত একটি process বের হয়ে গেলে নতুন একটি ঢোকানোর সময়।
* **Time-sharing system (UNIX, Windows)-এ সাধারণত long-term scheduler থাকে না** — প্রতিটি নতুন process সরাসরি short-term scheduler-এর কাছে যায়; system-এর stability নির্ভর করে user-এর ওপর (system ধীর হলে user নিজেই কিছু বন্ধ করে)।
* **Medium-term scheduler** degree of multiprogramming **কমায়** — memory চাপ বা process mix উন্নত করতে কিছু process swap out করে, পরে ফিরিয়ে আনে।
* **Dispatch latency:** dispatcher-এর একটি process থামিয়ে আরেকটি চালু করতে যে সময় লাগে। Dispatcher-এর তিনটি কাজ: context switch, user mode-এ switch, এবং নতুন program-এর সঠিক জায়গায় jump।
* Short-term scheduler-এর লক্ষ্যের মধ্যে **waiting time কমানো**-ও আছে।

---

## 13. What are zombie and orphan processes, and how do wait() and signals work?

### What happens when a process terminates?

Process `exit()` call করলে (বা `main` থেকে return করলে) OS তার memory, open file ইত্যাদি সব resource ফেরত নেয় — কিন্তু **process table-এর entry (PID + exit status)** রেখে দেয়, যাতে parent জানতে পারে child কীভাবে শেষ হলো। Parent **`wait()` / `waitpid()`** call করে সেই exit status সংগ্রহ করলে (**reaping**) তবেই entry মুছে যায়।

```c
pid_t pid = fork();
if (pid == 0) {
    exit(3);                               // child exit status 3 দিয়ে শেষ
} else {
    int status;
    waitpid(pid, &status, 0);              // child শেষ না হওয়া পর্যন্ত parent block
    if (WIFEXITED(status))
        printf("child exited with %d\n", WEXITSTATUS(status));   // 3

}
```

**`wait()` বনাম `waitpid()`:** `wait(&status)` **যেকোনো** একটি child শেষ হওয়া পর্যন্ত block করে এবং তার **PID** ফেরত দেয়; কোনো child না থাকলে **−1** (`ECHILD`)। `waitpid(pid, &status, options)` **নির্দিষ্ট** child-এর জন্য অপেক্ষা করে; `WNOHANG` দিলে block না করে সাথে সাথে ফেরে (কেউ শেষ না হলে 0) — event loop বা `SIGCHLD` handler-এ এটিই ব্যবহার হয়।

**Cascading termination:** কিছু system-এ parent শেষ হলে তার **সব child (ও বংশধর)-কেও OS terminate** করে — child parent ছাড়া থাকতে পারে না। Unix/Linux সাধারণত তা করে না (child orphan হয়ে init-এর কাছে যায়); তবে terminal বন্ধ হলে session-এর process-গুলো `SIGHUP` পায়।

### What is the difference between a zombie and an orphan process?

| | **Zombie** | **Orphan** |
|---|---|---|
| কী | Child **শেষ হয়ে গেছে**, কিন্তু parent এখনো `wait()` করেনি | Child **এখনো চলছে**, কিন্তু parent আগেই শেষ হয়ে গেছে |
| অবস্থা | মৃত — শুধু process table entry (PID, exit status) বাকি | জীবিত, স্বাভাবিকভাবে চলছে |
| `ps`-এ দেখা যায় | `Z` state, `<defunct>` | স্বাভাবিক state, PPID = 1 (বা subreaper) |
| কী হয় | Parent `wait()` করলে মুছে যায় | **init/systemd (PID 1)** তাকে **adopt** করে এবং শেষ হলে নিজেই `wait()` করে |
| সমস্যা | User memory নেয় না (শুধু সামান্য kernel memory), কিন্তু **PID ও process table slot** দখল করে; অনেক জমলে নতুন process তৈরি করা যায় না (PID শেষ) | সাধারণত কোনো সমস্যা নয় — অনেক daemon ইচ্ছাকৃতভাবে orphan হয় |

**Zombie মারা যায় না:** zombie ইতিমধ্যে মৃত, তাই `kill -9` দিলেও কিছু হয় না। সমাধান: (1) parent-কে ঠিক করা — `SIGCHLD` handler-এ `waitpid(-1, &s, WNOHANG)` loop চালানো, অথবা `SIGCHLD`-কে `SIG_IGN` করা (তখন kernel নিজেই reap করে); (2) parent process-কে মেরে ফেলা — zombie তখন orphan হয়ে init-এর কাছে যায়, init সাথে সাথে reap করে।

**Container interview point:** container-এর ভেতরে আপনার application **PID 1** হলে তাকেই orphan zombie reap করতে হয়; বেশিরভাগ app তা করে না, ফলে zombie জমে। সমাধান: ছোট init process (`tini`, `docker run --init`)।

### What are signals, and which ones are important?

**Signal** হলো একটি process-কে পাঠানো asynchronous notification (software interrupt)। Process তিনভাবে সাড়া দিতে পারে: default action, নিজের **handler** চালানো, অথবা **ignore** করা।

| Signal | নম্বর (Linux) | উৎস / অর্থ | Default | Catch/ignore করা যায়? |
|---|---|---|---|---|
| `SIGINT` | 2 | Terminal-এ Ctrl+C | Terminate | হ্যাঁ |
| `SIGKILL` | 9 | `kill -9` — জোর করে মারা | Terminate | **না** |
| `SIGSEGV` | 11 | Invalid memory access | Terminate + core dump | হ্যাঁ (কিন্তু চালিয়ে যাওয়া বিপজ্জনক) |
| `SIGTERM` | 15 | `kill`-এর default — ভদ্রভাবে বন্ধ হতে বলা | Terminate | হ্যাঁ — cleanup করে বের হওয়ার সুযোগ |
| `SIGCHLD` | 17 | Child শেষ বা থামল | Ignore | হ্যাঁ — zombie reap করতে ব্যবহৃত |
| `SIGSTOP` | 19 | Process থামানো | Stop | **না** |
| `SIGHUP` | 1 | Terminal বন্ধ; daemon-এ "config reload" | Terminate | হ্যাঁ |


> Signal **নম্বর OS-ভেদে আলাদা** — উপরের নম্বর Linux-এর (macOS/BSD-তে `SIGCHLD` = 20, `SIGSTOP` = 17)। সব জায়গায় একই ও মুখস্থ রাখার মতো: **1 (HUP), 2 (INT), 9 (KILL), 11 (SEGV), 15 (TERM)**।

**আরও common signal:** Ctrl+Z = `SIGTSTP` (catch করা যায় — `SIGSTOP`-এর মতো নয়), `SIGCONT` (থামা process আবার চালানো), Ctrl+\ = `SIGQUIT` (3, core dump), `SIGABRT` (6, `abort()`), `SIGALRM` (14, `alarm()` timer), `SIGUSR1`/`SIGUSR2` (user-defined)।

**Exit status:** 0 = সফল, non-zero = ব্যর্থতা; শুধু নিচের **8 bit (0–255)** থাকে (`exit(256)` → 0)। Shell-এ বিশেষ মান: **126** = file আছে কিন্তু executable নয়, **127** = command খুঁজে পাওয়া যায়নি, **128 + n** = signal n-এ মারা গেছে (130 = Ctrl+C, 137 = SIGKILL, 143 = SIGTERM)। শেষ command-এর status: `echo $?`।

**`SIGKILL` ও `SIGSTOP` কেন catch করা যায় না:** নাহলে একটি খারাপ process নিজেকে অমর করে ফেলতে পারত — OS-এর হাতে সবসময় একটি নিশ্চিত পথ থাকা দরকার।

**Graceful shutdown (interview):** Kubernetes/Docker container বন্ধ করার সময় আগে `SIGTERM` পাঠায়, grace period (Kubernetes-এ default 30 s; `docker stop`-এ default 10 s) পরেও না থামলে `SIGKILL`। তাই server-কে `SIGTERM` ধরে নতুন request নেওয়া বন্ধ করে, চলমান request শেষ করে বের হতে হয়। Exit code **128 + signal number** — 137 = SIGKILL, 143 = SIGTERM।

**Daemon process:** terminal ছাড়া background-এ চলা service (যেমন `sshd`, `cron`)। ঐতিহ্যগতভাবে fork করে parent বের হয়ে যায় (child orphan হয়ে init-এর অধীনে), `setsid()` দিয়ে terminal থেকে বিচ্ছিন্ন হয়। আধুনিক Linux-এ systemd নিজেই এই কাজ সামলায়।

---

## 14. How do processes communicate (IPC)?

প্রতিটি process-এর address space আলাদা (isolation), তাই data আদান-প্রদানের জন্য OS-এর সাহায্য লাগে — একে **Inter-Process Communication (IPC)** বলে। দুটি মৌলিক model:

| | **Shared memory** | **Message passing** |
|---|---|---|
| কীভাবে | OS একটি memory region দুই process-এর address space-এ map করে; এরপর সরাসরি read/write | প্রতিটি data আদান-প্রদান kernel-এর মাধ্যমে `send()`/`receive()` |
| Speed | **দ্রুততম** — setup-এর পর kernel লাগে না | ধীর — প্রতি message-এ system call ও copy |
| Synchronization | **Programmer-এর দায়িত্ব** (semaphore/mutex লাগে) | Kernel নিজেই সামলায় |
| উপযুক্ত | বড় data, একই machine | ছোট data, distributed system-এও কাজ করে |
| উদাহরণ | POSIX `shm_open` + `mmap`, System V `shmget` | Pipe, message queue, socket |

### What IPC mechanisms exist, and when is each used?

| Mechanism | দিক | সম্পর্কহীন process? | বৈশিষ্ট্য / উদাহরণ |
|---|---|---|---|
| **Anonymous pipe** (`pipe()`) | একমুখী (unidirectional) | **না** — শুধু **related** process (একই পূর্বপুরুষ, যেমন parent-child বা sibling), কারণ fd `fork()`-এর মাধ্যমে inherit হয় (shell-এর `ls \| grep`-এ দুটি sibling) | Shell-এর `ls \| grep txt`; byte stream, kernel buffer (Linux-এ 64 KB) |
| **Named pipe / FIFO** (`mkfifo`) | একমুখী | **হ্যাঁ** — filesystem-এ একটি নাম আছে | একই machine-এ যেকোনো দুই process |
| **Message queue** | দুই দিক | হ্যাঁ | Message boundary বজায় থাকে, priority দেওয়া যায় |
| **Shared memory** | দুই দিক | হ্যাঁ | সবচেয়ে দ্রুত; সাথে semaphore লাগে |
| **Socket** | দুই দিক | হ্যাঁ | Unix domain socket (একই machine, দ্রুত) বা TCP/UDP (network-এর ওপারে) — Docker daemon, PostgreSQL local connection Unix socket ব্যবহার করে |
| **Signal** | একমুখী notification | হ্যাঁ | শুধু একটি সংখ্যা — প্রায় কোনো data বহন করে না (real-time signal `sigqueue()` দিয়ে একটি value নিতে পারে) |
| **Memory-mapped file** | দুই দিক | হ্যাঁ | `mmap(MAP_SHARED)` — file-ভিত্তিক shared memory |

```c
// Pipe: parent লেখে, child পড়ে
int fd[2];
pipe(fd);                         // fd[0] = read end, fd[1] = write end
if (fork() == 0) {
    close(fd[1]);                 // child লিখবে না
    char buf[32];
    read(fd[0], buf, sizeof buf);
} else {
    close(fd[0]);                 // parent পড়বে না
    write(fd[1], "hello", 6);
    close(fd[1]);                 // বন্ধ না করলে reader কখনো EOF পায় না
}
```

**Pipe-এর exam traps:**

* ব্যবহার না করা প্রান্ত **বন্ধ করতেই হবে** — write end খোলা থাকলে reader কখনো EOF পায় না, চিরকাল অপেক্ষা করে।
* Reader-বিহীন pipe-এ লিখলে writer **`SIGPIPE`** পায়।
* Pipe buffer পূর্ণ হলে `write()` block করে; খালি হলে `read()` block করে — নিজে নিজেই producer-consumer synchronization।

**Message passing-এর design প্রশ্ন:** **Blocking (synchronous)** send/receive — sender message পৌঁছানো পর্যন্ত অপেক্ষা করে; **non-blocking (asynchronous)** — সাথে সাথে ফিরে আসে। দুজনই blocking হলে একে **rendezvous** বলে। **Direct communication** (নির্দিষ্ট process-কে নাম ধরে পাঠানো) বনাম **indirect** (mailbox/port-এর মাধ্যমে)।

**Message buffer-এর ক্ষমতা (queue capacity):** **Zero capacity** — কোনো buffer নেই, sender receiver না নেওয়া পর্যন্ত block (rendezvous); **Bounded capacity** — n টি message পর্যন্ত, পূর্ণ হলে sender block; **Unbounded capacity** — sender কখনো block হয় না।

**Independent বনাম cooperating process:** যে process অন্য কারও দ্বারা প্রভাবিত হয় না ও কাউকে প্রভাবিত করে না — **independent**; data share করে বা একে অপরকে প্রভাবিত করে — **cooperating**। Cooperation-এর কারণ: **information sharing, computation speedup, modularity, convenience** — আর cooperating process-দের জন্যই IPC লাগে। Shared memory দিয়ে IPC-র classic উদাহরণ হলো **producer-consumer bounded buffer** (Synchronization chapter-এ semaphore solution)।

**RPC (Remote Procedure Call):** network-এর ওপারের machine-এর function এমনভাবে call করা যেন local function — client-এর **stub** argument-গুলো **marshal** (byte-এ রূপান্তর) করে message পাঠায়, server-এর stub unmarshal করে আসল function চালায় ও ফল ফেরত পাঠায়। আধুনিক উদাহরণ: **gRPC**, Java RMI। Data-র byte order (big/little endian) সামলাতে **XDR**-এর মতো machine-independent format ব্যবহৃত হয়।

**Interview point:** আধুনিক microservice-এ "IPC" মানে প্রায়ই network-এর ওপর message passing — HTTP/gRPC (socket) বা message broker (Kafka, RabbitMQ)। Browser (Chrome)-এর প্রতিটি tab আলাদা process, এবং তারা IPC দিয়ে browser process-এর সাথে কথা বলে — একটি tab crash করলে বাকিগুলো বাঁচে।
