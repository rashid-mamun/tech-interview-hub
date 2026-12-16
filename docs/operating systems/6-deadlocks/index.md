---
sidebar_position: 6
title: 'Deadlocks'
---


## 37. What is a deadlock, and what are the four necessary conditions for it to occur (Coffman conditions)?

```mermaid
flowchart LR
    P1[Process 1 holds Resource A] -->|waits for B| P2[Process 2 holds Resource B]
    P2 -->|waits for A| P1
```

**Deadlock** হলো এমন একটি অবস্থা যেখানে এক বা একাধিক process/thread এমন event বা resource-এর জন্য অপেক্ষা করে যা deadlocked set-এর অন্য সদস্যের action ছাড়া ঘটবে না; ফলে set-এর কেউই আর progress করতে পারে না। সাধারণত একাধিক participant থাকে, তবে non-recursive lock দ্বিতীয়বার acquire করার মতো ক্ষেত্রে একটি thread নিজেকেও deadlock করতে পারে।

সহজ উদাহরণ:

* Process P1 lock A ধরে আছে, lock B চাইছে
* Process P2 lock B ধরে আছে, lock A চাইছে
* P1 অপেক্ষা করছে P2-এর জন্য, P2 অপেক্ষা করছে P1-এর জন্য

এখন কেউ lock ছাড়ছে না, তাই দুজনই আটকে গেছে। এটিই deadlock।

```text
P1 holds A, waits for B
P2 holds B, waits for A

P1 ──waits for──> B ──held by──> P2
P2 ──waits for──> A ──held by──> P1
```


### Coffman Conditions

Deadlock ঘটতে হলে নিচের চারটি condition একসাথে থাকতে হয়। এগুলোকে **Coffman conditions** বলা হয়।

**1. Mutual Exclusion**

কমপক্ষে একটি resource এমন হতে হবে যা এক সময়ে শুধুমাত্র একজন process/thread ব্যবহার করতে পারে।

Example:

* mutex lock
* printer
* file write lock
* database row lock

যদি resource fully shareable হয়, তাহলে সেই resource নিয়ে deadlock হওয়ার সম্ভাবনা থাকে না।


**2. Hold and Wait**

একটি process/thread কমপক্ষে একটি resource ধরে রেখে অন্য resource-এর জন্য অপেক্ষা করছে।

Example:

* P1 lock A ধরে আছে
* তারপর lock B নেওয়ার চেষ্টা করছে
* lock B না পেয়ে wait করছে


**3. No Preemption**

OS বা system জোর করে process/thread-এর কাছ থেকে resource কেড়ে নিতে পারে না। Resource voluntary release করতে হয়।

Example:

* একটি thread mutex lock করেছে
* OS সাধারণত সেই mutex জোর করে unlock করে না
* thread নিজে unlock না করা পর্যন্ত অন্যরা wait করবে


**4. Circular Wait**

Process/thread-গুলোর মধ্যে একটি circular dependency তৈরি হয়।

Example:

```text
P1 waits for P2
P2 waits for P3
P3 waits for P1
```

অর্থাৎ সবাই chain আকারে একে অপরের জন্য wait করছে, এবং chain শেষ হয়ে আবার শুরুতে ফিরে আসছে।


### Why must all four conditions hold simultaneously for a deadlock to exist?

Deadlock-এর জন্য চারটি condition একসাথে দরকার, কারণ একটি condition ভেঙে দিলেই circular blocking structure তৈরি হতে পারে না।

| Condition না থাকলে | কী হয় |
| ------------------ | ----- |
| Mutual Exclusion নেই | resource shareable হলে কেউ exclusive access-এর জন্য আটকে থাকে না |
| Hold and Wait নেই | process resource ধরে রেখে নতুন resource চাইছে না |
| No Preemption নেই | system resource কেড়ে নিয়ে deadlock ভাঙতে পারে |
| Circular Wait নেই | wait dependency cycle তৈরি হয় না |


**Exam point:** চারটি condition **necessary**, কিন্তু সব ক্ষেত্রে **sufficient নয়** — প্রতিটি resource-এর একটি instance থাকলে এগুলো একসাথে থাকলেই deadlock নিশ্চিত; একাধিক instance থাকলে চারটি থাকলেও deadlock না-ও হতে পারে। এছাড়া condition-গুলো সম্পূর্ণ স্বাধীন নয় — circular wait থাকলে hold-and-wait স্বয়ংক্রিয়ভাবেই থাকে।

তাই deadlock prevention-এর basic idea হলো এই চারটির যেকোনো একটি condition intentionally ভেঙে দেওয়া।


### What is the minimum number of resources that guarantees no deadlock? (MCQ formula)

একটি resource type-এর মোট **R** টি instance, **n** টি process, প্রতিটি process সর্বোচ্চ **k** টি instance চায়:

> **R ≥ n(k − 1) + 1 হলে deadlock কখনো হবে না।** R ≤ n(k − 1) হলে deadlock **সম্ভব**।

