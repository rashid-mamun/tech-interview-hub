---
sidebar_position: 11
title: 'Dynamic Memory Allocation'
---


## 73. How does dynamic memory allocation work (e.g., malloc/free)?

```mermaid
sequenceDiagram
    participant A as Application
    participant M as malloc allocator
    participant O as OS virtual memory
    A->>M: malloc size
    M->>M: find or split a free block
    M->>O: request more pages if needed
    M-->>A: pointer to usable block
    A->>M: free pointer
    M->>M: mark free and possibly coalesce
```

**Dynamic memory allocation** হলো runtime-এ program-এর প্রয়োজন অনুযায়ী memory allocate এবং release করার process।

Static storage program lifetime অনুযায়ী এবং stack storage সাধারণত lexical scope/function-call lifetime অনুযায়ী manage হয়। কিন্তু অনেক data structure-এর size বা lifetime runtime behavior-এর ওপর নির্ভর করে:

* dynamic array
* linked list
* tree/graph
* request buffer
* object cache

এগুলোর জন্য program runtime-এ heap থেকে memory নেয়।


### malloc/free কীভাবে কাজ করে?

C-style manual memory management-এ (`C++`-এ সাধারণত `new/delete`, containers বা smart pointer prefer করা হয়):

```c
int *arr = malloc(10 * sizeof(int));

if (arr == NULL) {
    // allocation failed
}

free(arr);
```

**`malloc(size)`**

* heap থেকে অন্তত `size` bytes memory block খুঁজে দেয়
* success হলে pointer return করে
* fail হলে `NULL` return করতে পারে
* returned memory uninitialized থাকে

**`free(ptr)`**

* আগে allocate করা block allocator-এর কাছে ফেরত দেয়
* এরপর সেই block future allocation-এর জন্য reuse হতে পারে
* `free()` করার পর pointer use করলে **use-after-free** bug হয়
* `free(NULL)` safe no-op, কিন্তু একই live allocation দুইবার free করা undefined behavior
* allocator block reuse-এর জন্য রেখে দিতে পারে; `free()` মানেই সঙ্গে সঙ্গে RSS কমা বা memory OS-এ ফেরত যাওয়া নয়


### How does glibc malloc work internally?

* **Chunk header:** প্রতিটি allocated block-এর **ঠিক আগে** একটি ছোট header থাকে — block-এর **size** ও কয়েকটি flag (`PREV_INUSE` = আগের chunk ব্যবহৃত কিনা, `IS_MMAPPED`)। `free(ptr)` call-এ size দিতে হয় না, কারণ allocator `ptr`-এর আগের header পড়ে size জেনে নেয়। Free chunk-এর শেষে size আবার থাকে (**boundary tag**) — যাতে পাশের free chunk-এর সাথে দ্রুত merge (coalesce) করা যায়।
* **ছোট বনাম বড় allocation:** ছোট request heap থেকে (`brk`/`sbrk` দিয়ে heap-এর শেষ সীমা বাড়ানো)। **≥ 128 KB** (default `M_MMAP_THRESHOLD`, glibc-এ dynamic) হলে সরাসরি **`mmap()`** দিয়ে আলাদা memory — এবং `free()`-এ সাথে সাথে **`munmap()`** হয়ে OS-এ ফেরত যায়। Heap-এর memory শুধু heap-এর **একেবারে শেষে** free জায়গা জমলে (`M_TRIM_THRESHOLD`) OS-এ ফেরত যায় — তাই `free()`-এর পরও process-এর RSS প্রায়ই কমে না।
* **Bins (free list):** free chunk আকার অনুযায়ী বিভিন্ন list-এ — **tcache** (প্রতি thread-এর ছোট cache, lock ছাড়া দ্রুততম), **fast bins** (ছোট), **small bins**, **large bins** (sorted), **unsorted bin** (সদ্য free হওয়া)। Request এলে উপযুক্ত bin থেকে chunk নেওয়া হয়।
* **Per-thread arena:** একাধিক thread একসাথে `malloc` করলে একটি lock-এ contention — তাই glibc একাধিক **arena** (আলাদা heap) রাখে।
* **Alignment:** 64-bit-এ ফেরত দেওয়া address **16-byte aligned** — তাই `malloc(1)` আসলে অন্তত **32 byte**-এর একটি chunk নেয় (64-bit glibc-এর minimum chunk; ব্যবহারযোগ্য 24 byte, বাকিটা header)।
* **`calloc(n, size)`** = malloc + শূন্য দিয়ে ভরা (এবং n × size overflow check); **`realloc(p, new)`** = আকার বদলানো — জায়গা থাকলে সেখানেই বাড়ায়, নইলে নতুন জায়গায় copy করে পুরনোটা free করে (তাই পুরনো pointer আর ব্যবহার করা যাবে না)।

