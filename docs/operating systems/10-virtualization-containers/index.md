---
sidebar_position: 10
title: 'Virtualization & Containers'
---


## 68. What is virtualization, and what problem does it solve?

```mermaid
flowchart TB
    HW[Physical hardware] --> H[Hypervisor]
    H --> VM1[VM 1: guest OS and apps]
    H --> VM2[VM 2: guest OS and apps]
```

এই chapter-এর context-এ **virtualization** হলো physical computer-এর CPU, memory, storage ও network resources abstract করে একাধিক isolated **virtual machine (VM)** তৈরি করার technique। Virtualization আরও broader concept—যেমন storage বা network virtualization—তবে এখানে মূল focus machine virtualization।

প্রতিটি VM নিজেকে আলাদা computer মনে করে এবং নিজের guest operating system চালাতে পারে।

Virtualization solve করে:

* এক physical server-এ multiple OS/workload চালানো
* resource utilization বাড়ানো
* workload isolation
* testing/development environment তৈরি
* legacy application support
* cloud infrastructure provisioning
* snapshot, migration, recovery সহজ করা

সহজভাবে:

```text
Physical Server
   └── Hypervisor
       ├── VM 1: Linux
       ├── VM 2: Windows
       └── VM 3: BSD
```


### What is a hypervisor, and what is its role?

**Hypervisor** হলো virtualization layer, যা physical hardware এবং virtual machines-এর মধ্যে বসে hardware resources virtualize ও manage করে।

Hypervisor-এর কাজ:

* VM create/run করা
* virtual CPU, memory, disk, network device provide করা
* VM isolation maintain করা
* CPU scheduling করা
* memory mapping manage করা
* virtual I/O handle করা
* resource limits/control enforce করা

প্রতিটি VM-এর ভেতরে একটি **guest OS** চলে। Hypervisor ensure করে যাতে এক VM অন্য VM-এর memory বা device state corrupt করতে না পারে।


**আরও মূল ধারণা:**

* Hypervisor-এর আরেক নাম **VMM (Virtual Machine Monitor)**।
* **Popek–Goldberg-এর তিনটি শর্ত** — একটি সঠিক VMM-কে অবশ্যই দিতে হবে: (1) **equivalence/fidelity** — VM-এ program আসল hardware-এর মতোই আচরণ করবে; (2) **resource control/safety** — VMM-ই সব resource নিয়ন্ত্রণ করবে, guest নিজের সীমার বাইরে যেতে পারবে না; (3) **efficiency** — বেশিরভাগ instruction সরাসরি CPU-তে চলবে, VMM-এর হস্তক্ষেপ ছাড়া।
* **VM exit / VM entry:** guest যখন এমন কিছু করে যা hypervisor-কে সামলাতে হয় (I/O, privileged register, page table পরিবর্তন), CPU guest থেকে hypervisor-এ যায় (**VM exit**), কাজ শেষে ফেরে (**VM entry**)। প্রতিটি exit-এর খরচ আছে — virtualization performance tuning মূলত exit কমানো।
* **Live migration:** চলমান VM-কে downtime প্রায় ছাড়াই এক physical host থেকে আরেকটিতে সরানো — memory page-গুলো বারবার copy করা হয় (পরিবর্তিত page আবার), শেষে খুব অল্প সময় pause করে বাকি অংশ ও CPU state পাঠানো হয়। Cloud provider এভাবে hardware maintenance করে।
* **অন্যান্য সুবিধা:** snapshot ও clone, একই hardware-এ ভিন্ন OS, পুরনো OS-এর জন্য test environment।

## 69. What is the difference between a Type 1 and a Type 2 hypervisor?

```mermaid
flowchart TB
    subgraph Type1
        HW1[Hardware] --> H1[Bare-metal hypervisor] --> G1[Guest VMs]
    end
    subgraph Type2
        HW2[Hardware] --> Host[Host OS] --> H2[Hosted hypervisor] --> G2[Guest VMs]
    end
```

Hypervisor দুই ধরনের:

* **Type 1 Hypervisor (Bare-metal)**
* **Type 2 Hypervisor (Hosted)**