**যুক্তি:** সবচেয়ে খারাপ অবস্থা — প্রত্যেকে k − 1 টি পেয়ে আরও 1 টির জন্য অপেক্ষা করছে; তখন মোট n(k − 1) টি দেওয়া হয়ে গেছে। আর **একটি** বাড়তি instance থাকলেই কেউ একজন k টি পেয়ে শেষ করে সব ফেরত দেবে।

* 3 টি process, প্রত্যেকের সর্বোচ্চ 2 টি tape drive লাগে → 3(2 − 1) + 1 = **4** টি হলে deadlock-free (3 টিতে deadlock সম্ভব)।
* 5 টি process, প্রত্যেকে সর্বোচ্চ 3 টি → 5 × 2 + 1 = **11**।
* উল্টো প্রশ্ন: 6 টি resource, প্রত্যেক process সর্বোচ্চ 3 টি চায় → n(3 − 1) + 1 ≤ 6 → n ≤ 2.5 → সর্বোচ্চ **2** টি process থাকলে deadlock নিশ্চিতভাবে এড়ানো যায়।

প্রতিটি process-এর চাহিদা আলাদা হলে (k₁, k₂, …): **R ≥ Σ(kᵢ − 1) + 1**।


## 38. What is the difference between deadlock prevention, avoidance, detection, and recovery?

```mermaid
flowchart TB
    D[Deadlock handling] --> P[Prevention: break a Coffman condition]
    D --> A[Avoidance: grant only safe requests]
    D --> X[Detection: allow then find cycles]
    X --> R[Recovery: terminate, preempt, or roll back]
    D --> I[Ignore: ostrich approach, used by Linux and Windows]
```

Textbook (Silberschatz) অনুযায়ী deadlock সামলানোর **তিনটি পদ্ধতি**:

1. **Prevent বা Avoid** — system যেন কখনো deadlock-এ না ঢোকে।
2. **Detect ও Recover** — deadlock হতে দিন, তারপর খুঁজে বের করে ভাঙুন।
3. **Ignore (Ostrich algorithm)** — ধরে নিন deadlock হবেই না; হলে manually restart। **Linux ও Windows সহ বেশিরভাগ general-purpose OS আসলে এটিই করে** — কারণ deadlock বিরল, আর বাকি পদ্ধতির খরচ অনেক বেশি; deadlock এড়ানোর দায়িত্ব application developer-এর (lock ordering ইত্যাদি)। Database system ব্যতিক্রম — তারা detection ও recovery করে।

নিচে প্রতিটি strategy আলাদাভাবে (recovery হলো detection-এর পরের ধাপ):

### Deadlock Prevention

**Prevention** deadlock হওয়ার আগেই Coffman conditions-এর যেকোনো একটি ভেঙে দেয়।

Common techniques:

* **Mutual exclusion কমানো**: যত resource shareable করা যায়
* **Hold and wait ভাঙা**: process-কে সব resource একসাথে request করতে বলা
* **Preemption allow করা**: possible হলে resource কেড়ে নেওয়া
* **Circular wait ভাঙা**: resource ordering impose করা

Example:

সব lock একটি fixed order-এ acquire করতে হবে:

```text
Always acquire: Lock A → Lock B → Lock C
Never acquire:  Lock C → Lock A
```

সব participant strict global order মেনে চললে circular wait ভেঙে যায়, ফলে lock-order deadlock ঘটতে পারে না।


**প্রতিটি condition ভাঙার বিস্তারিত:**

| Condition | কীভাবে ভাঙে | সমস্যা |
|---|---|---|
| **Mutual exclusion** | Resource shareable করা (read-only file) | সাধারণত ভাঙা যায় না — mutex, printer স্বভাবতই non-shareable |
| **Hold and wait** | Protocol ১: শুরুতেই **সব** resource একসাথে চান; Protocol ২: resource চাইতে হলে আগে **নিজের সব** ছেড়ে দিন | **Low resource utilization** (অনেকক্ষণ অব্যবহৃত ধরে রাখা) ও **starvation** (অনেক জনপ্রিয় resource একসাথে পাওয়া কঠিন) |
| **No preemption** | একটি process নতুন resource না পেলে তার ধরে রাখা সব resource কেড়ে নেওয়া হয়; সব ফিরে পেলে তবেই restart | শুধু যেসব resource-এর state save/restore করা যায় (CPU register, memory page), সেগুলোতে কাজ করে — mutex/printer-এ নয় |
| **Circular wait** | সব resource type-কে একটি ক্রম দিন **F(Rᵢ)**; process শুধু **বাড়তি ক্রমে** request করতে পারবে (F(Rⱼ) > F(Rᵢ)) | **সবচেয়ে practical** — বাস্তবে lock ordering; তবে সব developer-কে নিয়ম মানতে হয় |

**Circular wait কেন অসম্ভব (proof idea):** ধরুন cycle আছে P0 → P1 → … → Pn → P0, যেখানে Pᵢ এমন Rᵢ চায় যা Pᵢ₊₁ ধরে আছে। ক্রম মানলে F(R0) < F(R1) < … < F(Rn) < F(R0) — অর্থাৎ F(R0) < F(R0), যা অসম্ভব।

**Pros**

* যে Coffman condition-টি eliminate করা হয়, সেই resource model-এ deadlock প্রতিরোধের guarantee দেয়
* conceptually simple