**Common bug:** double free, use-after-free, header-এর বাইরে লেখা (heap overflow) — allocator-এর metadata নষ্ট করে, এবং security exploit-এর পথ খুলে দেয়।

### User allocator vs OS kernel

Important distinction:

* `malloc()` সাধারণত language runtime / C library allocator-এর function
* OS kernel প্রতিটি ছোট `malloc()` call directly handle করে না
* allocator বড় chunk memory OS থেকে নেয়, তারপর application-এর ছোট ছোট allocation নিজে manage করে

OS থেকে virtual memory region নেওয়ার common mechanism:

* Unix/Linux: `mmap`; main arena grow করতে `brk`/legacy `sbrk`-ও allocator implementation অনুযায়ী ব্যবহৃত হতে পারে
* Windows: `VirtualAlloc` এবং higher-level heap APIs

OS mapping demand-paged হতে পারে। তাই `malloc()` success সাধারণত allocator-visible virtual block দেয়; সব backing physical page তখনই RAM-এ resident হয়েছে—এমন নয়। Overcommit/commit policy অনুযায়ী later page fault-এ memory pressure বা OOM-ও ঘটতে পারে।

Flow:

```text
Application calls malloc()
        │
        ▼
User-space allocator checks free lists / arenas
        │
        ├── suitable block আছে → pointer return
        │
        └── নেই → OS থেকে বড় memory region request
                    │
                    ▼
              split/manage/return block
```


### What is the difference between memory allocated on the stack vs the heap?

**Stack memory**

ABI ও compiler decision অনুযায়ী function-call frame, saved return state এবং অনেক local variable/parameter-এর জন্য stack ব্যবহৃত হয়। Optimizer কিছু local register-এ রাখতে বা escape analysis-এর মাধ্যমে অন্য storage-এ নিতে পারে।

Example:

```c
void f() {
    int x = 10;   // stack allocation
}
```

Stack memory automatically allocate/free হয় function call enter/return-এর সাথে।

**Heap memory**

Heap runtime allocation-এর জন্য ব্যবহৃত হয়। Programmer বা runtime explicitly object lifetime manage করে।

Example:

```c
int *p = malloc(sizeof(int));  // heap allocation
free(p);
```


### Stack vs Heap

| বিষয় | Stack | Heap |
| ---- | ----- | ---- |
| Lifetime | সাধারণত block/call lifetime; automatic | programmer/runtime/GC controlled |
| Allocation speed | খুব দ্রুত | তুলনামূলক slow |
| Management | automatic | manual বা GC/runtime |
| Size | সীমিত | তুলনামূলক বড় |
| Fragmentation | **External fragmentation নেই** — allocation/free কঠোরভাবে LIFO | হতে পারে (internal ও external দুটোই) |
| Common bugs | stack overflow, dangling pointer to local | memory leak, use-after-free, double free |

> **Rule of thumb:** short-lived local data stack-এ ভালো; variable-size বা function lifetime-এর বাইরে দরকারি data heap-এ রাখতে হয়।


**Stack-এর সীমা ও আরও তথ্য:**