> **Type 0 hypervisor (Silberschatz):** hardware/firmware-এর অংশ হিসেবে থাকা hypervisor, যা machine-কে কয়েকটি **partition**-এ ভাগ করে প্রতিটিকে নির্দিষ্ট CPU, memory ও device দিয়ে দেয় — যেমন IBM **LPAR**, Oracle **LDOM**। Feature কম, কিন্তু overhead প্রায় শূন্য। (বেশিরভাগ exam ও interview শুধু Type 1 ও Type 2 জিজ্ঞেস করে।)

### Type 1 Hypervisor

Type 1 hypervisor hardware-এর privileged virtualization layer-এ চলে; এটি ordinary host application হিসেবে execute করে না। তবে real deployment-এ management/root partition বা privileged domain থাকতে পারে—যেমন Hyper-V root partition, Xen dom0, অথবা KVM stack-এ Linux kernel ও user-space management components।

```text
Hardware
   └── Type 1 Hypervisor
       ├── VM 1
       ├── VM 2
       └── VM 3
```

**সুবিধা**

* high performance
* strong isolation
* enterprise/data center use-এর জন্য suitable
* resource control ভালো

**Examples**

* VMware ESXi
* Microsoft Hyper-V
* Xen
* **KVM** — `kvm.ko` kernel module **Linux kernel-কেই Type 1 hypervisor বানিয়ে দেয়** (প্রতিটি VM একটি সাধারণ Linux process, kernel-এর scheduler ও memory manager ব্যবহার করে); device emulation করে user-space-এর **QEMU**। Host-এ একটি পূর্ণ general-purpose OS চলে বলে কিছু বই একে hybrid বা Type 2-এর মতো বলে — interview-এ এই যুক্তিটি বলতে পারাই গুরুত্বপূর্ণ। AWS (Nitro), Google Cloud KVM-ভিত্তিক।

> **Note:** Hyper-V Windows ecosystem-এর সাথে integrated হলেও architecture অনুযায়ী সাধারণত Type 1 hypervisor হিসেবে classify করা হয়।


### Type 2 Hypervisor

Type 2 hypervisor একটি existing host OS-এর উপর application হিসেবে চলে।

```text
Hardware
   └── Host OS
       └── Type 2 Hypervisor App
           ├── VM 1
           └── VM 2
```

**সুবিধা**

* setup সহজ
* development/testing/learning-এর জন্য convenient
* desktop user-এর জন্য practical

**অসুবিধা**

* extra host OS layer থাকায় overhead বেশি হতে পারে
* enterprise bare-metal use-এর জন্য Type 1 বেশি common

**Examples**

* Oracle VirtualBox
* VMware Workstation
* VMware Fusion
* Parallels Desktop


### Comparison

| বিষয় | Type 1 Hypervisor | Type 2 Hypervisor |
| ----- | ----------------- | ----------------- |
| কোথায় চলে | সরাসরি hardware-এর উপর | host OS-এর উপর application হিসেবে |
| Performance | সাধারণত বেশি | তুলনামূলক কম |
| Use case | data center, cloud, production | desktop, testing, learning |
| Isolation boundary | সাধারণত smaller privileged layer; management components-ও relevant | host OS security ও hypervisor app—দুইটির ওপর depend করে |
| Examples | ESXi, Hyper-V, Xen, **KVM** | VirtualBox, VMware Workstation, Parallels |


## 70. What is the difference between a virtual machine and a container?

```mermaid
flowchart TB
    subgraph VM
        VApp[Application] --> Guest[Guest OS] --> Hypervisor
    end
    subgraph Container
        CApp[Application] --> Runtime[Container runtime] --> Kernel[Shared host kernel]
    end
```

**Virtual Machine (VM)** hardware-level virtualization ব্যবহার করে। প্রতিটি VM-এর নিজস্ব guest OS kernel থাকে।

**Container** OS-level virtualization ব্যবহার করে। Containers সাধারণত host OS kernel share করে, কিন্তু isolated user-space environment পায়।


### VM architecture

```text
Hardware
   └── Hypervisor
       ├── VM 1: Guest OS + App
       └── VM 2: Guest OS + App
```