**Cons**

* resource utilization কমে যেতে পারে
* concurrency কমতে পারে
* সব resource একসাথে request করা practical নাও হতে পারে


### Deadlock Avoidance

**Avoidance** system runtime-এ প্রতিটি resource request evaluate করে। যদি request grant করলে system unsafe state-এ চলে যায়, তাহলে request delay করা হয়।

এখানে system deadlock prevent করে, কিন্তু static rule দিয়ে না; বরং current allocation state দেখে decision নেয়।

Classic example:

* **Banker’s Algorithm**

**Pros**

* Prevention-এর তুলনায় resource utilization ভালো হতে পারে
* system safe state বজায় রাখে

**Cons**

* process-এর maximum resource demand আগে থেকে জানতে হয়
* runtime overhead বেশি
* general-purpose OS-এ practical কম


### Deadlock Detection

**Detection** deadlock আটকানোর চেষ্টা করে না। System resource allocate হতে দেয়, তারপর periodically বা প্রয়োজনমতো check করে deadlock হয়েছে কি না।

যদি deadlock detect হয়, তখন recovery শুরু হয়।

**Detection কত ঘন ঘন চালাবে:** প্রতিটি request-এ চালালে (যেটি তৎক্ষণাৎ grant হয় না) deadlock তৎক্ষণাৎ ও কে দায়ী সহ ধরা পড়ে, কিন্তু overhead বিশাল। নির্দিষ্ট interval-এ (যেমন প্রতি ঘণ্টায়) বা **CPU utilization 40%-এর নিচে নামলে** চালালে খরচ কম, কিন্তু কে deadlock শুরু করেছে বোঝা কঠিন।

**Pros**

* resource utilization ভালো হতে পারে
* prevention/avoidance-এর মতো strict restriction নেই

**Cons**

* deadlock ঘটার পর system affected হয়
* detection algorithm চালানোর overhead আছে
* recovery কঠিন হতে পারে


### Deadlock Recovery

Deadlock detect হলে system-কে deadlock থেকে বের করার process হলো **recovery**।

Common recovery techniques:

* process terminate করা
* resource preempt করা
* rollback/checkpoint restore করা


### Which approach tends to have the highest runtime overhead, and why?

কোন strategy-এর runtime overhead সবচেয়ে বেশি হবে তার universal answer নেই; request rate, detection frequency এবং resource count-এর ওপর এটি নির্ভর করে। তবে **deadlock avoidance** সাধারণত high continuous overhead তৈরি করতে পারে, কারণ প্রতিটি relevant resource request grant করার আগে system-কে safety check চালাতে হয়।

Banker’s Algorithm-এর মতো avoidance technique-এ system-কে maintain করতে হয়:

* current available resources
* each process-এর maximum demand
* current allocation
* remaining need
* safe sequence আছে কি না

Detection-এরও overhead আছে এবং খুব ঘন ঘন full detection চালালে সেটিই বেশি costly হতে পারে। Detection periodic বা on-demand হলে avoidance-এর per-request cost তুলনামূলক বেশি দেখা যায়।

| Strategy | কখন কাজ করে | মূল idea | Trade-off |
| -------- | ------------ | -------- | --------- |
| Prevention | deadlock হওয়ার আগে | Coffman condition ভাঙে | conservative, utilization কমতে পারে |
| Avoidance | request-time | unsafe state avoid করে | বেশি information ও overhead দরকার |
| Detection | deadlock হওয়ার পরে | cycle/deadlock খুঁজে বের করে | deadlock ঘটতে দেয় |
| Recovery | detection-এর পরে | system unblock করে | data loss/rollback/termination risk |


## 39. How does the Banker's algorithm work for deadlock avoidance?

```mermaid
flowchart LR
    Q[Resource request] --> C{Request <= Need?}
    C -->|No| E[Error: exceeded max claim]
    C -->|Yes| A2{Request <= Available?}
    A2 -->|No| W[Process waits]
    A2 -->|Yes| T[Temporarily allocate]
    T --> S{Safe sequence exists?}
    S -->|Yes| G[Grant]
    S -->|No| R[Roll back and wait]
```

**Banker’s Algorithm** হলো deadlock avoidance algorithm (প্রস্তাব করেন **Edsger Dijkstra**)। এটি এমনভাবে resource allocate করে যাতে system সবসময় **safe state**-এ থাকে।

এর নাম banker analogy থেকে এসেছে:

> একটি bank সব customer-কে loan দেয়, কিন্তু এমনভাবে দেয় যাতে ভবিষ্যতে সব customer-এর maximum demand পূরণ করেও bank bankrupt না হয়।

Operating system context-এ:

* process হলো customer
* resource হলো bank-এর money
* allocation হলো currently দেওয়া resource
* maximum demand হলো process maximum কত resource চাইতে পারে


### Algorithm-এর main data structures

ধরা যাক system-এ `n`টি process এবং `m`টি resource type আছে।

**Available**

প্রতিটি resource type-এর কত instance currently free আছে।

**Max**

প্রতিটি process maximum কত resource demand করতে পারে।

**Allocation**

প্রতিটি process বর্তমানে কত resource ধরে আছে।