* **Stack আকার সীমিত:** Linux main thread-এ সাধারণত **8 MB** (`ulimit -s`), Windows-এ **1 MB**; প্রতিটি নতুন thread-এর stack আলাদা (pthread default প্রায় 8 MB, Java-তে `-Xss`)। গভীর recursion বা বড় local array → **stack overflow** (`SIGSEGV`, Java-তে `StackOverflowError`)।
* **দিক:** stack **নিচে** (high → low address) বাড়ে, heap **উপরে** বাড়ে।
* **Thread ও concurrency:** প্রতিটি thread-এর নিজস্ব stack (তাই local variable স্বভাবতই thread-safe), কিন্তু heap সবার **shared** — heap allocator-কে তাই lock বা per-thread arena ব্যবহার করতে হয়।
* **কেন stack দ্রুত:** allocation মানে শুধু stack pointer সরানো (একটি instruction), free স্বয়ংক্রিয় (function return), data cache-এ গরম থাকে। Heap-এ free list খোঁজা, lock, metadata লাগে।
* `alloca()` ও C-র variable-length array (VLA) stack-এ runtime-আকারের memory নেয় — দ্রুত, কিন্তু বড় হলে stack overflow-এর ঝুঁকি।

## 74. What are the common memory allocation strategies?

```mermaid
flowchart TB
    R[Allocation request] --> A{Free-block strategy}
    A --> F[First-fit: first sufficient block]
    A --> B[Best-fit: smallest sufficient block]
    A --> W[Worst-fit: largest block]
    A --> N[Next-fit: continue from last search]
```

Dynamic memory allocator free memory blocks থেকে request-এর জন্য suitable block বেছে নেয়। Common strategies:

* **First-fit**
* **Best-fit**
* **Worst-fit**
* **Next-fit**

ধরা যাক free blocks:

```text
10 KB, 4 KB, 20 KB, 8 KB
```

Request: `6 KB`

Different strategy different block choose করবে।


### First-fit

Free list scan করে প্রথম যে block request satisfy করতে পারে, সেটি allocate করে।

Example:

```text
Free blocks: 10, 4, 20, 8
Request: 6
First-fit chooses 10 KB
```

**সুবিধা**

* fast
* scan কম লাগে
* practical allocators-এ variation হিসেবে common

**অসুবিধা**

* free list-এর শুরুতে ছোট fragments জমতে পারে


### Best-fit

যে free block request-এর জন্য সবচেয়ে ছোট কিন্তু sufficient, সেটি allocate করে।

Example:

```text
Free blocks: 10, 4, 20, 8
Request: 6
Best-fit chooses 8 KB
```

**সুবিধা**

* immediate leftover কম
* memory waste কম মনে হতে পারে

**অসুবিধা**

* পুরো list scan করতে হতে পারে
* খুব ছোট unusable fragments তৈরি করতে পারে


### Worst-fit

সবচেয়ে বড় free block allocate করে, যাতে leftover block এখনও বড় থাকে।

Example:

```text
Free blocks: 10, 4, 20, 8
Request: 6
Worst-fit chooses 20 KB
```

**সুবিধা**

* বড় leftover block রেখে দেয়

**অসুবিধা**

* বড় blocks দ্রুত ভেঙে যায়
* fragmentation কমাবে এমন guarantee নেই
* search overhead বেশি হতে পারে


### Next-fit

First-fit-এর মতো, কিন্তু প্রতিবার list-এর শুরু থেকে না খুঁজে last search position থেকে খোঁজা শুরু করে।

**সুবিধা**

* repeated scan কমতে পারে

**অসুবিধা**

* fragmentation behavior workload-dependent


### How do first-fit, best-fit, and worst-fit compare?

| Strategy | Speed | Fragmentation behavior | Main issue |
| -------- | ----- | ---------------------- | ---------- |
| First-fit | দ্রুত | moderate | list-এর শুরুতে fragments |
| Best-fit | slow হতে পারে | tiny fragments তৈরি করতে পারে | search cost |
| Worst-fit | slow হতে পারে | large blocks ভেঙে যায় | generally less practical |
| Next-fit | দ্রুত/moderate | workload-dependent | locality কমতে পারে |

বাস্তব allocators সাধারণ textbook first/best/worst-fit সরাসরি ব্যবহার করে না; তারা bins, size classes, arenas, caches, coalescing, splitting ইত্যাদি combine করে।


### Worked example: first-fit, best-fit, and worst-fit with several requests