VM-এর প্রতিটি guest OS নিজের kernel, drivers, system services এবং application stack নিয়ে চলে।


### Container architecture

```text
Hardware
   └── Host OS Kernel
       └── Container Runtime
           ├── Container 1: App + dependencies
           └── Container 2: App + dependencies
```

Container-এর নিজস্ব full kernel থাকে না। সে host kernel share করে, কিন্তু namespaces/cgroups/security mechanism দিয়ে isolation পায়।


### VM vs Container

| বিষয় | Virtual Machine | Container |
| ----- | --------------- | --------- |
| Virtualization level | hardware-level | OS-level |
| Kernel | প্রতি VM-এ আলাদা guest kernel | host kernel shared |
| Startup time | slow, seconds/minutes হতে পারে | fast, milliseconds/seconds |
| Resource usage | বেশি | কম |
| Isolation | stronger boundary | lighter boundary |
| OS flexibility | compatible virtual hardware-এ different guest kernel চালানো যায় | host kernel ABI share করতে হয়; অন্য kernel সাধারণত VM layer ছাড়া চলে না |
| Image size | large | smaller |
| Use case | strong isolation, multi-OS, legacy apps | microservices, packaging, deployment |


### Why are containers generally more lightweight and faster to start than VMs?

Containers lightweight কারণ:

* full guest OS boot করতে হয় না
* separate kernel load করতে হয় না
* virtual hardware initialize করতে হয় না
* host kernel share করে
* container image সাধারণত app + dependencies রাখে

তাই container startup সাধারণত process start করার কাছাকাছি lightweight হয়।

তবে:

> Container VM-এর replacement সবসময় নয়। VM stronger isolation এবং different OS kernel support দেয়; container faster packaging/deployment দেয়।


**Interview-এ আরও যা আসে:**

* **Security:** সব container **একই host kernel** share করে — kernel-এর একটি bug দিয়ে container থেকে host-এ বের হওয়া (**container escape**) সম্ভব; VM-এর boundary (hardware virtualization) অনেক শক্ত। তাই multi-tenant (অপরিচিত মানুষের code) চালাতে container-এর ওপর আরও স্তর লাগে।
* **Hybrid সমাধান:** **Kata Containers** ও **AWS Firecracker** (Lambda-তে ব্যবহৃত) — প্রতিটি container একটি ছোট **microVM**-এর ভেতরে, VM-এর isolation কিন্তু প্রায় container-এর গতি; **gVisor** — user-space-এ একটি kernel যা container-এর system call আটকে নিজে সামলায়।
* **Mac/Windows-এ Docker:** container-এর Linux kernel দরকার — তাই Docker Desktop আসলে পেছনে একটি **ছোট Linux VM** চালায়, তার ভেতরে container।
* **Image layer:** Docker image কয়েকটি **read-only layer**-এর স্তূপ (filesystem বদলায় এমন Dockerfile instruction — `RUN`, `COPY`, `ADD` — একটি layer তৈরি করে; `ENV`, `CMD`, `EXPOSE` ইত্যাদি শুধু metadata বদলায়); container চালু হলে ওপরে একটি পাতলা **writable layer** যোগ হয় — **overlayfs** (union file system)। একই base image-এর অনেক container layer share করে — disk সাশ্রয় ও দ্রুত start। Container-এর writable layer-এ লেখা data container মুছলে হারায় — স্থায়ী data-র জন্য **volume**।

## 71. How do containers achieve isolation using Linux namespaces and cgroups?

```mermaid
flowchart LR
    Process[Container process] --> N[Namespaces: isolated views]
    Process --> C[cgroups: resource limits and accounting]
    Process --> S[Capabilities and security controls]
    N --> Kernel[Shared Linux kernel]
    C --> Kernel
    S --> Kernel
```

Linux container মূলত kernel features ব্যবহার করে:

* **namespaces** — process কী দেখতে পাবে তা isolate করে
* **cgroups** — process কত resource ব্যবহার করতে পারবে তা control করে
* capabilities/seccomp/LSM — privilege ও syscall/security boundary সীমিত করে


### What types of namespaces exist, and what does each isolate?

