---
sidebar_position: 1
title: 'OS Fundamentals'
---


## 1. What is an Operating System, and what are its main functions?

```mermaid
flowchart TB
    Apps[Applications] --> API[System calls and OS services]
    API --> K[Kernel]
    K --> CPU[CPU scheduling]
    K --> M[Memory management]
    K --> IO[Devices and file systems]
```

**Operating System (OS)** হলো একটি **system software** যা **computer hardware এবং user/application software-এর মধ্যে মধ্যস্থতাকারী** হিসেবে কাজ করে। এটি computer-এর সকল hardware resource (যেমন CPU, memory, disk, I/O devices) পরিচালনা করে এবং application program-গুলোকে চলার জন্য একটি environment প্রদান করে।

সহজভাবে বললে, OS ছাড়া computer-এর hardware ব্যবহার করা, program চালানো, file manage করা বা user interaction করা খুব কঠিন হয়ে যেত।

### Main Functions of an Operating System

**i) Process Management:** OS বিভিন্ন **process** (running program) তৈরি, terminate, suspend, resume এবং schedule করে।
এটি নির্ধারণ করে **কোন process কখন CPU পাবে, কতক্ষণ পাবে**, এবং multiple process-এর মধ্যে CPU time ভাগ করে দেয়।

**Example:** আপনি যদি একই সাথে Chrome, VS Code এবং Spotify চালান, তাহলে OS CPU time তাদের মধ্যে ভাগ করে দেয়।

**ii) Memory Management:** OS **RAM**-কে বিভিন্ন process-এর মধ্যে বণ্টন করে এবং কোন process কত memory ব্যবহার করবে তা নিয়ন্ত্রণ করে।
এটি memory allocation, deallocation, virtual memory support এবং **memory protection/isolation** নিশ্চিত করে, যাতে একটি process অন্য process-এর memory-তে অবৈধভাবে access করতে না পারে।

**iii) File System Management:** OS file ও folder কীভাবে **store, organize, retrieve এবং manage** হবে তা নিয়ন্ত্রণ করে।
এটি file naming, directory structure, file permissions এবং storage allocation পরিচালনা করে।

**Example:** Windows-এ **NTFS** এবং Linux-এ **ext4** commonly ব্যবহৃত file system; তবে উভয় platform-ই আরও বিভিন্ন file system support করে।


**iv) Device / I/O Management:** OS বিভিন্ন hardware device যেমন keyboard, mouse, printer, disk, monitor ইত্যাদির সাথে যোগাযোগ পরিচালনা করে।
এ কাজের জন্য OS সাধারণত **device drivers** ব্যবহার করে।

**v) Security and Access Control:** OS user authentication, authorization, permission control এবং system resource protection নিশ্চিত করে।
এটি নির্ধারণ করে **কে কোন file, folder বা resource access করতে পারবে**।


**vi) User Interface:** OS user-এর সাথে interaction করার জন্য interface প্রদান করে।
এটি হতে পারে:

* **GUI (Graphical User Interface)** → যেমন Windows desktop
* **CLI (Command Line Interface)** → যেমন Linux terminal

**vii) System Call Interface:** Application program সরাসরি privileged hardware operation করতে পারে না। তাই OS একটি **system call interface** দেয়, যার মাধ্যমে application নিরাপদভাবে file, process, memory, network বা device-related service request করতে পারে।



### What are the two views of an OS, and what services does it provide?

**দুটি দৃষ্টিভঙ্গি (textbook):**

* **Resource allocator** — CPU time, memory, storage, I/O device-এর মতো সীমিত resource-এর জন্য বহু process-এর প্রতিযোগিতা; OS ন্যায্য ও দক্ষভাবে ভাগ করে দেয়।
* **Control program** — user program-এর execution নিয়ন্ত্রণ করে, যাতে ভুল বা অনুচিত ব্যবহার (অন্যের memory লেখা, device নষ্ট করা) না ঘটে।

**OS-এর দুটি লক্ষ্য:** **convenience** (ব্যবহার সহজ করা — বিশেষত personal computer-এ) ও **efficiency** (hardware-এর দক্ষ ব্যবহার — বিশেষত server/shared system-এ)। দুটি প্রায়ই পরস্পরবিরোধী।

**OS-এর services (user-এর সুবিধার জন্য):**

| Service | কাজ |
|---|---|
| User interface | CLI, GUI, touch, batch |
| Program execution | Program load করা, চালানো, স্বাভাবিক/অস্বাভাবিক শেষ সামলানো |
| I/O operations | User সরাসরি device ছোঁয় না, OS করে দেয় |
| File-system manipulation | File/directory তৈরি, পড়া, লেখা, মোছা, permission |
| Communication | Process-এর মধ্যে data আদান-প্রদান (shared memory, message passing) |
| Error detection | Hardware, I/O, program-এর error ধরা ও সামলানো |

**System-এর দক্ষতার জন্য:** resource allocation, **accounting** (কে কতটা resource ব্যবহার করল), **protection and security** (access নিয়ন্ত্রণ, authentication)।

### What is the difference between an OS and the kernel?

**Kernel** হলো Operating System-এর **core component**।
এটি system-এর hardware resources-এর উপর **low-level control** প্রদান করে এবং **CPU scheduling, memory management, device management, interrupt handling, system calls, এবং file system access**-এর মতো গুরুত্বপূর্ণ কাজ পরিচালনা করে। Kernel সাধারণত **kernel mode / privileged mode**-এ চলে।

অন্যদিকে, **Operating System (OS)** হলো একটি **সম্পূর্ণ system software package**, যার মধ্যে **kernel** ছাড়াও থাকে **system utilities, libraries, command-line tools, services, and sometimes GUI components**। অর্থাৎ, kernel হলো OS-এর কেন্দ্রীয় অংশ, কিন্তু **OS শুধু kernel নয়**—এটি user এবং application-এর জন্য একটি complete working environment প্রদান করে।

উদাহরণস্বরূপ:

* **Linux** technically একটি **kernel**
* **Ubuntu, Fedora, Debian** হলো complete **operating systems / Linux distributions**, যেখানে Linux kernel-এর সাথে shell, package manager, libraries, utilities, এবং অন্যান্য software components যুক্ত থাকে


#### OS vs Kernel Comparison

| বিষয়             | Kernel                                                              | Operating System (OS)                                        |
| ---------------- | ------------------------------------------------------------------- | ------------------------------------------------------------ |
| সংজ্ঞা           | OS-এর core component                                                | Kernel + system utilities + libraries + services + interface |
| মূল কাজ          | Hardware resource control, scheduling, memory, device, system calls | User/application-কে complete environment ও services প্রদান   |
| Hardware access  | সরাসরি low-level access                                             | সাধারণত kernel-এর মাধ্যমে hardware ব্যবহার করে               |
| User interaction | সরাসরি user interaction নেই                                         | CLI/GUI বা অন্যান্য interface দিতে পারে                      |
| Mode             | Kernel mode / privileged mode                                       | Kernel + user-space components নিয়ে গঠিত                     |
| উদাহরণ           | Linux kernel, Windows NT kernel, XNU kernel                         | Ubuntu, Fedora, Windows 11, macOS                            |