**Need**

প্রতিটি process-এর আর কত resource দরকার হতে পারে।

```text
Need = Max - Allocation
```


### Safety check idea

System check করে এমন কোনো order আছে কি না যেখানে সব process একে একে finish করতে পারবে।

ধাপগুলো:

1. `Work = Available`
2. এমন process খুঁজুন যার `Need <= Work`
3. সেই process hypothetically finish করলে তার allocated resource release হবে
4. `Work = Work + Allocation[process]`
5. সব process finish করা গেলে system safe
6. যদি কোনো point-এ আর কোনো process proceed করতে না পারে, system unsafe


### Resource request handling

যখন process `Pi` resource request করে (`Request[i]` vector):

1. `Request[i] <= Need[i]`? না হলে → **error** (process তার ঘোষিত maximum claim ছাড়িয়ে গেছে)।
2. `Request[i] <= Available`? না হলে → **Pi অপেক্ষা করে** (resource এখনই নেই; safety check-ই চলে না)।
3. দুটো ঠিক থাকলে **সাময়িকভাবে (provisionally)** allocate করার ভান:
   * `Available = Available − Request[i]`
   * `Allocation[i] = Allocation[i] + Request[i]`
   * `Need[i] = Need[i] − Request[i]`
4. এই নতুন অবস্থায় safety algorithm চালান।
5. **Safe** হলে → request grant, পরিবর্তন স্থায়ী।
6. **Unsafe** হলে → পুরনো অবস্থা ফিরিয়ে আনুন (rollback), Pi অপেক্ষা করে।

**Safety algorithm (formal):** `Work = Available`, প্রতিটি i-এর জন্য `Finish[i] = false`। এমন i খুঁজুন যার **`Finish[i] == false` এবং `Need[i] <= Work`**; পেলে `Work = Work + Allocation[i]`, `Finish[i] = true`, আবার খুঁজুন। শেষে সব `Finish[i] == true` হলে safe। Complexity **O(m × n²)** (n process, m resource type)।

**Single-instance resource হলে** Banker's লাগে না — **resource-allocation graph algorithm** যথেষ্ট: প্রতিটি process ভবিষ্যতে কোন resource চাইতে পারে তা **claim edge** (Pi ⇢ Rj, dashed) দিয়ে আগে ঘোষণা করে। Request তখনই grant হয় যখন request edge-কে assignment edge-এ রূপান্তর করলে graph-এ (claim edge সহ) কোনো **cycle তৈরি হয় না**।

### Worked example: Banker's algorithm

5টি process (P0–P4), 3টি resource type: A = 10, B = 5, C = 7 instance।

| Process | Allocation (A B C) | Max (A B C) | **Need = Max − Allocation** |
|---|---|---|---|
| P0 | 0 1 0 | 7 5 3 | 7 4 3 |
| P1 | 2 0 0 | 3 2 2 | 1 2 2 |
| P2 | 3 0 2 | 9 0 2 | 6 0 0 |
| P3 | 2 1 1 | 2 2 2 | 0 1 1 |
| P4 | 0 0 2 | 4 3 3 | 4 3 1 |

**Available** = মোট − মোট allocated = (10, 5, 7) − (7, 2, 5) = **(3, 3, 2)**

**(ক) system কি safe?** Work = (3, 3, 2)

| ধাপ | Need ≤ Work? | চলে, শেষে allocation ফেরত দেয় | নতুন Work |
|---|---|---|---|
| 1 | P0 (7,4,3) ✘; **P1 (1,2,2) ✔** | P1 | (3,3,2) + (2,0,0) = **(5,3,2)** |
| 2 | P2 (6,0,0) ✘; **P3 (0,1,1) ✔** | P3 | + (2,1,1) = **(7,4,3)** |
| 3 | **P4 (4,3,1) ✔** | P4 | + (0,0,2) = **(7,4,5)** |
| 4 | **P0 (7,4,3) ✔** | P0 | + (0,1,0) = **(7,5,5)** |
| 5 | **P2 (6,0,0) ✔** | P2 | + (3,0,2) = **(10,5,7)** |

সব process শেষ হতে পারে → **SAFE**, safe sequence **`<P1, P3, P4, P0, P2>`**। (একাধিক safe sequence থাকতে পারে — যেমন `<P1, P3, P4, P2, P0>`-ও বৈধ; যেকোনো একটি দেখালেই যথেষ্ট। শেষে Work সবসময় মোট resource-এর সমান হয় — নিজের উত্তর যাচাই করার সহজ উপায়।)

**(খ) P1 যদি (1, 0, 2) চায়, দেওয়া যাবে?**

* (1,0,2) ≤ Need₁ (1,2,2) ✔ এবং ≤ Available (3,3,2) ✔
* Provisional: Available = **(2,3,0)**, Allocation₁ = (3,0,2), Need₁ = **(0,2,0)**
* Safety: P1 → (5,3,2), P3 → (7,4,3), P4 → (7,4,5), P0 → (7,5,5), P2 → (10,5,7) → **SAFE** → **grant**।