**PID namespace**

Process ID space isolate করে। Container-এর ভিতরে process নিজেকে PID 1 মনে করতে পারে, যদিও host-এ তার আলাদা PID থাকে।


**Network namespace**

Network interfaces, IP address, routing table, firewall rules isolate করে।

Container নিজের virtual network interface পেতে পারে।


**Mount namespace**

Filesystem mount points isolate করে। Container নিজের root filesystem view পায়।


**UTS namespace**

Hostname এবং domain name isolate করে।


**IPC namespace**

System V IPC, POSIX message queues ইত্যাদি isolate করে।


**User namespace**

User/group ID mapping isolate করে। Container-এর ভিতরে root user host-এর real root না-ও হতে পারে।


**Cgroup namespace**

Process নিজের cgroup hierarchy কীভাবে দেখবে তা isolate করে।


**Time namespace**

Linux time namespace `CLOCK_MONOTONIC` ও `CLOCK_BOOTTIME` family-এর offsets virtualize করতে পারে। এটি wall-clock `CLOCK_REALTIME` virtualize করে না।


### Namespace Summary

| Namespace | কী isolate করে |
| --------- | -------------- |
| PID | process IDs |
| Network | interfaces, IP, routes, ports |
| Mount | filesystem mount view |
| UTS | hostname/domain |
| IPC | IPC resources |
| User | UID/GID mapping |
| Cgroup | cgroup hierarchy view |
| Time | clock offsets |


### How do cgroups enforce resource limits?

**cgroups (control groups)** process group-এর resource usage limit, account, এবং prioritize করতে ব্যবহৃত হয়।

cgroups দিয়ে control করা যায়:

* CPU time/share/quota
* memory limit
* block I/O weight/limit
* process count
* device access—cgroup v1 devices controller বা cgroup v2-এ cgroup-BPF policy দিয়ে
* CPU set/NUMA placement

Example:

```text
Container A: max 512 MB memory
Container B: max 2 CPU cores worth quota
Container C: limited block I/O bandwidth
```

যদি container memory limit ছাড়িয়ে যায়, kernel OOM handling trigger করতে পারে। CPU quota থাকলে scheduler container process-গুলোকে নির্দিষ্ট limit-এর বেশি CPU time দেবে না।


**Namespace কীভাবে তৈরি হয়:** তিনটি system call — **`clone()`** (নতুন namespace-সহ নতুন process তৈরি), **`unshare()`** (বর্তমান process-কে নতুন namespace-এ সরানো), **`setns()`** (বিদ্যমান namespace-এ যোগ দেওয়া — `docker exec` এটিই করে)। একটি process কোন namespace-এ আছে দেখা যায় `/proc/<pid>/ns/`-এ। হাতে-কলমে: `unshare --pid --fork --mount-proc bash` চালালে নতুন shell-এ `ps` শুধু নিজেকে দেখে।

**Container-এ PID 1-এর বিশেষ দায়িত্ব:** নতুন PID namespace-এর প্রথম process **PID 1** — সে (1) orphan process-দের adopt করে **zombie reap** করতে হয়, (2) kernel PID 1-কে default signal handler দেয় না — handler না থাকলে `SIGTERM` উপেক্ষিত হয়, ফলে `docker stop` 10 s অপেক্ষা করে `SIGKILL` দেয়। সমাধান: `tini`/`docker run --init`, বা application-এ signal handler।

**User namespace ও rootless container:** container-এর ভেতরের **root (UID 0)**-কে host-এর একটি সাধারণ unprivileged UID-তে map করা হয় — container থেকে বের হলেও host-এ root ক্ষমতা নেই। Podman ও rootless Docker এর ভিত্তি।

**cgroups v1 বনাম v2:**

| | cgroups v1 | cgroups v2 (আধুনিক default) |
|---|---|---|
| Hierarchy | প্রতিটি controller (cpu, memory, io)-এর **আলাদা** tree | **একটিই unified** tree |
| Process কোথায় থাকতে পারে | যেকোনো node-এ | শুধু **leaf** node-এ (no-internal-process rule) |
| Interface (v2) | — | `memory.max` (hard limit → পেরোলে **OOM kill**), `memory.high` (soft limit → **throttle** ও reclaim, kill নয়), `cpu.max` ("quota period", যেমন `50000 100000` = 0.5 CPU), `pids.max` (fork bomb ঠেকায়), `io.max` |