### What is the difference between an operating system and a hypervisor?

**Operating System (OS)** হলো এমন একটি system software যা **user এবং application program-কে একটি usable computing environment** প্রদান করে। এটি process management, memory management, file system, device management, security, এবং user interface-এর মতো কাজ করে।

অন্যদিকে, **Hypervisor** হলো একটি **virtualization layer/software** যার কাজ হলো **একটি physical machine-এর hardware resources virtualize করে multiple virtual machines (VMs) তৈরি ও চালানো**। প্রতিটি VM-এর মধ্যে আলাদা **guest operating system** চলতে পারে।

সহজভাবে বললে:

* **OS** একটি computer system-কে **একজন user বা application-এর জন্য ব্যবহারযোগ্য** করে
* **Hypervisor** একটি physical machine-কে **একাধিক virtual computer-এ ভাগ করে**


#### Types of Hypervisors

**i) Type 1 Hypervisor (Bare-metal):** এগুলো **সরাসরি hardware-এর উপর** চলে।
এরা high performance এবং enterprise/data-center environment-এ বেশি ব্যবহৃত হয়।

**Examples:**

* VMware ESXi
* Microsoft Hyper-V
* Xen

> **Note:** Hyper-V Windows-এর সাথে tightly integrated হলেও architecture অনুযায়ী এটি সাধারণত Type 1 / bare-metal hypervisor হিসেবে ধরা হয়।


**ii) Type 2 Hypervisor (Hosted):** এগুলো **একটি existing OS-এর উপর application হিসেবে** চলে।
সাধারণত development, testing, learning, বা personal virtualization-এর জন্য ব্যবহৃত হয়।

**Examples:**

* Oracle VirtualBox
* VMware Workstation
* VMware Fusion / Parallels Desktop


#### OS vs Hypervisor Comparison

| বিষয়             | Operating System (OS)                                     | Hypervisor                                                              |
| ---------------- | --------------------------------------------------------- | ----------------------------------------------------------------------- |
| মূল উদ্দেশ্য     | User/application-কে computing environment দেওয়া           | Multiple virtual machines চালানো                                        |
| প্রধান কাজ       | Process, memory, file system, device, security management | Hardware virtualization, VM creation, isolation, resource sharing       |
| কার জন্য কাজ করে | End user এবং applications                                 | Guest OS / virtual machines                                             |
| Hardware access  | Kernel ও drivers-এর মাধ্যমে hardware manage করে           | Physical hardware-কে abstract/virtualize করে VM-কে virtual hardware দেয় |
| Output           | একটি usable computer environment                          | একাধিক virtual computer environment                                     |
| উদাহরণ           | Windows, Ubuntu, macOS                                    | VMware ESXi, Xen, Hyper-V, VirtualBox                                   |


ধরুন একটি **বাস্তব building** আছে।

* **Operating System** হলো সেই building-এর **ভিতরের management system**, যা একটি company-র কর্মীদের কাজ করার environment দেয়।
* **Hypervisor** হলো এমন একটি system, যা **একটি বড় building-কে একাধিক independent office space-এ ভাগ করে**, যাতে প্রতিটি office-এ আলাদা company কাজ করতে পারে।

অর্থাৎ:

* **OS একটি OS instance-এর process, memory, device ও অন্যান্য resource manage করে**
* **Hypervisor একাধিক VM এবং তাদের virtual hardware resource manage করে**


## 2. What are the different types of operating systems?

```mermaid
flowchart TB
    OS[Operating systems] --> B[Batch]
    OS --> T[Time-sharing]
    OS --> D[Distributed]
    OS --> N[Network]
    OS --> R[Real-time]
    OS --> E[Embedded]
```
Operating System (OS) বিভিন্ন ধরনের হতে পারে, এবং প্রতিটি ধরনের OS একটি নির্দিষ্ট computing environment বা requirement-এর জন্য তৈরি করা হয়।
কিছু OS **single user system**-এর জন্য, কিছু **multiple users/processes** handle করার জন্য, কিছু **real-time control system**-এর জন্য, আবার কিছু **embedded devices**-এর জন্য ব্যবহৃত হয়।

সাধারণভাবে গুরুত্বপূর্ণ OS types হলো:

* **Batch Operating System**
* **Time-Sharing Operating System**
* **Distributed Operating System**
* **Network Operating System**
* **Real-Time Operating System (RTOS)**
* **Embedded Operating System**


### What distinguishes batch, time-sharing, distributed, real-time, and embedded operating systems?

এখানে প্রতিটি OS type-এর **purpose, working style, এবং key distinction** বোঝা গুরুত্বপূর্ণ।


**i) Batch Operating System**: **Batch OS** এমন একটি operating system যেখানে user-এর job বা task-গুলো **একত্রে batch আকারে collect** করা হয়, তারপর **একটার পর একটা automatically execute** করা হয় — সাধারণত **direct user interaction ছাড়াই**।

**How it works**

* User job submit করে
* OS job-গুলোকে group/batch করে
* তারপর job-গুলো **একটির পর একটি (sequentially)** চালানো হয় — simple batch system এক সময়ে একটি job চালায়; একাধিক job memory-তে রেখে overlap করানো হলো **multiprogramming** (আলাদা ধারণা, নিচে দেখুন)
* execution চলাকালীন user সাধারণত interact করতে পারে না

**Key Characteristics**

* **Direct user interaction নেই**
* **Similar jobs একসাথে process করা যায়**
* Throughput ভালো হতে পারে
* Response time সাধারণত slow

**Example Use Cases**

* payroll processing
* bank statement generation
* large report generation
* billing system

ধরুন একটি company মাসের শেষে 10,000 employee-র salary generate করবে।
সব employee data একসাথে batch হিসেবে দিয়ে system salary slip তৈরি করল — এটাই batch processing।


**ii) Time-Sharing Operating System**: **Time-sharing OS** এমন একটি OS যেখানে **একাধিক user বা process** একই system ব্যবহার করতে পারে, এবং CPU time-কে ছোট ছোট **time slice**-এ ভাগ করে প্রত্যেক process/user-কে পালাক্রমে দেওয়া হয়।

**How it works**

* CPU একটি process-কে অল্প সময় দেয়
* তারপর দ্রুত context switch করে অন্য process-এ যায়
* ফলে সবাই মনে করে system যেন একই সাথে কাজ করছে

**Key Characteristics**

* **Interactive system**
* Multiple users/processes support করে
* Fast response time
* CPU sharing-এর জন্য scheduling ব্যবহার করে
* Fairness ও responsiveness গুরুত্বপূর্ণ

**Example Use Cases**

* multi-user Unix systems
* terminal-based shared servers
* modern desktop OS conceptually time-sharing behavior ব্যবহার করে