**(গ) এরপর P4 যদি (3, 3, 0) চায়?** (3,3,0) ≤ Available (2,3,0)? A-তে 3 > 2 → **resource নেই, P4 অপেক্ষা করে।**

**(ঘ) এরপর P0 যদি (0, 2, 0) চায়?** Need ও Available-এর মধ্যে আছে, provisional Available = **(2,1,0)**। এখন কারও Need ≤ (2,1,0) নয় (যেমন P3-এর দরকার C = 1, আছে 0; P1-এর দরকার B = 2, আছে 1) → **UNSAFE** → resource থাকলেও **grant করা হয় না**, P0 অপেক্ষা করে।

### What do "safe state" and "unsafe state" mean in this context?

**Safe State**

System safe state-এ আছে যদি এমন একটি **safe sequence** থাকে, যেখানে process-গুলোকে কোনো order-এ চালালে সবাই eventually finish করতে পারবে।

Example:

```text
Safe sequence: P2 → P1 → P3
```

মানে P2 আগে finish করতে পারবে, P2 resource release করলে P1 finish করতে পারবে, তারপর P3 finish করতে পারবে।

Safe state মানে deadlock নেই এবং system এমনভাবে আছে যে careful allocation করলে deadlock এড়ানো সম্ভব।


**Unsafe State**

Unsafe state মানে system এমন অবস্থায় আছে যেখানে guaranteed safe sequence নেই।

গুরুত্বপূর্ণ:

> Unsafe state মানেই deadlock হয়েছে এমন নয়।

Unsafe state মানে ভবিষ্যতের request pattern-এর উপর নির্ভর করে deadlock হতে পারে। তাই Banker’s Algorithm unsafe state-এ যেতে দেয় না।


### What information does the algorithm require about each process in advance?

Banker’s Algorithm চালাতে system-কে আগে থেকেই জানতে হয়:

* প্রতিটি process maximum কত resource চাইতে পারে
* বর্তমানে process কত resource ধরে আছে
* system-এ মোট resource কত
* currently available resource কত

এই কারণেই Banker’s Algorithm বাস্তব general-purpose OS-এ কম ব্যবহৃত হয়। কারণ process আগে থেকেই তার exact maximum resource demand জানে বা declare করে, এমন assumption সবসময় practical নয়।


## 40. How is a resource allocation graph used to detect deadlocks?

```mermaid
flowchart LR
    P1((P1)) -->|requests| R2[Resource 2]
    R2 -->|assigned| P2((P2))
    P2 -->|requests| R1[Resource 1]
    R1 -->|assigned| P1
```

**Resource Allocation Graph (RAG)** হলো একটি directed graph, যেখানে process এবং resource-এর relationship দেখানো হয়।

Graph-এ দুই ধরনের node থাকে:

* **Process node**: `P1`, `P2`, `P3`
* **Resource node**: `R1`, `R2`, `R3`

দুই ধরনের edge থাকে:

**Request Edge**

```text
P1 → R1
```

মানে P1 resource R1 চাইছে।

**Assignment Edge**

```text
R1 → P1
```

মানে R1 currently P1-কে allocated।


### Deadlock detection with graph

যদি graph-এ cycle থাকে, তাহলে deadlock-এর possibility তৈরি হয়।

Example:

```text
P1 → R2 → P2 → R1 → P1
```

মানে:

* P1 R2 চাইছে
* R2 P2-এর কাছে আছে
* P2 R1 চাইছে
* R1 P1-এর কাছে আছে

এটি circular wait।


### How does a cycle in the graph relate to a deadlock when each resource has a single instance vs multiple instances?

**Single instance per resource type**

যদি প্রতিটি resource type-এর শুধুমাত্র একটি instance থাকে, তাহলে RAG-এ cycle থাকলে সেটি **deadlock-এর necessary এবং sufficient condition**।

অর্থাৎ:

> Single-instance resource graph-এ cycle আছে মানে deadlock আছে।


**Multiple instances per resource type**

যদি resource type-এর একাধিক instance থাকে, তাহলে cycle থাকলেই deadlock guaranteed নয়।

কারণ একই resource type-এর অন্য free instance কোনো waiting process-কে দেওয়া যেতে পারে, এবং cycle ভেঙে যেতে পারে।

তাই multiple-instance case-এ cycle হলো:

> Deadlock-এর সম্ভাবনার signal, কিন্তু definite proof নয়।

এক্ষেত্রে detection-এর জন্য allocation matrix, request matrix, available vector ব্যবহার করে algorithm চালাতে হয়।


**Multi-instance-এ cycle আছে কিন্তু deadlock নেই — উদাহরণ:** R1 ও R2 প্রতিটির 2টি instance। R1-এর দুটি instance P2 ও P3-এর কাছে, R2-এর দুটি instance P1 ও P4-এর কাছে। P1 চায় R1, P3 চায় R2। Cycle: **P1 → R1 → P3 → R2 → P1**। কিন্তু P4 কিছু চায় না — সে কাজ শেষ করে R2 ছেড়ে দেবে, তখন P3 R2 পাবে → cycle ভাঙবে। তাই **deadlock নেই**।