* Mount point: `/sys/fs/cgroup`।
* **OOM kill cgroup-এর ভেতরেই সীমাবদ্ধ** — container-এর limit পেরোলে শুধু তার ভেতরের process মরে (exit code 137)।
* **CPU limit-এর বিপদ — CFS throttling:** `cpu.max` quota একটি period-এর (default 100 ms) মধ্যে শেষ হলে বাকি period-এ container **থামিয়ে রাখা হয়** — multithreaded app অল্প সময়ে quota শেষ করে latency spike দেখায়। তাই অনেক সময় CPU limit-এর বদলে শুধু request/shares ব্যবহার করা হয়।
* **cgroups resource সীমিত করে, লুকায় না:** container-এর ভেতরে `free` বা `/proc/meminfo` host-এর পুরো RAM দেখায় — পুরনো JVM এতে ভুল heap size বেছে নিত (Java 10+ container-aware)।

### Containers are isolated, not fully separate machines

Container isolation powerful হলেও VM-এর মতো full hardware boundary নয়।

Security hardening-এর জন্য often ব্যবহার হয়:

* user namespaces
* Linux capabilities drop করা
* seccomp syscall filtering
* AppArmor/SELinux
* read-only filesystem
* minimal images
* rootless containers


## 72. What is the difference between full virtualization, paravirtualization, and hardware-assisted virtualization?

```mermaid
flowchart TB
    V[Virtualization approach] --> F[Full: unmodified guest, emulated hardware]
    V --> P[Paravirtualized: guest uses hypercalls]
    V --> H[Hardware-assisted: CPU virtualization extensions]
```

Virtualization implementation-এর কয়েকটি approach আছে।

> এগুলো সবসময় mutually exclusive category নয়। Modern VM প্রায়ই hardware-assisted CPU/memory virtualization-এর সঙ্গে paravirtualized I/O driver (যেমন virtio) ব্যবহার করে; “full virtualization” guest compatibility model-কে বোঝাতে পারে।


### Full Virtualization

Full virtualization-এ guest OS মনে করে সে real hardware-এর উপর চলছে। Guest OS modify করতে হয় না।

Hypervisor virtual hardware provide করে এবং guest-এর privileged operation ধরে নিজে emulate করে। **তাত্ত্বিক পদ্ধতি — trap-and-emulate:** guest kernel-কে user mode-এ চালানো হয়, privileged instruction trap করলে hypervisor সেটি নিরাপদে emulate করে। **কিন্তু classic x86-এ এটি সম্ভব ছিল না:** প্রায় 17টি sensitive instruction (যেমন `POPF`, `SGDT`) user mode-এ trap **না করে** নীরবে ভিন্ন আচরণ করত (Popek–Goldberg-এর virtualization শর্ত ভঙ্গ)। তাই VMware guest kernel-এর code চলার আগে **binary translation** করে এই instruction-গুলো নিরাপদ code দিয়ে বদলে দিত। (QEMU-র TCG-র মতো pure CPU emulation আলাদা কৌশল — অন্য architecture-এর CPU-ও চালাতে পারে, কিন্তু অনেক ধীর।)

**সুবিধা**

* unmodified guest OS চালানো যায়
* compatibility ভালো

**অসুবিধা**

* Hardware support ছাড়া x86-এ **binary translation** লাগত — ধীর ও জটিল; সাথে memory virtualize করতে **shadow page table** (প্রতিটি guest page table পরিবর্তনে hypervisor-এর trap)।


### Paravirtualization

Paravirtualization-এ guest OS বা নির্দিষ্ট guest driver জানে যে সে virtualized environment-এ চলছে এবং hypervisor-এর optimized interface বা **hypercalls** ব্যবহার করে।

**সুবিধা**

* overhead কম হতে পারে
* I/O performance ভালো হতে পারে

**অসুবিধা**