Memory-তে ক্রমানুসারে 5টি hole: **100, 500, 200, 300, 600 KB**। Process আসে এই ক্রমে: **212, 417, 112, 426 KB**।

| Request | First-fit | Best-fit | Worst-fit |
|---|---|---|---|
| 212 KB | 500 → বাকি **288** | 300 → বাকি **88** | 600 → বাকি **388** |
| 417 KB | 600 → বাকি **183** | 500 → বাকি **83** | 500 → বাকি **83** |
| 112 KB | 288 → বাকি **176** | 200 → বাকি **88** | 388 → বাকি **276** |
| 426 KB | ✘ **অপেক্ষা** (সবচেয়ে বড় hole 300) | 600 → বাকি **174** | ✘ **অপেক্ষা** (সবচেয়ে বড় hole 300) |
| শেষে hole | 100, 176, 200, 300, 183 | 100, 83, 88, 88, 174 | 100, 83, 200, 300, 276 |

**এই উদাহরণে শুধু best-fit সব request মেটাতে পারে।**

ব্যাখ্যা: worst-fit শুরুতেই সবচেয়ে বড় hole (600) ভেঙে ফেলে, পরে বড় request-এর জন্য বড় hole আর থাকে না। First-fit-ও প্রথম উপযুক্ত (500) ভেঙে একই সমস্যায় পড়ে।

**Next-fit:** first-fit-এর মতো, কিন্তু প্রতিবার **শুরু থেকে নয়, আগের বরাদ্দ যেখানে শেষ হয়েছিল সেখান থেকে** খোঁজে। একই উদাহরণে: 212 → 500 (বাকি 288); 417 → (288-এর পর থেকে) 200 ✘, 300 ✘, 600 ✔ (বাকি 183); 112 → খোঁজা শুরু হয় শেষ বরাদ্দের hole (183) থেকে → 183 ✔ (বাকি 71); 426 → 71 ✘, তারপর শুরু থেকে ঘুরে 100, 288, 200, 300 — সব ✘ → অপেক্ষা। Memory-র শুরুতে ছোট ছোট টুকরো জমা হওয়া কমায়, কিন্তু simulation-এ সাধারণত first-fit-এর চেয়ে সামান্য খারাপ।

**সাধারণ সিদ্ধান্ত (simulation অনুযায়ী):** first-fit ও best-fit storage utilization-এ worst-fit-এর চেয়ে ভালো; **first-fit সাধারণত সবচেয়ে দ্রুত** (প্রথম উপযুক্তটিতেই থামে), best-fit-কে পুরো list খুঁজতে হয় (size-sorted না থাকলে) এবং অনেক অব্যবহারযোগ্য ছোট টুকরো তৈরি করে। আর **50-percent rule**: first-fit-এ N টি block বরাদ্দ থাকলে আরও প্রায় 0.5N block fragmentation-এ নষ্ট হয় — অর্থাৎ memory-র প্রায় এক-তৃতীয়াংশ।

## 75. What is the buddy system, and how does it manage memory allocation?

```mermaid
flowchart LR
    B64[64 KB block] --> B32A[32 KB buddy]
    B64 --> B32B[32 KB buddy]
    B32A --> B16A[16 KB]
    B32A --> B16B[16 KB]
    B16A -->|both buddies free: merge| M32[32 KB merged]
    B16B -->|both buddies free: merge| M32
```

**Buddy system** হলো memory allocation technique যেখানে memory power-of-two size block-এ manage করা হয়:

```text
1 KB, 2 KB, 4 KB, 8 KB, 16 KB, ...
```

যখন কোনো allocation request আসে, allocator request size-এর জন্য smallest suitable power-of-two block খুঁজে।

Example:

Request: `6 KB`

Smallest power-of-two block: `8 KB`

তাই 8 KB block allocate হবে।


### Buddy system কীভাবে কাজ করে?

ধরা যাক allocator-এর কাছে 64 KB block আছে।

Request: 8 KB

```text
64 KB
├─ 32 KB (free)
└─ 32 KB
   ├─ 16 KB (free)
   └─ 16 KB
      ├─ 8 KB (allocated)
      └─ 8 KB (free buddy)
```