একটি university server-এ একাধিক student একই সাথে login করে program run করছে।
OS CPU time slice দিয়ে সবাইকে service দিচ্ছে — এটাই time-sharing।


**iii) Distributed Operating System**: **Distributed OS** এমন একটি OS যেখানে **একাধিক independent computer/machine** একসাথে কাজ করে কিন্তু user-এর কাছে পুরো system-টিকে **একটি single unified system** হিসেবে উপস্থাপন করা হয়।

**How it works**

* multiple computers network দিয়ে connected থাকে
* কাজ, data, computation বিভিন্ন machine-এ distribute করা হয়
* user অনেক সময় বুঝতেই পারে না কোন machine আসলে task execute করছে

**Key Characteristics**

* Multiple computers একসাথে resource share করে
* System looks like **one integrated system**
* load sharing / parallel processing support করতে পারে
* transparency গুরুত্বপূর্ণ (location transparency, access transparency)

**Example Systems / Concepts**

* **Amoeba**
* **Sprite**
* **LOCUS**
* research/educational distributed OS বা single-system-image cluster environments

ধরুন 5টি computer মিলে একটি বড় computation করছে, কিন্তু user-এর কাছে মনে হচ্ছে যেন একটাই system কাজ করছে — এটাই distributed OS-এর idea। তবে মনে রাখতে হবে, **সব distributed system বা cloud platform Distributed OS নয়**; Distributed OS সাধারণত user-এর কাছে single-system image দেওয়ার চেষ্টা করে।


**iv) Real-Time Operating System (RTOS)**: **Real-Time Operating System (RTOS)** এমন একটি OS যা **নির্দিষ্ট সময়সীমার মধ্যে (deadline-এর মধ্যে)** response দিতে designed।
এখানে শুধু “correct result” দিলেই হবে না — **ঠিক সময়ে result দিতে হবে**।

**Why it is different**

Normal OS-এ performance গুরুত্বপূর্ণ,
কিন্তু RTOS-এ **timing guarantee / predictability** সবচেয়ে গুরুত্বপূর্ণ।

**Key Characteristics**

* Deterministic behavior
* Very fast interrupt response
* predictable scheduling
* deadline-sensitive task execution
* low latency

**Types of Real-Time Requirements**

**a) Hard Real-Time**

Deadline miss করা **একেবারেই acceptable না**।

**Example use cases:**

* aircraft control system
* pacemaker
* industrial safety system

**b) Soft Real-Time**

Deadline miss করা ideally হওয়া উচিত না, কিন্তু মাঝে মাঝে হলে system পুরোপুরি fail করে না।

**Example workloads:**

* video/audio streaming
* interactive multimedia
* কিছু latency-sensitive online gaming workload

> এগুলো soft real-time **workload-এর উদাহরণ**; এগুলো যে operating system-এ চলে, সেটি অবশ্যই RTOS হতে হবে—এমন নয়।

একটি car airbag system crash detect করে milliseconds-এর মধ্যে deploy না করলে result useless।
এখানে **correctness + timing** দুটোই জরুরি — তাই RTOS দরকার।


**v) Embedded Operating System**: **Embedded OS** হলো এমন OS যা **embedded systems / dedicated devices**-এ ব্যবহারের জন্য তৈরি।
এগুলো প্রধানত **dedicated device বা নির্দিষ্ট কাজের জন্য optimized**; তবে embedded system-এ Linux-এর মতো general-purpose OS-এর customized version-ও ব্যবহৃত হতে পারে।

* microwave oven
* smart TV
* router
* washing machine
* ATM
* car infotainment/control system
* IoT devices
* medical devices

**Key Characteristics**

* Small and lightweight
* low memory usage
* low power consumption
* device-specific
* often highly reliable
* কখনও real-time features-ও থাকতে পারে



### What is the difference between multiprogramming, multitasking, and multiprocessing?

MCQ-তে সবচেয়ে বেশি গুলিয়ে ফেলা তিনটি শব্দ:

| শব্দ | সংজ্ঞা | লক্ষ্য | মূল mechanism |
|---|---|---|---|
| **Multiprogramming** | একাধিক job একসাথে memory-তে; একটি I/O-র জন্য অপেক্ষা করলে CPU অন্যটিতে যায় | **CPU utilization সর্বোচ্চ** — CPU কখনো অলস নয় | Job switch শুধু I/O/wait-এ (preemption নেই) |
| **Multitasking (time-sharing)** | Multiprogramming-এর **logical extension** — CPU খুব ঘন ঘন (time slice) process বদলায় | **Response time কমানো** — প্রতিটি user মনে করে computer শুধু তার | Timer interrupt + preemptive scheduling |
| **Multiprocessing** | একাধিক **CPU/core** — সত্যিকারের parallel execution | **Throughput** ও reliability বাড়ানো | একাধিক processor |

**Multiprocessing-এর দুই ধরন:**

* **SMP (Symmetric):** প্রতিটি processor সমান — সবাই OS-এর কাজ ও user কাজ করে; আধুনিক সব system।
* **AMP (Asymmetric):** একটি **master** processor সব নিয়ন্ত্রণ করে, বাকিরা (slave) নির্দিষ্ট কাজ করে।

**Batch system-এর দুর্বলতা:** user-এর সাথে কোনো interaction নেই; I/O চলাকালীন CPU অলস থাকে (multiprogramming-এর আগে); debug কঠিন — ফল পেতে অনেক দেরি। **Spooling** (Simultaneous Peripheral Operations On-Line): ধীর device-এর (printer) কাজ আগে disk-এ জমা রেখে পরে পাঠানো, যাতে CPU ধীর device-এর জন্য অপেক্ষা না করে — print queue এর আধুনিক উদাহরণ।

**Real-time OS-এর উদাহরণ:** VxWorks (Mars rover), FreeRTOS (microcontroller), QNX (গাড়ির system)। **Distributed system-এর সুবিধা:** resource sharing, computation speedup, reliability (একটি node fail করলেও চলে), communication।

### How does a network OS differ from a distributed OS?

এটা খুব common interview question, কারণ **Network OS** আর **Distributed OS** দেখতে কাছাকাছি মনে হলেও conceptually আলাদা।

**Network Operating System (NOS)**
**Network OS** এমন একটি operating system যা **একাধিক computer-কে network-এর মাধ্যমে connect করে resource sharing** (যেমন file sharing, printer sharing, remote login, centralized user management) করার সুবিধা দেয়।
কিন্তু এখানে প্রতিটি machine **নিজের আলাদা identity** বজায় রাখে।

অর্থাৎ:

* প্রতিটি computer আলাদা system
* user জানে সে কোন machine ব্যবহার করছে
* network-এর মাধ্যমে resource share করা হয়

**Example Features**

* file sharing
* printer sharing
* user authentication over network
* remote access
* server-client resource management

**Examples**

* Windows Server
* traditional Unix/Linux network server setups
* NetWare (historically)


**Distributed Operating System (again, key idea)**

Distributed OS-এ multiple machines **মিলে user-এর কাছে single system image** দেওয়ার চেষ্টা করে।