**মনে রাখার নিয়ম:** **cycle নেই → deadlock নেই** (দুই ক্ষেত্রেই নিশ্চিত)। Cycle আছে → single instance হলে deadlock নিশ্চিত, multi-instance হলে শুধু সম্ভাবনা।

### What is a wait-for graph?

প্রতিটি resource-এর **একটি instance** হলে RAG থেকে resource node সরিয়ে দিলে **wait-for graph** পাওয়া যায়: edge **Pi → Pj** মানে "Pi অপেক্ষা করছে Pj-এর ধরে রাখা resource-এর জন্য" (RAG-এ Pi → Rq এবং Rq → Pj থাকলে)।

```text
RAG:              P1 → R1 → P2 → R2 → P3 → R3 → P1
Wait-for graph:   P1 → P2 → P3 → P1     (cycle = deadlock)
```

System periodically wait-for graph-এ cycle খোঁজে; cycle detection-এর খরচ **O(n²)** (n = process সংখ্যা)। Database-এর lock manager ঠিক এভাবেই deadlock ধরে।

### How does the deadlock detection algorithm work for multiple instances?

Banker's safety algorithm-এর মতো, কিন্তু **Need-এর বদলে বর্তমান Request** ব্যবহার করে (কারণ কে ভবিষ্যতে কী চাইবে জানা নেই):

1. `Work = Available`; যে process-এর `Allocation[i] == 0`, তার `Finish[i] = true` (কিছু ধরে না থাকলে deadlock-এর অংশ হতে পারে না); বাকিদের `false`।
2. এমন i খুঁজুন যার `Finish[i] == false` এবং **`Request[i] <= Work`**।
3. পেলে `Work = Work + Allocation[i]`, `Finish[i] = true` (আশাবাদী অনুমান: সে আর কিছু চাইবে না, শেষ করে সব ছেড়ে দেবে)। ধাপ 2-এ ফিরে যান।
4. শেষে যাদের `Finish[i] == false` → **তারাই deadlocked**।

**উদাহরণ:** A = 7, B = 2, C = 6 instance; **Available = (0, 0, 0)**

| Process | Allocation | Request |
|---|---|---|
| P0 | 0 1 0 | 0 0 0 |
| P1 | 2 0 0 | 2 0 2 |
| P2 | 3 0 3 | 0 0 0 |
| P3 | 2 1 1 | 1 0 0 |
| P4 | 0 0 2 | 0 0 2 |

* P0 (Request 000) → Work (0,1,0); P2 → (3,1,3); P3 (100) → (5,2,4); P4 (002) → (5,2,6); P1 (202) → (7,2,6)
* সবাই শেষ করতে পারে → **deadlock নেই** (sequence `<P0, P2, P3, P4, P1>`)

এখন **P2 আরও একটি C চায়** (Request₂ = 0 0 1): P0 শেষ হয়ে Work = (0,1,0) — এরপর কারও Request ≤ Work নয় → **P1, P2, P3, P4 deadlocked**। (P0 deadlock-এ নেই, তার resource ফেরত দিলেও বাকিদের চলবে না।)

| Resource case | Cycle থাকলে কী বোঝায় |
| ------------- | -------------------- |
| Single instance | Deadlock নিশ্চিত |
| Multiple instances | Deadlock হতে পারে, কিন্তু নিশ্চিত নয় |


## 41. What is the difference between deadlock, livelock, and starvation?

```mermaid
flowchart TB
    S[No useful progress] --> D[Deadlock: blocked forever]
    S --> L[Livelock: active but repeatedly interfering]
    S --> T[Starvation: one task never receives service]
```

Deadlock, livelock এবং starvation দেখতে কাছাকাছি মনে হলেও এগুলো আলাদা problem।


### Deadlock

Processes/threads blocked হয়ে যায় এবং কেউ progress করতে পারে না।

Example:

```text
P1 holds A, waits for B
P2 holds B, waits for A
```

এখানে দুজনই wait করছে, কিন্তু কেউ resource release করছে না।


### Livelock

Livelock-এ process/thread blocked না; তারা active থাকে, repeatedly action নেয়, কিন্তু useful progress হয় না।

Example:

দুইজন মানুষ সরু hallway-তে মুখোমুখি হলো। দুজনই ভদ্রতার কারণে একসাথে বামে সরল, তারপর একসাথে ডানে সরল, আবার বামে সরল। তারা নড়ছে, কিন্তু কেউই সামনে এগোতে পারছে না।

OS/concurrency example:

* Thread T1 lock নিতে না পেরে immediately release/retry করছে
* Thread T2-ও একই কাজ করছে
* দুজনই বারবার retry করছে
* কিন্তু timing-এর কারণে কেউ successful progress করছে না


### Starvation

Starvation বা indefinite postponement হলো এমন অবস্থা যেখানে একটি process/thread potentially অনির্দিষ্টকাল resource বা CPU পায় না, যদিও system-এর অন্য participant progress করতে থাকে।

Example:

* Priority scheduling-এ high-priority task বারবার আসছে
* low-priority process ready queue-তে থেকেও CPU পাচ্ছে না

এখানে system overall progress করছে, কিন্তু নির্দিষ্ট process progress করতে পারছে না।



**সম্পর্ক ও সমাধান:**