Allocator বড় block বারবার split করে যতক্ষণ না required size-এর block পাওয়া যায়।


### Free করার সময়

যখন block free করা হয়, allocator দেখে তার **buddy block**-ও free আছে কি না।

যদি buddy free থাকে, দুই block merge করে বড় block বানানো হয়।

```text
8 KB + 8 KB → 16 KB
16 KB + 16 KB → 32 KB
32 KB + 32 KB → 64 KB
```


### How does the buddy system simplify merging of freed blocks?

Buddy system-এ প্রতিটি block-এর buddy deterministicভাবে বের করা যায়, কারণ block size power-of-two এবং aligned থাকে।

Arena-relative address ব্যবহার করলে conceptual formula:

```text
buddy_address = block_address XOR block_size
```

Conceptually:

* same size
* adjacent
* একই larger parent block থেকে split হয়েছিল

এ কারণে allocator সহজে check করতে পারে:

```text
Is my buddy free?
    yes → merge
    no  → keep current block free
```

**সুবিধা**

* splitting/merging simple
* coalescing efficient
* merge (coalescing) খুব দ্রুত ও সহজ — (সীমাবদ্ধতা) তবে external fragmentation **পুরোপুরি দূর হয় না** (শুধু buddy-র সাথেই merge হয়), আর এর মূল খরচ **internal fragmentation** (power of 2-এ round up — সবচেয়ে খারাপ ক্ষেত্রে প্রায় 50%)
* kernel physical memory allocation-এ useful

**অসুবিধা**

* internal fragmentation হতে পারে
* 6 KB request করলে 8 KB allocate হয়, 2 KB waste
* arbitrary size allocation-এর জন্য exact fit নয়


### Worked example: a sequence of buddy allocations and frees

শুরুতে একটি **1 MB** block। Request: A = 100 KB, B = 240 KB, C = 64 KB, D = 256 KB; তারপর ক্রমে free: B, A, C, D। (প্রতিটি request **পরবর্তী power of 2**-এ round up হয়।)

```text
শুরু                 [                    1M                     ]
A=100K → 128K        [A 128 | 128 |   256   |          512        ]   1M→512+512, 512→256+256, 256→128+128
B=240K → 256K        [A 128 | 128 | B  256  |          512        ]
C=64K  → 64K         [A 128 |C 64| 64 | B 256 |        512        ]   free 128 ভেঙে 64+64
D=256K → 256K        [A 128 |C 64| 64 | B 256 | D 256 |   256     ]   512 ভেঙে 256+256
free B               [A 128 |C 64| 64 |  256  | D 256 |   256     ]   buddy (0–256K) ভাঙা → merge নেই
free A               [ 128  |C 64| 64 |  256  | D 256 |   256     ]   buddy (128K) ভাঙা → merge নেই
free C               [         512           | D 256 |   256     ]   64+64→128, +128→256, +256→512
free D               [                    1M                     ]   256+256→512, +512→1M
```

* **Internal fragmentation:** A-তে 128 − 100 = **28 KB**, B-তে 256 − 240 = **16 KB** নষ্ট; C ও D ঠিক power of 2, তাই 0। সবচেয়ে খারাপ ক্ষেত্রে ~50% — যেমন 129 KB-র জন্য 256 KB।
* **Buddy address (XOR):** block-এর address ও size জানলে **buddy = address XOR size**। C-র block 128 KB-তে, size 64 KB → buddy = 128K ⊕ 64K = **192 KB**। 0-তে থাকা 256 KB block-এর buddy = 0 ⊕ 256K = **256 KB**।
* **শুধু buddy-র সাথেই merge হয়:** পাশাপাশি দুটি free block সমান আকারের হলেও যদি একে অপরের buddy না হয় (একই parent থেকে ভাঙা নয়), তারা merge হয় না — তাই buddy system-এও external fragmentation থাকে।
* **Linux kernel-এ:** physical page-এর জন্য buddy allocator, **order 0–10** (2⁰ থেকে 2¹⁰ page = 4 KB থেকে 4 MB), প্রতিটি order-এর আলাদা free list; অবস্থা দেখা যায় `/proc/buddyinfo`-এ।