অর্থাৎ:

* user ideally বুঝবে না resource কোন machine-এ আছে
* system একক OS-এর মতো behave করে
* workload, resource, execution distributed হতে পারে


#### Core Difference: Network OS vs Distributed OS

**Network OS**

* একাধিক computer **network-এর মাধ্যমে connected**
* কিন্তু প্রতিটি computer **আলাদা machine হিসেবেই visible**
* user জানে কোন server-এ login করেছে, কোন machine থেকে file নিচ্ছে
* resource sharing আছে, কিন্তু **single-system illusion নেই**

**Distributed OS**

* একাধিক computer মিলে **একটি unified system** হিসেবে কাজ করে
* user ideally বুঝতে পারে না কোন machine task execute করছে
* system transparency বেশি
* distributed resource management built-in


**Example to Understand the Difference**

**Network OS Example**

ধরুন office-এ 5টা computer আছে এবং একটি file server আছে।
আপনি জানেন:

* file server-এর নাম কী
* printer server আলাদা
* database server আলাদা
  আপনি specific server-এ connect করছেন।
  এটা **Network OS style** environment।

**Distributed OS Example**

ধরুন 5টা computer মিলে একটি system তৈরি করেছে, আর আপনি শুধু job submit করছেন।
কোন machine কাজ করল, কোথায় file store হলো — এগুলো আপনার জানার দরকার নেই।
System নিজেই সব manage করছে।
এটা **Distributed OS style** idea।


| বিষয়             | Network OS                                | Distributed OS                              |
| ---------------- | ----------------------------------------- | ------------------------------------------- |
| System view      | Multiple connected but separate computers | Multiple computers appear as one system     |
| User awareness   | User জানে কোন machine/server ব্যবহার করছে | User ideally জানে না কোন machine task করছে  |
| Resource sharing | Network-এর মাধ্যমে resource share হয়      | Resource management system-wide integrated  |
| Transparency     | কম                                        | বেশি                                        |
| Administration   | Machine/server ভিত্তিক                    | More unified / coordinated                  |
| Goal             | Network resource sharing                  | Single-system image + distributed computing |
| Example concept  | File server, printer server, login server | Cluster acting like one logical system      |


## 3. What is the difference between a monolithic kernel and a microkernel?

```mermaid
flowchart TB
    subgraph Monolithic
        MK[Kernel space: scheduler, memory, drivers, file system]
    end
    subgraph Microkernel
        Mic[Kernel: scheduling, IPC, basic memory] --> S[User-space services]
    end
```

Monolithic kernel এবং microkernel হলো **operating system kernel design-এর দুটি ভিন্ন architectural approach**।
দুটোর মূল পার্থক্য হলো — **OS-এর কোন কোন service kernel space-এ থাকবে, আর কোনগুলো user space-এ চলবে**।


**Monolithic kernel** এমন একটি kernel architecture যেখানে **অধিকাংশ core OS services**—যেমন process management, memory management, file system, networking, এবং অনেক device driver—**kernel space**-এ চলে।

অর্থাৎ, OS-এর বড় অংশ **একই privileged address space**-এ execute করে।

এখানে design philosophy হলো:
**“বেশিরভাগ system service kernel-এর ভেতরেই রাখো, যাতে তারা দ্রুত communicate করতে পারে।”**

**How it works**

* kernel-এর component-গুলো একই address space-এ থাকে
* তারা সাধারণত **direct function call**-এর মাধ্যমে communicate করতে পারে
* এজন্য performance সাধারণত ভালো হয়
* modern monolithic kernel-এ **loadable kernel modules**-ও থাকতে পারে, কিন্তু সেগুলোও kernel space-এ চলে

**Advantages**

* **High performance** — direct communication, কম IPC overhead
* Efficient system call handling
* file system, drivers, memory manager, scheduler—সব কাছাকাছি integrated

**Disadvantages**

* kernel বড় হয়ে যায়
* debugging কঠিন হতে পারে
* **একটি faulty kernel-mode driver বা subsystem পুরো system crash করাতে পারে**
* attack surface বড় হতে পারে

**Examples**

* **Linux**
* **FreeBSD / OpenBSD / NetBSD**
* traditional **Unix-like monolithic kernels**

**Microkernel**

**Microkernel** এমন একটি kernel architecture যেখানে kernel-কে যতটা সম্ভব **ছোট** রাখা হয়।
Kernel-এ শুধু **সবচেয়ে জরুরি low-level mechanisms** রাখা হয়, আর বাকি service-গুলো **user-space processes/servers** হিসেবে চালানো হয়।

Microkernel-এ সাধারণত থাকে:

* **IPC (Inter-Process Communication)**
* **basic scheduling / thread management**
* **low-level memory or address-space management**
* **basic interrupt / hardware control**

আর যেগুলো user space-এ যেতে পারে:

* file system service
* network stack
* device drivers
* window system / other OS services



এখানে philosophy হলো:
**“Kernel-এ শুধু essential mechanism রাখো, আর policy/service-গুলো user space-এ সরিয়ে দাও।”**

**How it works**

* application বা service অন্য service-এর সাথে **message passing / IPC** দিয়ে কথা বলে
* kernel এই communication coordinate করে
* services আলাদা process হিসেবে চলতে পারে

**Advantages**

* **Better isolation** — একটি service crash করলে পুরো kernel নাও crash করতে পারে
* **Improved reliability**
* **Better modularity**
* security auditing তুলনামূলক সহজ হতে পারে
* কিছু service restart করা সহজ হতে পারে

**Disadvantages**

* **IPC/message passing overhead**
* extra context switch লাগতে পারে
* implementation design অনেক সময় জটিল হয়
* historically কিছু microkernel system performance penalty ভুগেছে

**Examples**

* **MINIX 3**
* **QNX**
* **seL4**
* **L4 family**
* **Mach** (historically important microkernel)


#### Monolithic vs Microkernel Comparison

| বৈশিষ্ট্য               | Monolithic Kernel                                            | Microkernel                                                      |
| ----------------------- | ------------------------------------------------------------ | ---------------------------------------------------------------- |
| Kernel size             | তুলনামূলক বড়                                                 | তুলনামূলক ছোট                                                    |
| কোথায় services চলে      | বেশিরভাগ service kernel space-এ                              | শুধুমাত্র minimal core kernel space-এ; অনেক service user space-এ |
| Communication           | direct function call / internal kernel calls                 | IPC / message passing                                            |
| Performance             | সাধারণত দ্রুত                                                | IPC/context-switch overhead-এর কারণে তুলনামূলক ধীর হতে পারে      |
| Reliability             | একটি faulty kernel component পুরো system-কে affect করতে পারে | একটি user-space service crash হলেও kernel টিকে থাকতে পারে        |
| Security / isolation    | কম isolation                                                 | বেশি isolation                                                   |
| Fault isolation         | kernel component-গুলোর মধ্যে তুলনামূলক কম                   | user-space service-গুলোর মধ্যে তুলনামূলক বেশি                    |
| Debugging / maintenance | kernel-level debugging কঠিন হতে পারে                         | service isolation-এর কারণে কিছু ক্ষেত্রে সহজ                     |