* **Deadlock হলে জড়িত process-গুলোর starvation হয়, কিন্তু starvation মানেই deadlock নয়** — starvation-এ অন্যরা progress করছে।
* Starvation-এর সমাধান: **aging** (দীর্ঘ অপেক্ষায় priority বাড়ানো) বা FIFO-ভিত্তিক fair queue।
* Livelock-এর সমাধান: **randomized backoff** — retry-এর আগে random সময় অপেক্ষা, যাতে দুজন একই ছন্দে retry না করে (Ethernet-এর collision handling ঠিক এভাবে কাজ করে)। অথবা একটি নির্দিষ্ট ক্রম/priority দিয়ে কে আগে যাবে ঠিক করা।

### Can a system be in livelock without being in deadlock? Give an example.

হ্যাঁ। Livelock-এ process/thread active থাকে, তাই deadlock-এর মতো blocked নয়।

Example:

দুইটি thread একই strategy follow করছে:

```text
T1: try lock A
T2: try lock B
T1: if B unavailable, release A and retry
T2: if A unavailable, release B and retry
```

যদি timing repeatedly একই থাকে, তারা বারবার lock নেয়, release করে, retry করে। কেউ permanently blocked নয়, কিন্তু useful work complete হচ্ছে না। তাই এটি livelock, deadlock নয়।

| Problem | State | System progress | Affected process progress |
| ------- | ----- | --------------- | ------------------------- |
| Deadlock | blocked | থেমে যেতে পারে | না |
| Livelock | active/retrying | activity আছে | useful progress নেই |
| Starvation | ready/waiting | অন্যরা progress করছে | নির্দিষ্ট process progress পাচ্ছে না |


## 42. What recovery strategies exist once a deadlock is detected?

```mermaid
flowchart LR
    Detect[Deadlock detected] --> Pick[Choose victim by cost]
    Pick --> Kill[Terminate process]
    Pick --> Preempt[Preempt resource]
    Pick --> Rollback[Rollback to checkpoint]
    Kill --> Retry[Reclaim resources and retry]
    Preempt --> Retry
    Rollback --> Retry
```

Deadlock detect হওয়ার পরে system-কে recovery করতে হয়। Recovery সাধারণত painful, কারণ কোনো না কোনো process/resource state disturb করতে হয়।

Common strategies:

* process termination
* resource preemption
* rollback/checkpoint restore


### 1. Process Termination

Deadlock ভাঙার জন্য এক বা একাধিক process terminate করা হয়।

দুইভাবে করা যায়:

**Abort all deadlocked processes**

সব deadlocked process kill করলে deadlock দ্রুত ভাঙে।

Problem:

* অনেক কাজ নষ্ট হতে পারে
* data consistency issue হতে পারে
* user-facing task fail করতে পারে

**Abort one process at a time**

একটি process terminate করে আবার deadlock check করা হয়। Deadlock না ভাঙলে আরেকটি terminate করা হয়।

Problem:

* repeated detection overhead
* কোন process kill করা হবে সেটি নির্বাচন করা কঠিন

Process victim selection-এ বিবেচনা করা যেতে পারে:

* process priority
* কত resource ধরে আছে
* কতক্ষণ ধরে চলছে
* কাজ কতটা complete হয়েছে
* restart করা সহজ কি না
* user/system critical কি না



**Victim selection-এর আরও factor:** process কতগুলো resource ধরে আছে ও শেষ করতে আর কত লাগবে, কতগুলো process terminate করতে হবে, process **interactive নাকি batch**।

**Rollback দুই রকম:** **Total rollback** — process abort করে শুরু থেকে restart (সহজ, সবচেয়ে বেশি কাজ নষ্ট); **partial rollback** — শুধু deadlock ভাঙার মতো যথেষ্ট পেছনে ফেরা (কম ক্ষতি, কিন্তু process-এর state-এর বিস্তারিত checkpoint লাগে)।

**Starvation এড়ানো:** একই process যেন বারবার victim না হয় — cost factor-এ **সে কতবার rollback হয়েছে** তা যোগ করা হয়, যাতে সীমিত সংখ্যকবারের পর সে আর victim না হয়।

### 2. Resource Preemption

System কোনো process-এর কাছ থেকে safely preemptable resource ফিরিয়ে নিয়ে অন্য process-কে দেয় বা allocation পুনর্বিন্যাস করে।

এটি সব resource-এর ক্ষেত্রে possible নয়।

উদাহরণ হিসেবে CPU time preempt করা বা reclaimable memory page সরানো সম্ভব। তবে এগুলো তখনই deadlock recovery-তে সাহায্য করবে যখন সংশ্লিষ্ট deadlocked resource allocation ভাঙে; শুধু CPU preempt করলেই mutex deadlock ভাঙে না। Mutex ownership, printer job বা partially completed I/O মাঝপথে safely preempt করা সাধারণত কঠিন।

Preemption করতে গেলে তিনটি issue আসে:

**Victim selection**

কোন process/resource preempt করলে cost কম হবে?

**Rollback**

Resource কেড়ে নেওয়ার পর process-কে previous safe state-এ ফিরিয়ে নিতে হতে পারে।