* full guest modification (historical PV mode) অথবা paravirtual-aware drivers/support দরকার হতে পারে

Examples:

* Xen paravirtualization historically important
* Virtio drivers in KVM environments paravirtualized I/O-এর common example


### Hardware-assisted Virtualization

Modern CPU virtualization extensions provide করে:

* Intel VT-x
* AMD-V

এগুলো hypervisor-কে guest OS-এর privileged operations efficientভাবে handle করতে সাহায্য করে।

CPU আলাদা execution mode/support দেয় যাতে guest OS অনেক privileged instruction safeভাবে execute করতে পারে, আর sensitive event হলে control hypervisor-এর কাছে যায়।


### How does hardware-assisted virtualization improve performance?

Software-only virtualization-এ hypervisor-কে অনেক privileged instruction trap, translate, বা emulate করতে হতো। এতে overhead বেশি ছিল।

Hardware-assisted virtualization performance ও correctness simplify/improve করে:

* guest privileged code efficiently run করতে দেয়
* trap/exit handling standardized করে
* memory virtualization support দেয়, যেমন nested page tables
* CPU mode transitions safer/cleaner করে
* hypervisor complexity কমায়

তবে VM exit, nested translation, virtual I/O এবং scheduling overhead পুরোপুরি দূর হয় না; workload অনুযায়ী cost থাকে।

Memory virtualization-এর ক্ষেত্রে:

* Intel EPT (Extended Page Tables)
* AMD NPT/RVI (Nested Page Tables)

Guest virtual address → guest physical address → host physical address translation hardware support দিয়ে দ্রুত করা যায়।


### Comparison

| Approach | Guest OS modified? | Main idea | Performance |
| -------- | ------------------ | --------- | ----------- |
| Full virtualization | না | virtual hardware/emulation | hardware assist ছাড়া overhead বেশি হতে পারে |
| Paravirtualization | হ্যাঁ বা special drivers | guest hypervisor-aware | ভালো, especially I/O |
| Hardware-assisted | না | CPU virtualization extensions | modern default, efficient |


**আরও technical detail:**

* **Paravirtualization-এ hypercall:** modified guest kernel privileged instruction চালানোর বদলে সরাসরি hypervisor-কে call করে — **hypercall** হলো hypervisor-এর জন্য system call-এর সমতুল্য। Xen PV guest-কে **ring 1**-এ চালানো হতো (32-bit x86-এ; 64-bit-এ guest kernel ring 3-এ চলত; ring 0 hypervisor-এর, ring 3 user-এর — "ring compression")। আজ পুরো PV কম, কিন্তু **paravirtualized driver** (virtio — disk ও network) সর্বত্র, কারণ device emulation সবচেয়ে ধীর অংশ।
* **Hardware-assisted (Intel VT-x / AMD-V):** CPU-তে দুটি নতুন mode — **VMX root** (hypervisor) ও **VMX non-root** (guest)। Guest নিজের ring 0-এ চলে (kernel বদলাতে হয় না), sensitive operation-এ CPU নিজেই **VM exit** করে। প্রতিটি VM-এর state থাকে **VMCS (Virtual Machine Control Structure)**-এ।
* **Memory virtualization:** আগে hypervisor প্রতিটি guest page table-এর একটি **shadow page table** রাখত (guest virtual → host physical) — guest-এর প্রতিটি page table পরিবর্তনে VM exit, খুব ব্যয়বহুল। এখন hardware **EPT (Intel) / NPT (AMD)** — দুই স্তরের translation (guest virtual → guest physical → host physical) hardware নিজেই করে। খরচ: TLB miss-এ page walk অনেক লম্বা (two-dimensional walk), তাই huge page সহায়ক।

### VM vs Container vs Process: quick mental model

```text
Process      = same OS, normal isolation
Container    = same kernel, isolated user space + resource limits
VM           = virtual hardware + separate guest OS kernel
```

সংক্ষেপে:

* **VM** strong isolation এবং OS flexibility দেয়।
* **Container** fast startup, packaging, deployment এবং density দেয়।
* **Hypervisor** VM manage করে।
* **Namespaces + cgroups** container isolation/resource control দেয়।