### What other OS structures exist (layered and modular)?

| Structure | ধারণা | সুবিধা | অসুবিধা |
|---|---|---|---|
| **Simple / monolithic** | সব kernel service একটি বড় program-এ | দ্রুত (function call) | একটি bug-এ পুরো kernel crash, বড় হলে maintain কঠিন |
| **Layered** | OS-কে স্তরে ভাগ: layer 0 = hardware, সর্বোচ্চ = user interface; প্রতিটি layer শুধু নিচের layer ব্যবহার করে | Debug ও verify সহজ — এক layer করে পরীক্ষা | Layer সাজানো কঠিন (কে কার নিচে?), প্রতিটি স্তর পার হওয়ায় ধীর |
| **Microkernel** | Kernel-এ শুধু ন্যূনতম (IPC, scheduling, basic memory); বাকি service (file system, driver) **user space-এ process হিসেবে** | Reliable, secure, extend সহজ | IPC overhead — client ও server সরাসরি কথা বলে না, kernel-এর message passing দিয়ে বলে |
| **Modular (LKM)** | Core kernel + runtime-এ load/unload করা যায় এমন **loadable kernel module** (driver, file system) | Monolithic-এর speed + flexibility; reboot ছাড়া নতুন driver | Module-ও kernel mode-এ চলে — buggy module পুরো kernel ফেলে দিতে পারে |

**বাস্তবে:** Linux = monolithic + loadable module (`lsmod`, `modprobe`); Windows ও macOS = hybrid। Microkernel-এর বাস্তব উদাহরণ: QNX, MINIX 3, seL4।

### What is a hybrid kernel, and can you name examples?

**Hybrid kernel** হলো এমন একটি kernel architecture যা **monolithic kernel** এবং **microkernel**—এই দুই design philosophy-এর কিছু বৈশিষ্ট্য একসাথে ব্যবহার করার চেষ্টা করে।
এর মূল লক্ষ্য হলো **microkernel-এর modularity / separation-এর কিছু সুবিধা** রাখা, কিন্তু **monolithic kernel-এর performance**-ও যতটা সম্ভব বজায় রাখা।

সহজভাবে বললে:

* **Microkernel** চায় kernel-কে খুব ছোট রাখতে এবং অনেক service user space-এ চালাতে
* **Monolithic kernel** চায় অধিকাংশ service kernel space-এ রেখে performance বাড়াতে
* **Hybrid kernel** এই দুইয়ের মধ্যে একটি **বাস্তবমুখী সমঝোতা** করার চেষ্টা করে


**Hybrid kernel-এর মূল ধারণা:**
Hybrid kernel-এ সাধারণত microkernel-এর কিছু idea—যেমন **layered structure, modularity, কিছু message-based interaction, subsystem separation**—ব্যবহার করা হয়।
কিন্তু pure microkernel-এর মতো সব service user space-এ পাঠানো হয় না; performance-critical বা tightly integrated অনেক service **kernel space-এই** রাখা হয়।

ফলে hybrid kernel-এ:

* কিছু design decision microkernel-inspired
* কিন্তু implementation অনেক ক্ষেত্রে monolithic-style kernel-space execution ব্যবহার করে

**Examples**

* **Windows NT kernel** — Windows-এর kernel family; সাধারণত hybrid kernel হিসেবে classify করা হয়
* **XNU kernel** — macOS/iOS-এর kernel; Mach microkernel ideas + BSD components + I/O Kit মিলিয়ে তৈরি

> **Note:** “Hybrid kernel” classification কিছু ক্ষেত্রে debated, কারণ real-world kernels pure textbook category-তে সবসময় perfectly fit করে না।


### What are the performance and reliability trade-offs between monolithic and microkernel designs?

এখানে মূল প্রশ্ন হলো:
**“Speed বেশি চাই, নাকি isolation ও reliability বেশি চাই?”**
বাস্তবে উত্তরটা সবসময় black-and-white না; বরং এটি **trade-off**।


**Monolithic kernel কেন দ্রুত হতে পারে**

Monolithic kernel-এ file system, scheduler, memory manager, networking, driver—এগুলো সাধারণত **একই kernel address space**-এ থাকে।
তাই component-গুলোর মধ্যে communication **direct function call** বা internal kernel call-এর মাধ্যমে হতে পারে। এতে:

* IPC overhead কম
* extra user↔kernel switching কম
* data path ছোট হতে পারে

ফলে performance সাধারণত ভালো হয়।


**Microkernel-এ overhead কেন হতে পারে**

Microkernel-এ file system server, driver, networking service ইত্যাদি **user space**-এ থাকলে, একটি কাজ সম্পন্ন করতে application ↔ kernel ↔ service ↔ kernel ↔ application ধরনের communication লাগতে পারে।
এতে:

* extra IPC/message passing
* additional context switching
* scheduling overhead
* কিছু workload-এ cache/TLB impact

— এগুলোর কারণে performance cost আসতে পারে।


**Monolithic kernel-এর downside**
যেহেতু অনেক subsystem ও driver **kernel mode**-এ চলে, তাই একটি buggy kernel-mode component পুরো system stability-কে affect করতে পারে।
যেমন:

* kernel panic
* BSOD
* full system hang

এর ঝুঁকি তুলনামূলক বেশি।


**Microkernel-এর advantage**
Microkernel-এ যদি file server, driver, network service ইত্যাদি user space-এ চলে, তাহলে একটি service crash করলেও **পুরো kernel crash নাও করতে পারে**।
এতে পাওয়া যায়:

* better fault isolation
* improved modularity
* কিছু ক্ষেত্রে service restart করা সহজ
* smaller trusted computing base

এই কারণেই microkernel-based design safety-critical ও embedded systems-এ আকর্ষণীয়।


#### Monolithic vs Microkernel Trade-off Table

| বিষয়                      | Monolithic Kernel                            | Microkernel                                           |
| ------------------------- | -------------------------------------------- | ----------------------------------------------------- |
| Performance               | সাধারণত দ্রুত                                | IPC/context-switch overhead থাকতে পারে                |
| Communication             | direct kernel-space calls                    | message passing / IPC                                 |
| Reliability               | kernel-mode bug পুরো system affect করতে পারে | better isolation; service failure সীমাবদ্ধ রাখা সম্ভব |
| Privileged TCB / attack surface | তুলনামূলক বড়                            | minimal trusted core-এর কারণে তুলনামূলক ছোট           |
| Fault isolation           | kernel component-গুলোর মধ্যে কম              | user-space service-গুলোর মধ্যে বেশি                   |
| Debugging / maintenance   | kernel debugging কঠিন হতে পারে               | user-space services-এর কারণে কিছু ক্ষেত্রে সহজ        |


**Where does hybrid kernel fit?**