**Starvation**

একই process বারবার victim হলে starvation হতে পারে। তাই victim selection policy-তে fairness দরকার।


### 3. Rollback / Checkpoint Recovery

যদি system periodically checkpoint রাখে, তাহলে deadlocked process-কে আগের safe checkpoint-এ ফিরিয়ে নেওয়া যায়।

এটি database transaction, distributed system বা long-running computation-এ useful হতে পারে।

Problem:

* checkpoint maintain করার overhead আছে
* সব process rollback-safe নয়
* external side effect থাকলে rollback কঠিন


### What are the trade-offs of process termination vs resource preemption as recovery strategies?

| Strategy | সুবিধা | অসুবিধা |
| -------- | ------ | -------- |
| Process termination | simple, deadlock দ্রুত ভাঙতে পারে | work loss, data inconsistency, user impact |
| Resource preemption | process kill না করেও recovery সম্ভব | সব resource preemptable নয়, rollback/starvation issue |
| Rollback | controlled recovery possible | checkpoint overhead, external side effect problem |

সংক্ষেপে:

* **Termination** সহজ কিন্তু destructive।
* **Preemption** flexible কিন্তু complex।
* **Rollback** clean হতে পারে, কিন্তু আগে থেকে checkpoint support দরকার।

---

## 43. How do deadlocks appear in real applications (databases, Java), and how are they prevented?

OS নিজে সাধারণত deadlock ignore করে, তাই বাস্তবে deadlock সামলাতে হয় application ও database স্তরে। Interview-এ এই প্রশ্নটি প্রায়ই আসে।

### How do deadlocks happen in Java code, and how do you find them?

```java
// Thread 1                          // Thread 2
synchronized (accountA) {            synchronized (accountB) {
    synchronized (accountB) {            synchronized (accountA) {
        transfer();                          transfer();
    }                                    }
}                                    }
```

T1 A ধরে B চায়, T2 B ধরে A চায় → deadlock। দুই পক্ষ বিপরীত ক্রমে lock নিচ্ছে — এটাই সবচেয়ে common কারণ।

**ধরার উপায়:** `jstack <pid>` (বা `jcmd <pid> Thread.print`) thread dump-এর শেষে **"Found one Java-level deadlock"** দেখায় — কোন thread কোন lock ধরে আছে ও কোনটির জন্য অপেক্ষা করছে। Programmatically `ThreadMXBean.findDeadlockedThreads()`।

**প্রতিরোধের কৌশল:**

| কৌশল | কীভাবে | কোন Coffman condition ভাঙে |
|---|---|---|
| **Global lock ordering** | সব জায়গায় একই ক্রমে lock — যেমন account id ছোট-বড় ক্রমে | Circular wait |
| **`tryLock` + timeout** | `lock.tryLock(100, TimeUnit.MILLISECONDS)` — না পেলে ধরে রাখা lock ছেড়ে, backoff দিয়ে আবার চেষ্টা | Hold and wait (livelock এড়াতে random backoff) |
| **একটি coarse lock** | কয়েকটি lock-এর বদলে একটি | Circular wait (কিন্তু concurrency কমে) |
| **Lock ধরে external call নয়** | Lock-এর ভেতরে callback, I/O, অন্য service call না করা | Hold and wait |
| **Lock-free / immutable design** | Atomic variable, concurrent collection, immutable object | Mutual exclusion |

```java
// Lock ordering দিয়ে নিরাপদ transfer
void transfer(Account from, Account to, long amount) {
    Account first  = from.id() < to.id() ? from : to;
    Account second = from.id() < to.id() ? to : from;
    synchronized (first) {
        synchronized (second) {
            from.withdraw(amount);
            to.deposit(amount);
        }
    }
}
```

### How do databases handle deadlocks?

দুটি transaction বিপরীত ক্রমে row lock নিলে deadlock হয়:

```text
T1: UPDATE accounts SET ... WHERE id = 1;   -- row 1 lock
T2: UPDATE accounts SET ... WHERE id = 2;   -- row 2 lock
T1: UPDATE accounts SET ... WHERE id = 2;   -- T2-এর জন্য অপেক্ষা
T2: UPDATE accounts SET ... WHERE id = 1;   -- T1-এর জন্য অপেক্ষা → deadlock
```

Database **detection + recovery** করে: lock manager wait-for graph-এ cycle খোঁজে (PostgreSQL `deadlock_timeout`-এর পর, MySQL InnoDB প্রায় সাথে সাথে), তারপর একটি transaction-কে **victim** বানিয়ে **rollback** করে (সাধারণত যার rollback সস্তা)। Application error পায় — PostgreSQL: `ERROR: deadlock detected`, MySQL: `Deadlock found when trying to get lock` (error 1213)।

**Application-এর করণীয়:** (১) সব transaction-এ একই ক্রমে row/table update করা, (২) transaction ছোট রাখা, (৩) deadlock error পেলে **transaction retry** করা (এটি স্বাভাবিক ঘটনা, bug নয়), (৪) প্রয়োজনে `SELECT ... FOR UPDATE` দিয়ে শুরুতেই প্রয়োজনীয় row lock নেওয়া।