## 76. What is a memory leak, and how can OS-level or language-level tools help detect them?

```mermaid
flowchart LR
    A[Allocate memory] --> U[Use object]
    U --> L{Reference released correctly?}
    L -->|Yes| F[Free or garbage collect]
    L -->|No| Leak[Unreachable or unused allocation remains]
    Leak --> Growth[Process memory grows]
```

**Memory leak** হলো এমন bug যেখানে program heap memory allocate করে কিন্তু আর দরকার না থাকলেও release করে না, এবং সেই memory-এর reference হারিয়ে যায় বা unused থেকেও allocated থাকে।

Manual memory management example:

```c
void leak() {
    int *p = malloc(100 * sizeof(int));
    return; // free(p) করা হয়নি
}
```

Function return করার পর `p` local variable হারিয়ে গেল, কিন্তু heap block allocated রয়ে গেল। Program আর সেই memory free করতে পারবে না।


### Memory leak কেন সমস্যা?

* long-running process-এর memory usage বাড়তে থাকে
* system RAM pressure বাড়ে
* swapping/page fault বাড়তে পারে
* performance কমে
* process OOM kill বা crash করতে পারে

Server, daemon, browser, database-এর মতো long-running software-এ memory leak খুব serious।


### OS-level tools

OS-level tools memory usage observe করতে সাহায্য করে:

* Linux: `top`, `htop`, `ps`, `pmap`, `/proc/<pid>/smaps`
* Windows: Task Manager, Resource Monitor, Performance Monitor

এগুলো দেখাতে পারে:

* RSS বাড়ছে কি না
* virtual memory usage বাড়ছে কি না
* process দীর্ঘ সময়ে memory release করছে কি না

তবে RSS/virtual-size বৃদ্ধি একাই leak-এর proof নয়—allocator cache, file mapping, page cache accounting বা legitimate working-set growth-ও কারণ হতে পারে। OS-level tools সাধারণত exact leak source line বলে না; trend-এর পর heap profiler/sanitizer দিয়ে confirm করতে হয়।


### Language/runtime-level tools

Leak source ধরতে specialized tools দরকার হয়:

* Valgrind / Memcheck
* AddressSanitizer / LeakSanitizer
* heap profiler
* Java heap dump / VisualVM / JProfiler
* .NET memory profiler
* browser devtools memory profiler

এগুলো দেখাতে পারে:

* কোন allocation free হয়নি
* কোন object graph memory ধরে রেখেছে
* allocation stack trace
* use-after-free/double-free bugs


**Tool-গুলোর তুলনা:**

| Tool | কীভাবে চালায় | Slowdown | কী ধরে |
|---|---|---|---|
| **Valgrind (Memcheck)** | Recompile লাগে না — `valgrind --leak-check=full ./app`; program-কে virtual CPU-তে চালায় | **≈ 20–50×** | Leak (definitely / indirectly / possibly lost, still reachable), invalid read/write, use of uninitialized memory |
| **AddressSanitizer (ASan)** | Compile-এ `-fsanitize=address` (GCC/Clang) | **≈ 2×** | Out-of-bounds, use-after-free, double free; সাথে **LeakSanitizer** program শেষে leak report |
| **Massif / heaptrack** | Heap profiler | মাঝারি | **কোথায় কত memory** বরাদ্দ হচ্ছে, সময়ের সাথে বৃদ্ধি |
| **kmemleak** | Linux kernel option | — | Kernel-এর নিজের leak |
| Java: heap dump + Eclipse MAT / VisualVM | `jmap -dump` বা `-XX:+HeapDumpOnOutOfMemoryError` | — | কোন object-গুলো কে ধরে রেখেছে (GC root থেকে path) |

**মনে রাখুন:** process **exit** করলে OS তার **সব** memory ফেরত নেয় — তাই ছোট command-line tool-এ leak প্রায় ক্ষতিহীন; সমস্যা হলো **দীর্ঘদিন চলা** process (server, daemon), যেখানে leak ধীরে ধীরে memory শেষ করে OOM kill ঘটায়।