Hybrid kernel সাধারণত এই দুই design-এর **মাঝামাঝি একটি practical position** নেয়:

* pure microkernel-এর মতো সব service user space-এ পাঠায় না
* pure monolithic-এর মতো সবকিছুও একভাবে treat করে না
* performance-critical অংশ kernel space-এ রাখতে পারে
* কিছু architectural modularity বজায় রাখে

তাই hybrid kernel-কে বলা যায় **performance এবং structural modularity-এর মধ্যে compromise-oriented design**।




## 4. What is the difference between user mode and kernel mode?

```mermaid
sequenceDiagram
    participant U as User process
    participant K as Kernel
    participant H as Hardware
    U->>K: system call (trap)
    K->>H: privileged operation
    H-->>K: result
    K-->>U: return to user mode
    H->>K: hardware interrupt (asynchronous, e.g. disk done)
```

Modern operating system সাধারণত CPU-এর available privilege level থেকে প্রধানত **দুই ধরনের execution mode** ব্যবহার করে:

* **User Mode**
* **Kernel Mode**

CPU architecture-এ আরও privilege level থাকতে পারে—যেমন x86-এর rings বা ARM-এর exception levels—তবে সাধারণ application বনাম OS kernel বোঝাতে user mode এবং kernel mode-ই মূল distinction।

এই mode দুটির মূল উদ্দেশ্য হলো **system security, stability, এবং protection** নিশ্চিত করা।
সব program-কে যদি hardware এবং memory-তে unrestricted access দেওয়া হতো, তাহলে একটি buggy program বা malicious program পুরো system crash করাতে পারত।
এই কারণেই CPU privilege level ব্যবহার করে কিছু operation শুধু **kernel**-এর জন্য reserve করে রাখে।


**User mode** হলো সেই execution mode যেখানে **সাধারণ application program** চলে।
যেমন: **Chrome, VS Code, Spotify, browser tab-এর process**।

এই mode-এ চলা process-গুলোর **ক্ষমতা সীমিত** থাকে।
এরা সরাসরি critical hardware operation বা sensitive system resource access করতে পারে না।

**User Mode-এর বৈশিষ্ট্য**

* privileged instruction execute করতে পারে না
* সরাসরি hardware control করতে পারে না
* kernel memory access করতে পারে না
* অন্য process-এর protected memory-তে ঢুকতে পারে না
* system resource access করতে হলে OS-এর কাছে request করতে হয়

অর্থাৎ, user mode-এ program **restricted environment**-এ চলে।


**Kernel mode** হলো CPU-এর **privileged / supervisor mode**, যেখানে operating system-এর **kernel** এবং kernel-level components execute করে।

এই mode-এ code-এর পূর্ণ ক্ষমতা থাকে:

* hardware access করতে পারে
* privileged instruction execute করতে পারে
* page table modify করতে পারে
* interrupts handle করতে পারে
* device control করতে পারে
* process scheduling করতে পারে
* memory management করতে পারে

**Kernel Mode-এ কী কী চলে?**

* OS kernel
* scheduler
* memory manager
* file system core
* interrupt handler
* many device drivers
* system call handler

অর্থাৎ, kernel mode হলো **full-privilege execution environment**।


| বিষয়                   | User Mode                                 | Kernel Mode                                         |
| ---------------------- | ----------------------------------------- | --------------------------------------------------- |
| Privilege level        | কম                                        | সর্বোচ্চ                                            |
| কে চলে                 | Applications, user programs               | OS kernel, core services, many drivers              |
| Hardware access        | সরাসরি না                                 | হ্যাঁ                                               |
| Privileged instruction | execute করতে পারে না                      | পারে                                                |
| Memory access          | নিজের allowed memory পর্যন্ত সীমাবদ্ধ     | protected kernel resource এবং mapped system memory access করতে পারে |
| Risk                   | crash হলেও সাধারণত সেই process-এ সীমাবদ্ধ | bug হলে পুরো system crash হতে পারে                  |
| Purpose                | safety, isolation, app execution          | resource management, hardware control               |


**যদি user program-কে full privilege দেওয়া হতো তাহলে কী হতো?**

একটি সাধারণ app তখন:

* disk controller-এ ইচ্ছামতো command পাঠাতে পারত
* kernel memory overwrite করতে পারত
* অন্য process-এর data পড়ে ফেলতে পারত
* CPU interrupt disable করতে পারত
* system crash করাতে পারত

এই ঝুঁকি এড়াতে OS বলে:

> “Applications user mode-এ চলবে; sensitive কাজ করতে হলে kernel-এর সাহায্য নিতে হবে।”


**Mode bit:** hardware-এর একটি bit বর্তমান mode বোঝায় — **0 = kernel mode, 1 = user mode** (textbook convention)।

* System **kernel mode-এ boot হয়**; OS load হওয়ার পর user program চালানোর আগে mode bit 1 করে।
* যেকোনো **trap বা interrupt** এলে hardware স্বয়ংক্রিয়ভাবে mode bit **0** করে; OS user program-এ control ফেরত দেওয়ার আগে আবার **1** করে।
* Mode bit বদলানোর instruction নিজেই **privileged** — user program নিজেকে kernel mode-এ নিতে পারে না।

**Timer — CPU-র নিয়ন্ত্রণ OS-এর হাতে রাখা:** একটি user program infinite loop-এ পড়লে বা system call না করলে OS কখনো control ফিরে পেত না। তাই OS user program-কে CPU দেওয়ার আগে একটি **timer** সেট করে; সময় শেষ হলে timer interrupt আসে এবং OS আবার control পায় (এর ওপরই preemptive scheduling দাঁড়িয়ে)। Timer সেট করার instruction-ও privileged।

### How does the CPU switch between user mode and kernel mode?

CPU নিজে থেকে randomভাবে mode switch করে না।
সাধারণত **নির্দিষ্ট event** ঘটলে CPU **user mode থেকে kernel mode-এ** যায়।

এই switching-এর সবচেয়ে common কারণ হলো:

1. **System call**
2. **Interrupt**
3. **Exception / Trap / Fault**

**System Call-এর মাধ্যমে switch**
যখন একটি user program এমন কিছু করতে চায় যা privileged — যেমন:

* file open করা
* network socket তৈরি করা
* OS-এর কাছ থেকে নতুন memory mapping/request করা (`mmap`, `brk`-এর মতো system call বা `VirtualAlloc`-এর মতো OS API)
* process create করা
* disk থেকে data পড়া

তখন program সরাসরি hardware access করতে পারে না।
এর বদলে সে **system call** করে।

1. Application user mode-এ চলছে
2. সে `read()`, `write()`, `open()`, `fork()` ইত্যাদি system call invoke করল
3. CPU একটি special trap/syscall instruction-এর মাধ্যমে **kernel mode-এ switch** করল
4. control OS kernel-এর system call handler-এ গেল
5. kernel requested কাজ করল
6. result প্রস্তুত হলে CPU আবার **user mode-এ ফিরে** application-এ control দিল


**Interrupt-এর মাধ্যমে switch**

ধরুন একটি disk I/O operation চলছিল।
ডিস্ক কাজ শেষ হলে hardware CPU-কে **interrupt** পাঠায়।

তখন:

1. CPU বর্তমানে হয়তো user-mode process চালাচ্ছে
2. interrupt এলে CPU current execution pause করে
3. kernel mode-এ switch করে
4. interrupt handler execute করে
5. কাজ শেষে CPU আগের process-এ ফিরতে পারে, অথবা scheduler প্রয়োজন মনে করলে অন্য ready process/thread চালাতে পারে

**Exception / Fault-এর মাধ্যমে switch**

যদি program-এর কোনো instruction এমন অবস্থা তৈরি করে যা kernel-কে সামলাতে হয়, যেমন:

* divide by zero
* invalid memory access
* page fault (এটি **error নয়** — demand paging-এ স্বাভাবিক ও recoverable: kernel page এনে একই instruction আবার চালায়; শুধু invalid address-এ process বন্ধ হয়)
* illegal instruction

তাহলে CPU exception generate করে।
এর ফলে control kernel-এ যায়, কারণ kernel-কে decide করতে হবে কী করা হবে।


**User Mode → Kernel Mode switch-এর step-by-step internal idea**

যখন user mode থেকে kernel mode-এ switch হয়, সাধারণত CPU/OS নিম্নোক্ত কাজগুলো করে:

1. current user process-এর execution state save করে

   * program counter / instruction pointer
   * registers
   * flags

2. CPU privilege level change করে

   * user mode → kernel mode

3. kernel stack-এ switch করতে পারে

4. predefined handler address-এ jump করে

   * system call handler / interrupt handler / exception handler

5. kernel requested কাজ সম্পন্ন করে

6. return-from-trap / return-from-interrupt instruction ব্যবহার করে আবার user mode-এ ফিরে যায়


#### User mode থেকে kernel mode-এ switch হলে কি সবসময় context switch হয়?

**না — সবসময় context switch হয় না।**

এখানে **দুটি আলাদা জিনিস** আছে:
**Mode switch**

শুধু CPU privilege level বদলালো:

* user mode → kernel mode → আবার user mode
  কিন্তু **একই process**-এর behalf-এ কাজ হচ্ছে।

**Context switch**

CPU এক process/thread থেকে অন্য process/thread-এ চলে গেল।

**Example:** 

`read()` system call করলে:

* আগে user mode
* তারপর kernel mode
* তারপর same process-এ ফিরে user mode

এখানে **mode switch হয়েছে**, কিন্তু **process context switch না-ও হতে পারে**।


### What happens if a user-mode process tries to execute a privileged instruction?

এটাই সবচেয়ে important protection behavior।

যদি একটি **user-mode process** privileged instruction execute করতে চায়, CPU সেটা **অনুমতি দেবে না**।
বরং CPU একটি **trap / exception / protection fault** generate করবে।

**কী ধরনের privileged instruction হতে পারে?**
যেমন:

* interrupt disable করা
* page table register modify করা
* I/O port-এ সরাসরি access করা
* CPU control register change করা
* memory management unit-এর sensitive setting বদলানো
* timer set করা
* mode bit বদলানো (kernel mode-এ যাওয়া)
* CPU halt করা


**তখন কী ঘটে step by step?**

ধরুন একটি user program privileged instruction execute করার চেষ্টা করল।

1. CPU দেখে instructionটি privileged
2. কিন্তু current mode হলো **user mode**
3. CPU instruction execute না করে **exception / trap** raise করে
4. CPU kernel mode-এ switch করে
5. OS exception handler control পায়
6. OS সাধারণত process-টিকে **terminate** করে বা signal/exception দেয়

---

## 5. What is a system call, how does it work, and what types exist?

**System call** হলো user program-এর জন্য kernel-এর service চাওয়ার **একমাত্র নিয়ন্ত্রিত দরজা** — OS-এর programming interface। Program সাধারণত সরাসরি system call করে না; **library wrapper** (C library `glibc`, Java runtime) ব্যবহার করে, যেটি ভেতরে system call করে।

```text
printf("hi\n") →  (buffer flush হলে) libc write() wrapper  →  syscall instruction  →  kernel sys_write()
   (user mode, library)                    (trap, mode bit = 0)      (kernel mode)
```

### How does a system call work step by step?

1. Program library function (যেমন `read()`) call করে।
2. Wrapper **system call number** একটি register-এ রাখে (প্রতিটি system call-এর একটি নম্বর — Linux x86-64-এ `read` = 0, `write` = 1) এবং argument অন্য register-এ।
3. Special instruction (`syscall` / `int 0x80` / `svc`) → **trap** → CPU kernel mode-এ যায়।
4. Kernel **system call table**-এ সেই নম্বর দিয়ে index করে সঠিক handler খুঁজে চালায়।
5. Handler argument যাচাই করে (user-এর দেওয়া pointer বৈধ কিনা — security-র জন্য জরুরি), কাজ করে।
6. Return value register-এ রেখে, mode bit 1 করে user mode-এ ফেরে। Error হলে সাধারণত −1 এবং `errno` সেট হয়।

**Parameter পাঠানোর তিনটি উপায়:**

| উপায় | কখন |
|---|---|
| **Register** | সবচেয়ে দ্রুত; কম parameter হলে (Linux প্রথম 6টি register-এ পাঠায়) |
| **Memory-তে block/table**, তার address register-এ | অনেক বা বড় parameter (Linux, Solaris) |
| **Stack** | Program push করে, OS pop করে |

### What are the types of system calls?

| Type | কাজ | Unix/Linux উদাহরণ | Windows উদাহরণ |
|---|---|---|---|
| **Process control** | Process তৈরি, শেষ, অপেক্ষা | `fork()`, `exec()`, `exit()`, `wait()` | `CreateProcess()`, `ExitProcess()` |
| **File management** | File খোলা, পড়া, লেখা, বন্ধ | `open()`, `read()`, `write()`, `close()` | `CreateFile()`, `ReadFile()` |
| **Device management** | Device নিয়ন্ত্রণ | `ioctl()`, `read()`, `write()` | `DeviceIoControl()` |
| **Information maintenance** | System/process তথ্য | `getpid()`, `alarm()`, `sleep()`, `time()` | `GetCurrentProcessId()` |
| **Communication** | IPC, network | `pipe()`, `shmget()`, `mmap()`, `socket()` | `CreatePipe()` |
| **Protection** | Permission | `chmod()`, `chown()`, `umask()` | `SetFileSecurity()` |

**Interview points:**

* System call **ব্যয়বহুল** (mode switch, cache/TLB প্রভাব) — তাই buffered I/O (একবারে অনেক data) ছোট ছোট অনেক `write()`-এর চেয়ে দ্রুত।
* `strace ls` দিয়ে একটি program কোন কোন system call করছে দেখা যায় — debugging-এ খুব কাজের।
* কিছু বারবার ডাকা call (`gettimeofday`) Linux-এ **vDSO** দিয়ে kernel-এ না গিয়েই চলে — mode switch বাঁচে।