### How does garbage collection differ from manual memory management in addressing leaks?

**Manual memory management**

Programmer explicitly allocate/free করে।

```c
malloc()
free()
```

Problems:

* memory leak
* double free
* use-after-free
* dangling pointer


**Garbage collection (GC)**

Runtime automatically unreachable objects reclaim করে।

Example languages:

* Java
* C#
* Go
* JavaScript

GC reachable object graph trace করে। যেসব object আর reachable নয়, সেগুলো collect করা যায়।

**GC কী solve করে**

* forgotten free কমায়
* safe managed reference-এর ক্ষেত্রে manual use-after-free/double-free class-এর bug এড়ায়

Native interop, unsafe pointer বা off-heap resource থাকলে GC language-এও lifetime bug সম্ভব। GC memory ছাড়া file descriptor/socket-এর মতো resource timely close করার guarantee-ও দেয় না।

**GC কী solve করে না**

GC থাকা মানেই leak impossible নয়। যদি program অপ্রয়োজনীয় object-এর reference ধরে রাখে, GC সেটিকে live object মনে করবে।

Example:

* global list-এ old request object জমছে
* cache eviction নেই
* event listener remove করা হয়নি
* timer/closure object ধরে রেখেছে

এগুলোকে অনেক সময় **logical memory leak** বলা হয়।


**GC-র ধরন ও সীমা:**

* **Reference counting** (Python-এর মূল পদ্ধতি, Swift ARC, C++ `shared_ptr`): count 0 হলেই সাথে সাথে free — predictable; কিন্তু **cycle** (A → B → A) কখনো 0 হয় না → leak। সমাধান: **weak reference** (`weak_ptr`, `weakref`), অথবা Python-এর মতো অতিরিক্ত cycle detector।
* **Tracing GC** (Java, Go, C#, JavaScript): GC root থেকে reachable object খুঁজে বাকিগুলো মুছে — cycle সমস্যা নেই। **Generational** GC: বেশিরভাগ object অল্পদিনেই মারা যায়, তাই নতুন (young) generation ঘন ঘন ও দ্রুত collect, পুরনো কম।
* **খরচ:** GC **pause** (stop-the-world) — latency-sensitive system-এ সমস্যা; আধুনিক GC (G1, ZGC, Shenandoah) pause কয়েক millisecond-এ নামিয়েছে। অতিরিক্ত memory লাগে (GC কার্যকর হতে heap-এ ফাঁকা জায়গা দরকার)।
* GC-যুক্ত ভাষাতেও leak হয় — অপ্রয়োজনীয় object reachable থাকলে (static collection, unregister না করা listener, ThreadLocal)।

## 77. What is fragmentation in the context of dynamic memory allocators, and how is it mitigated?

```mermaid
flowchart TB
    F[Allocator fragmentation] --> I[Internal waste inside allocated blocks]
    F --> E[External holes between allocations]
    I --> Size[Size classes and smaller granularity]
    E --> Coalesce[Coalescing, compaction, buddy or slab allocation]
```

Dynamic memory allocator-এ fragmentation মানে heap memory এমনভাবে ভেঙে যাওয়া যে memory থাকলেও তা efficientভাবে ব্যবহার করা যাচ্ছে না।

দুই ধরনের fragmentation important:

* **Internal fragmentation**
* **External fragmentation**


### Internal fragmentation

Allocator request-এর চেয়ে বড় block দেয়, আর block-এর ভিতরে unused space থেকে যায়।

Example:

```text
Request: 33 bytes
Allocator size class: 64 bytes
Waste: 31 bytes
```

কারণ:

* alignment requirement
* size class rounding
* power-of-two allocation


### External fragmentation

Free memory অনেক ছোট ছোট block হিসেবে ছড়িয়ে থাকে। Total free memory যথেষ্ট হলেও বড় allocation satisfy করার মতো contiguous free block নেই।

Example:

```text
Free: 4 KB + 4 KB + 4 KB + 4 KB
Request: 12 KB contiguous block
Fail হতে পারে, কারণ একটানা 12 KB নেই
```


### Fragmentation mitigation techniques

**Splitting**

বড় free block থেকে ছোট request satisfy করে leftover অংশ free block হিসেবে রাখা।

**Coalescing**

Adjacent free blocks merge করে বড় free block বানানো।

**Size classes / bins**

Common sizes-এর জন্য আলাদা free lists রাখা।

**Buddy system**

Power-of-two blocks ব্যবহার করে split/merge সহজ করা।

**Compaction**

Moving GC বা managed runtime object move করে contiguous free space তৈরি করতে পারে। Native C heap-এ arbitrary pointer থাকার কারণে compaction কঠিন।

**Object pooling**

Frequently allocated object reuse করা, যাতে allocation/free churn কমে।


### How does slab allocation help reduce fragmentation for frequently allocated object types?

**Slab allocation** হলো kernel-এ commonly used object-caching allocation technique, যেখানে frequently used fixed-size object-এর জন্য cache/slab রাখা হয়। Similar size-class/object-cache idea user-space allocator-এও থাকতে পারে।

Kernel-এ অনেক object বারবার allocate/free হয়:

* process descriptor
* inode
* file object
* socket structure
* network buffer metadata

প্রতিবার generic allocator থেকে arbitrary size memory না নিয়ে slab allocator object-specific cache ব্যবহার করে।


### Slab allocation idea

```text
Cache for inode objects
   ├── Slab 1: [inode][inode][inode][inode]
   ├── Slab 2: [inode][inode][free ][free ]
   └── Slab 3: [free ][free ][free ][free ]
```

প্রতিটি cache নির্দিষ্ট object type/size-এর জন্য optimized।

**সুবিধা**

* allocation/free দ্রুত
* object-specific layout-এর কারণে generic allocator fragmentation/metadata overhead কমতে পারে
* object reuse হয়
* constructor/init cost কমতে পারে
* cache locality ভালো হতে পারে
* generic heap fragmentation কমে

**Trade-off**

* unused objects slab cache-এ আটকে থাকতে পারে
* memory reclaim policy দরকার
* many caches থাকলে management overhead বাড়ে


**Slab allocator — আরও detail:**

* Jeff Bonwick SunOS-এর জন্য তৈরি করেন; Linux-এ এখন **SLUB** implementation (default)।
* **Slab** = buddy allocator থেকে নেওয়া এক বা একাধিক **পাশাপাশি page**, একই ধরনের object-এ ভাগ করা। **Cache** = একটি object type-এর (যেমন `task_struct`, inode) সব slab।
* প্রতিটি slab তিন অবস্থার একটিতে: **full** (সব object ব্যবহৃত), **partial** (কিছু free), **empty** (সব free)।
* Allocation-এর ক্রম: আগে **partial** slab থেকে → না থাকলে **empty** slab → না থাকলে buddy থেকে নতুন slab।
* **সুবিধা:** object ঠিক নিজের আকারে বরাদ্দ, তাই **internal fragmentation প্রায় নেই** (শুধু slab-এর শেষে সামান্য বাড়তি জায়গা); free object আবার একই ধরনের জন্য তৈরি অবস্থায় থাকে — allocation খুব দ্রুত; বারবার initialize করতে হয় না।
* Kernel API: `kmem_cache_create()`, `kmem_cache_alloc()`; সাধারণ `kmalloc()` আসলে নির্দিষ্ট আকারের (32, 64, 128 … byte) generic cache ব্যবহার করে। দেখা যায় `/proc/slabinfo` বা `slabtop`-এ।
* User space-এ একই ধারণা: **object pool** ও jemalloc/tcmalloc-এর size class।

### Final comparison

| Technique | কী solve করে | Cost/Trade-off |
| --------- | ------------ | -------------- |
| Coalescing | external fragmentation | metadata/merge overhead |
| Splitting | oversized allocation waste কমায় | small fragments তৈরি হতে পারে |
| Size classes | fast allocation | internal fragmentation |
| Buddy system | easy split/merge | power-of-two waste |
| Slab allocation | frequent fixed object allocation | cache memory retention |
| GC compaction | fragmented heap compact করে | pause/moving object complexity |