---

## 6. What are interrupts, traps, and exceptions, and how does the CPU handle I/O (polling, interrupts, DMA)?

### What is the difference between an interrupt, a trap, and an exception?

| | **Hardware interrupt** | **Trap (software interrupt)** | **Exception / fault** |
|---|---|---|---|
| উৎস | বাইরের device (disk, keyboard, network card, timer) | Program **ইচ্ছাকৃতভাবে** (system call instruction) | Program-এর instruction-এ **অপ্রত্যাশিত** অবস্থা |
| Timing | **Asynchronous** — যেকোনো সময় আসতে পারে, তবে CPU সাড়া দেয় দুই instruction-এর মাঝে (চলমান instruction শেষ করে) | **Synchronous** — নির্দিষ্ট instruction-এ | **Synchronous** |
| উদাহরণ | Disk read শেষ, key চাপা, timer tick | `syscall`, `int 0x80` | Divide by zero, page fault, invalid opcode |
| পরে কোথায় ফেরে | পরের instruction | পরের instruction | Fault হলে **একই instruction আবার** (page fault); abort হলে process বন্ধ |

> Page fault একটি **exception**, কিন্তু **error নয়** — demand paging-এ এটি স্বাভাবিক; OS page এনে instruction restart করে। শুধু invalid address-এর fault-ই error।

> **Terminology trap:** Silberschatz-এ **trap** ও **exception** প্রায় একই অর্থে ব্যবহৃত — "error (যেমন divide by zero, invalid memory access) **বা** user program-এর service request (system call) থেকে তৈরি software-generated interrupt"। তাই MCQ-তে "divide by zero causes a trap" সঠিক উত্তর হতে পারে। Intel-এর শব্দভান্ডারে আবার fault / trap / abort আলাদা: **fault** (instruction আবার চালানো হয়, যেমন page fault), **trap** (পরের instruction থেকে চলে, যেমন breakpoint `INT3`, software interrupt `INT n`), **abort** (পুনরুদ্ধার অসম্ভব)।

### How is an interrupt handled?

1. Device interrupt-request line-এ signal দেয়।
2. CPU বর্তমান instruction শেষ করে, **PC ও state save** করে, kernel mode-এ যায়।
3. **Interrupt vector table** (x86-এ IDT)-এ interrupt নম্বর দিয়ে index করে **ISR (Interrupt Service Routine)**-এর address পায়।
4. ISR চলে — device-এর কাজ সামলায় (data copy, অপেক্ষমাণ process-কে ready করা)।
5. State restore করে আগের কাজে ফেরে (বা scheduler অন্য process চালায়)।

**আরও জানার বিষয়:** **maskable** interrupt (সাময়িকভাবে বন্ধ করা যায়) বনাম **non-maskable (NMI)** (hardware error — বন্ধ করা যায় না); **interrupt priority** — জরুরি interrupt কম জরুরিটিকে থামাতে পারে। Linux-এ ISR-কে দুই ভাগে করা হয়: **top half** (তৎক্ষণাৎ, খুব ছোট) ও **bottom half** (softirq/workqueue — পরে ধীরে-সুস্থে)।

### What is the difference between polling, interrupt-driven I/O, and DMA?

| পদ্ধতি | কীভাবে | CPU-র খরচ | কখন ভালো |
|---|---|---|---|
| **Polling (busy waiting)** | CPU বারবার device-এর status register পড়ে "শেষ হলো?" | অপেক্ষার পুরো সময় CPU নষ্ট | Device খুব দ্রুত সাড়া দিলে (অত্যন্ত দ্রুত NVMe/network-এ high-load polling আসলে দ্রুততর) |
| **Interrupt-driven I/O** | CPU কাজ দিয়ে অন্য কাজে যায়; শেষ হলে device interrupt দেয় | প্রতি byte/word-এ একটি interrupt — বড় transfer-এ অনেক interrupt | ধীর device (keyboard, mouse) |
| **DMA (Direct Memory Access)** | CPU শুধু DMA controller-কে বলে (source, destination, byte সংখ্যা); controller নিজে device ↔ memory **সরাসরি** পুরো block copy করে; শেষে **একটিমাত্র interrupt** | ন্যূনতম — CPU শুধু শুরু ও শেষে জড়িত | বড় data transfer (disk, network, GPU) |

**DMA-র একটি সূক্ষ্মতা — cycle stealing:** DMA controller memory bus ব্যবহার করার সময় CPU সাময়িকভাবে bus পায় না, তাই CPU কিছুটা ধীর হতে পারে — তবুও প্রতিটি byte CPU দিয়ে copy করার চেয়ে অনেক ভালো।

---

## 7. What happens when a computer boots?

```text
Power on
   ↓
Firmware (BIOS / UEFI) — ROM/flash-এ থাকা প্রথম code
   ↓  POST (Power-On Self Test): CPU, RAM, device পরীক্ষা
   ↓  Boot device খোঁজে (disk, USB, network)
Bootloader (GRUB / Windows Boot Manager)
   ↓  Kernel image ও initramfs memory-তে load করে, kernel-কে control দেয়
Kernel
   ↓  Hardware initialize, driver load, memory management চালু,
   ↓  root file system mount, kernel mode-এ চলে
First user process — init / systemd (PID 1)
   ↓  Service (network, sshd, database) চালু করে
Login prompt / GUI
```

| বিষয় | BIOS (legacy) | UEFI (আধুনিক) |
|---|---|---|
| Boot তথ্য | Disk-এর প্রথম 512-byte sector — **MBR** | **ESP** (EFI System Partition) — FAT file system-এ `.efi` file |
| Partition table | MBR — সর্বোচ্চ 2 TB disk (512-byte sector-এ), 4টি primary partition | **GPT** — বিশাল disk, অনেক partition |
| Mode | 16-bit real mode থেকে শুরু | 32/64-bit; দ্রুত boot |
| Security | নেই | **Secure Boot** — শুধু signed bootloader/kernel চলে |

**Key points:** firmware থাকে non-volatile memory-তে (তাই power দিলেই চলতে পারে); bootloader-এর কাজ kernel খুঁজে load করা; **kernel mode-এ boot শুরু হয়**, PID 1 প্রথম user-mode process — **সব user-space process** তার বংশধর (kernel thread নয় — Linux-এ PID 0 idle/swapper ও PID 2 `kthreadd` kernel-এর নিজের); systemd service-গুলো **parallel-এ** চালু করে, তাই পুরনো sequential init-এর চেয়ে দ্রুত boot।

**Textbook term:** power চালু হলে যে ছোট program kernel খুঁজে memory-তে load করে, তাকে **bootstrap program (bootstrap loader)** বলে — এটি থাকে **ROM/EEPROM (firmware)**-এ। MCQ: "The program that loads the kernel at boot time is called ___" → **bootstrap program**।
