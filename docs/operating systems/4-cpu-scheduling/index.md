---
sidebar_position: 4
title: 'CPU Scheduling'
---


## 21. What are the key goals/criteria of a CPU scheduling algorithm?

একটি ভালো CPU scheduler ডিজাইন করতে গেলে নিচের criteria গুলো maximize বা minimize করার চেষ্টা করা হয়।

![CPU scheduling goals](./cpu_scheduling_goals.svg)

### Main Scheduling Criteria

**Maximize করতে হয়**

**CPU Utilization** — CPU-কে যত বেশি সম্ভব কার্যকর (busy) রাখা এবং idle time কমিয়ে আনা। CPU utilization যত বেশি হবে, system-এর resource তত ভালোভাবে ব্যবহার হবে।

**Throughput** — প্রতি unit time-এ কতটি process সম্পন্ন হয়েছে। Throughput যত বেশি হবে, system তত বেশি কাজ সম্পন্ন করতে পারবে। এটি বিশেষ করে **batch system**-এ অত্যন্ত গুরুত্বপূর্ণ।

**Minimize করতে হয়**

**Turnaround Time, Waiting Time, এবং Response Time** — এই তিনটি যত কম হবে, system-এর performance এবং user experience তত ভালো হবে।

**Balance করতে হয়**

**Fairness** — কোনো process যেন অনির্দিষ্টকাল CPU থেকে বঞ্চিত না হয়।

**Predictability** — real-time বা latency-sensitive workload-এ scheduler-এর behavior predictable হওয়া গুরুত্বপূর্ণ।

> **কোন system-এ কোন goal প্রধান:** Batch → throughput ও CPU utilization; Interactive (desktop/server) → response time; Real-time → deadline (predictability)।

### What is the dispatcher, and what is dispatch latency?

Scheduler শুধু **সিদ্ধান্ত নেয়** কোন process চলবে; **Dispatcher** সেই সিদ্ধান্ত **কার্যকর করে** — CPU-র control নির্বাচিত process-কে দেয়। এর তিনটি কাজ:

1. Context switch (পুরনো process-এর state save, নতুনটির restore)
2. User mode-এ switch করা
3. নতুন process-এর program-এর সঠিক জায়গায় (saved PC) jump করা

একটি process থামিয়ে আরেকটি চালু করতে dispatcher-এর যে সময় লাগে, সেটি **dispatch latency** — এটি pure overhead, তাই dispatcher যত দ্রুত সম্ভব হতে হয় (প্রতিটি context switch-এ চলে)।

**CPU–I/O burst cycle:** প্রায় সব process CPU burst ও I/O burst-এর পর্যায়ক্রমে চলে। **CPU-bound** process-এর burst লম্বা ও কম; **I/O-bound** process-এর burst ছোট ও অনেক। ভালো scheduler I/O-bound process-কে দ্রুত CPU দেয়, যাতে তারা আবার I/O শুরু করে device ব্যস্ত রাখে।


### What is the difference between turnaround time, waiting time, and response time?

একটি process-এর scheduling performance বোঝার জন্য তিনটি metric সবচেয়ে common।

#### Turnaround Time

Process submit (arrival) করার মুহূর্ত থেকে শুরু করে সেটি সম্পূর্ণ শেষ হওয়া পর্যন্ত মোট সময়।

> **Turnaround Time = Completion Time − Arrival Time**


#### Waiting Time

Process টি Ready Queue-তে থেকে CPU পাওয়ার জন্য যত সময় অপেক্ষা করেছে, সেই সময়গুলোর সমষ্টি। CPU execution-এর সময় waiting time-এর মধ্যে গণনা করা হয় না।

> **Waiting Time = Ready Queue-তে কাটানো মোট সময়**

শুধু CPU burst থাকা এবং আলাদা I/O wait না থাকার simplified case-এ:

> **Waiting Time = Turnaround Time − Total CPU Burst Time**

I/O থাকলে turnaround time-এর মধ্যে I/O wait-ও থাকে, তাই তখন শুধু এই subtraction formula ব্যবহার করা যাবে না।


#### Response Time

Process arrive করার পর প্রথমবার CPU পাওয়া পর্যন্ত সময়। অর্থাৎ process প্রথমবার execution শুরু করতে যত সময় লাগে। Interactive system-এ এটি সবচেয়ে গুরুত্বপূর্ণ, কারণ user কত দ্রুত প্রথম response পাচ্ছে সেটি এটি নির্দেশ করে।

> **Response Time = First Start Time − Arrival Time**


ধরুন একটি process **t = 0**-তে arrive করল, **t = 5**-এ প্রথমবার CPU পেল, **t = 30**-এ execution শেষ হলো এবং এর **Burst Time = 20**।

তাহলে,

* **Response Time = 5 − 0 = 5**
* **Turnaround Time = 30 − 0 = 30**
* **Waiting Time = 30 − 20 = 10**


### How do throughput and fairness factor into scheduler design?

**SJF/SRTF** known বা accurately estimated burst time-এর ক্ষেত্রে average waiting/turnaround time কমাতে পারে। তবে এটিকে সরাসরি “throughput maximization” বলা ঠিক নয়; throughput workload mix, I/O wait, context-switch cost, admission policy এবং hardware resource-এর ওপরও নির্ভর করে। SJF/SRTF-এর একটি বড় সমস্যা হলো **starvation**—নতুন short job আসতে থাকলে দীর্ঘ burst time-এর process দীর্ঘক্ষণ CPU না-ও পেতে পারে।

**Fairness** নিশ্চিত করার জন্য **Round Robin (RR)** বা **Aging** ব্যবহার করা হয়। Round Robin-এ প্রতিটি process একটি নির্দিষ্ট **time quantum** পায়, ফলে কোনো process দীর্ঘ সময় CPU থেকে বঞ্চিত হয় না। অন্যদিকে Aging-এ যে process দীর্ঘক্ষণ অপেক্ষা করছে, তার priority ধীরে ধীরে বাড়িয়ে দেওয়া হয়, যাতে starvation না ঘটে।

সবশেষে, scheduler design-এর মূল trade-off হলো **throughput**, **fairness**, এবং **responsiveness**-এর মধ্যে ভারসাম্য বজায় রাখা। একটি metric optimize করলে অন্যটির cost বাড়তে পারে। Linux-এর fair scheduling class historically **CFS (Completely Fair Scheduler)** ব্যবহার করেছে; Linux 6.6 থেকে kernel ধীরে ধীরে **EEVDF (Earliest Eligible Virtual Deadline First)**-ভিত্তিক task selection-এ transition করেছে। উভয়ের লক্ষ্য runnable task-গুলোর মধ্যে fair CPU-time distribution ও responsiveness বজায় রাখা।


## 22. What is the difference between preemptive and non-preemptive scheduling?

**Non-preemptive scheduling** — একটি process একবার CPU পেলে, সে নিজে থেকে CPU ছেড়ে না দেওয়া পর্যন্ত (যেমন execution শেষ করা বা I/O wait-এ যাওয়া) Operating System জোর করে CPU কেড়ে নিতে পারে না। অর্থাৎ CPU একবার কোনো process-কে দিলে সেটি স্বেচ্ছায় relinquish না করা পর্যন্ত অন্য কোনো process CPU পায় না।

![Preemptive vs non-preemptive scheduling](./preemptive_vs_nonpreemptive_scheduling.svg)

ধরুন **P2** `t = 2`-তে arrive করেছে, কিন্তু non-preemptive scheduling-এ **P1** CPU ছাড়ার আগে তাকে অপেক্ষা করতে হতে পারে, যদিও **P2**-এর burst time কম।


**Preemptive scheduling** — Operating System প্রয়োজন হলে একটি running process-কে interrupt করে CPU অন্য process-কে দিতে পারে। সাধারণত **timer interrupt**, **উচ্চতর priority-র process arrive করা**, অথবা **time quantum শেষ হয়ে যাওয়া**-র কারণে preemption ঘটে।

Preemptive scheduling-এ **P1** চলতে চলতে ছোট বা বেশি priority-র process ready হলে OS **P1**-কে pause করে অন্য process চালাতে পারে। ফলে interactive বা urgent কাজ দ্রুত response পেতে পারে।

> উপরের chart-এ non-preemptive অংশটি **FCFS**। Non-preemptive **SJF** হলে t=8-এ ছোট job P3 (3) আগে চলত: P1 0–8, P3 8–11, P2 11–16।

### When does the scheduler have to make a decision?

CPU scheduling সিদ্ধান্ত চারটি পরিস্থিতিতে নিতে হয়:

| # | ঘটনা | উদাহরণ |
|---|---|---|
| 1 | Running → Waiting | I/O request, `wait()` |
| 2 | Running → Ready | Timer interrupt (quantum শেষ) |
| 3 | Waiting → Ready | I/O শেষ হলো |
| 4 | Process terminate করল | `exit()` |

**শুধু 1 ও 4-এ** scheduling হলে সেটি **non-preemptive** (process নিজে CPU ছাড়ে); **2 বা 3-এও** হলে **preemptive**। Exam trap: Waiting → Ready হওয়া process সরাসরি Running-এ যায় না, আগে Ready queue-তে যায়।

Preemptive algorithm: **SRTF, Round Robin, Preemptive Priority**। Non-preemptive: **FCFS, SJF, Non-preemptive Priority**।


### What are the trade-offs in terms of responsiveness and overhead?

**Responsiveness**

Preemptive scheduling-এ responsiveness অনেক বেশি। কোনো high-priority বা short job এলে সেটি দ্রুত CPU পেতে পারে। এজন্য আধুনিক interactive operating system (যেমন Linux, Windows এবং macOS) preemptive scheduling ব্যবহার করে।

অন্যদিকে, Non-preemptive scheduling-এ একটি বড় CPU-bound process দীর্ঘ সময় CPU দখল করে রাখতে পারে। ফলে ছোট বা I/O-bound process-গুলো অপ্রয়োজনীয়ভাবে অপেক্ষা করতে পারে। FCFS-এর মতো algorithm-এ এই সমস্যাকে **Convoy Effect** বলা হয়।

![Convoy effect](./convoy_effect_road_metaphor.svg)


**Context Switch Overhead**

Preemptive scheduling-এর প্রধান অসুবিধা হলো **ঘন ঘন context switch** হওয়া।

প্রতিটি context switch-এর সময় Operating System-কে বর্তমান process-এর state (যেমন **CPU registers, Program Counter (PC), Stack Pointer (SP)** এবং অন্যান্য execution context) সংরক্ষণ করতে হয় এবং পরবর্তী process-এর state পুনরায় restore করতে হয়। এই কাজ অতিরিক্ত CPU time ও system resource ব্যবহার করে, ফলে scheduling overhead বেড়ে যায়।

অন্যদিকে, Non-preemptive scheduling-এ context switch তুলনামূলক কম হওয়ায় overhead-ও কম হয়।


**Race Condition এবং Shared Data**

Preemptive scheduling execution-এর সম্ভাব্য interleaving বাড়ায়। Shared data বা kernel data structure synchronization ছাড়া update করলে preemption-এর কারণে **race condition** বা **data inconsistency** প্রকাশ পেতে পারে। তবে race condition শুধু preemptive scheduling-এর কারণে হয় না—multi-core parallel execution, interrupts এবং asynchronous events-ও একই সমস্যা তৈরি করতে পারে।

এই সমস্যা এড়ানোর জন্য Operating System-কে **critical section** সুরক্ষিত রাখতে **lock**, **mutex**, **spinlock**, অথবা নির্দিষ্ট low-level context-এ local interrupt/preemption control-এর মতো mechanism ব্যবহার করতে হয়। শুধু interrupt disable করা multi-core system-এ অন্য core-এর concurrent access বন্ধ করে না।


**Real-time System-এ**

Hard real-time system-এ নির্দিষ্ট **deadline** মেনে চলা অত্যন্ত গুরুত্বপূর্ণ। তাই সেখানে preemptive priority scheduling বা EDF-এর মতো deadline-aware scheduling policy দরকার হতে পারে, যাতে জরুরি task সময়মতো CPU পায়।

অন্যদিকে, batch processing system-এ responsiveness-এর তুলনায় throughput বেশি গুরুত্বপূর্ণ। তাই কিছু ক্ষেত্রে non-preemptive scheduling উপযুক্ত হতে পারে, কারণ এতে scheduling overhead কম থাকে।



## 23. Can you explain the common CPU scheduling algorithms?

**FCFS, SJF/SRTF, Priority, এবং Round Robin**

প্রতিটি algorithm আলাদাভাবে বুঝতে চারটির Gantt chart পাশাপাশি দেখা সবচেয়ে কার্যকর। ধরুন তিনটি process: **P1 (Burst = 6), P2 (Burst = 2), P3 (Burst = 4)** — সবাই **t = 0**-তে arrive করেছে।

![Common CPU scheduling algorithms](./four_scheduling_algorithms_gantt.svg)

**FCFS (First-Come, First-Served)**

Queue-তে যে process আগে আসে, সে-ই আগে CPU পায়। এটি সবচেয়ে সহজ scheduling algorithm এবং implementation-ও সহজ।

তবে যদি একটি বড় job আগে এসে CPU দখল করে, তাহলে ছোট process-গুলোকে দীর্ঘ সময় অপেক্ষা করতে হয়। এই সমস্যাকে **Convoy Effect** বলা হয়। ফলে average waiting time এবং average turnaround time অনেক বেড়ে যেতে পারে।


**SJF (Shortest Job First)**

যে process-এর **CPU Burst Time** সবচেয়ে কম, সেটি আগে execution পায়।

সব job একই সময়ে available এবং burst time আগে থেকে জানা থাকলে non-preemptive **SJF average waiting time minimize করে**; corresponding completion order average turnaround time-ও minimize করে। ভিন্ন arrival time ও preemption allowed হলে **SRTF** এই objective-এর relevant optimal form।

তবে বাস্তবে একটি বড় সমস্যা হলো ভবিষ্যতের CPU burst time আগে থেকে সঠিকভাবে জানা যায় না। এছাড়া দীর্ঘ burst time-এর process দীর্ঘক্ষণ অপেক্ষা করতে পারে, ফলে **starvation** হতে পারে।

**SRTF (Shortest Remaining Time First)** হলো SJF-এর preemptive version। নতুন process এলে যদি তার remaining time current running process-এর remaining time-এর চেয়ে কম হয়, তাহলে scheduler current process-কে preempt করতে পারে।


**Priority Scheduling**

এখানে প্রতিটি process-এর একটি **priority** থাকে। সর্বোচ্চ priority-সম্পন্ন process আগে CPU পায়।

Priority **static** বা **dynamic**—দুই ধরনেরই হতে পারে।

> **Note:** কোনো system-এ ছোট priority number বেশি priority বোঝায়, আবার কোনো system-এ বড় number বেশি priority বোঝাতে পারে। তাই convention পরিষ্কার করা জরুরি।

**SJF-কে Priority Scheduling-এর একটি বিশেষ রূপ হিসেবে ধরা যায়**, যেখানে **ছোট burst time-কে উচ্চ priority হিসেবে বিবেচনা করা হয়।**

যদি low-priority process দীর্ঘ সময় CPU না পায়, তাহলে **starvation** দেখা দিতে পারে। এই সমস্যা সমাধানের জন্য সাধারণত **Aging** ব্যবহার করা হয়।


**Round Robin (RR)**

প্রতিটি process একটি নির্দিষ্ট **Time Quantum** (যেমন 2 ms) পায়। Quantum শেষ হলে process-টিকে Ready Queue-এর শেষে পাঠিয়ে দেওয়া হয় এবং পরবর্তী process CPU পায়।

Round Robin সবচেয়ে **fair** scheduling algorithm-গুলোর একটি এবং interactive system-এর জন্য অত্যন্ত উপযোগী।

তবে Time Quantum-এর আকার গুরুত্বপূর্ণ।

* **Quantum খুব ছোট হলে** responsiveness বাড়ে, কিন্তু context switching overhead বেড়ে যায়।
* **Quantum খুব বড় হলে** Round Robin ধীরে ধীরে FCFS-এর মতো আচরণ করতে শুরু করে।

সাধারণ rule of thumb: quantum এমন হওয়া উচিত যাতে interactive response ভালো থাকে, কিন্তু context switch overhead অস্বাভাবিকভাবে বেশি না হয়।


* **~80% CPU burst quantum-এর চেয়ে ছোট** হওয়া উচিত; আর quantum **context switch time-এর চেয়ে অনেক বড়** হতে হবে। উদাহরণ: q = 4 ms, switch = 0.5 ms হলে overhead = 0.5 / 4.5 ≈ **11%**।
* n টি process ও quantum q হলে কোনো process **(n − 1) × q**-এর বেশি অপেক্ষা করে না — RR-এর response time guarantee। যেমন 5 process, q = 20 ms → সর্বোচ্চ 80 ms অপেক্ষা।
* RR-এর average waiting time সাধারণত SJF-এর চেয়ে **বেশি**, কিন্তু response time **ভালো**।

### How does SJF know the next CPU burst length?

আগে থেকে জানা যায় না — **predict** করা হয় আগের burst-গুলোর **exponential average** দিয়ে:

> **τ(n+1) = α · t(n) + (1 − α) · τ(n)** — যেখানে t(n) = সর্বশেষ actual burst, τ(n) = আগের prediction, 0 ≤ α ≤ 1

* α = 0 → সাম্প্রতিক ইতিহাস উপেক্ষা (prediction স্থির); α = 1 → শুধু শেষ burst গণ্য; সাধারণত **α = ½**।
* উদাহরণ (α = ½, τ₀ = 10): actual burst 6 → τ₁ = ½·6 + ½·10 = **8**; পরের actual 4 → τ₂ = ½·4 + ½·8 = **6**।

**SJF কেন optimal:** ছোট job আগে চালালে ছোট job-এর waiting time যতটা কমে, বড় job-এর ততটা বাড়ে না — তাই একই সময়ে available job-এর জন্য SJF **minimum average waiting time** দেয়। দুর্বলতা: burst জানা যায় না (prediction লাগে) এবং বড় job-এর **starvation**।

**Convoy effect (classic definition):** FCFS-এ একটি CPU-bound process CPU ধরে রাখলে অনেক I/O-bound process তার পেছনে আটকে থাকে, ফলে CPU ব্যস্ত কিন্তু I/O device অলস — পরে উল্টোটা ঘটে। ফলাফল: CPU ও device utilization দুটোই কমে। Convoy effect মূলত **FCFS-এর বৈশিষ্ট্য**। Non-preemptive SJF এটি **কমায়** (কিন্তু একটি long job চলাকালীন আসা short job অপেক্ষা করে); preemptive **SRTF ও RR আরও কমায়** — তবে কোনোটিই সব পরিস্থিতিতে পুরোপুরি দূর করার guarantee দেয় না।

### Worked example: all algorithms with different arrival times

Exam-এ সাধারণত এমন প্রশ্ন আসে। নিয়ম: **CT** = Completion Time, **TAT = CT − AT**, **WT = TAT − BT**, **RT = প্রথম CPU পাওয়া − AT**। Priority-তে **ছোট সংখ্যা = বেশি priority**। Tie হলে আগে আসা process আগে।

| Process | Arrival (AT) | Burst (BT) | Priority |
|---|---|---|---|
| P1 | 0 | 7 | 3 |
| P2 | 2 | 4 | 1 |
| P3 | 4 | 1 | 4 |
| P4 | 5 | 4 | 2 |

**1. FCFS** — arrival-এর ক্রমে:

```text
| P1 | P2 | P3 | P4 |
0    7    11   12   16
WT: P1=0, P2=7−2=5, P3=11−4=7, P4=12−5=7  → avg WT = 19/4 = 4.75
```

**2. SJF (non-preemptive)** — t=0-এ শুধু P1 আছে, তাই P1 শেষ পর্যন্ত চলে; t=7-এ ready: P2(4), P3(1), P4(4) → সবচেয়ে ছোট P3, তারপর P2 ও P4-এর tie-তে আগে আসা P2:

```text
| P1 | P3 | P2 | P4 |
0    7    8    12   16
WT: P1=0, P3=3, P2=6, P4=7  → avg WT = 16/4 = 4
```

**3. SRTF (preemptive SJF)** — প্রতিটি arrival-এ remaining time তুলনা:

* t=2: P2 (4) < P1-এর বাকি (5) → **P1 preempt**, P2 চলে
* t=4: P3 (1) < P2-এর বাকি (2) → **P2 preempt**, P3 চলে, t=5-এ শেষ
* t=5: P2 (2) < P4 (4) < P1 (5) → P2 চলে, t=7-এ শেষ; তারপর P4 (4) < P1 (5)

```text
| P1 | P2 | P3 | P2 | P4 | P1 |
0    2    4    5    7    11   16
```

| Process | CT | TAT = CT − AT | WT = TAT − BT | RT |
|---|---|---|---|---|
| P1 | 16 | 16 | 9 | 0 |
| P2 | 7 | 5 | 1 | 0 |
| P3 | 5 | 1 | 0 | 0 |
| P4 | 11 | 6 | 2 | 2 |
| **Average** | | **7** | **3** | **0.5** |

**4. Priority (non-preemptive)** — t=0-এ শুধু P1 → শেষ পর্যন্ত চলে; t=7-এ ready: P2(1), P3(4), P4(2):

```text
| P1 | P2 | P4 | P3 |
0    7    11   15   16
WT: P1=0, P2=5, P4=6, P3=11  → avg WT = 22/4 = 5.5
```

**5. Priority (preemptive)** — t=2-এ P2 (priority 1) P1 (3)-কে preempt করে; P4 (2) t=5-এ এলেও P2 (1) বেশি priority-র, তাই P2 চলতে থাকে:

```text
| P1 | P2 | P4 | P1 | P3 |
0    2    6    10   15   16
WT: P1=8, P2=0, P3=11, P4=1  → avg WT = 20/4 = 5
```

লক্ষ্য করুন P3 (সবচেয়ে কম priority) দুই ক্ষেত্রেই 11 unit অপেক্ষা করেছে — এটাই starvation-এর বীজ, যার সমাধান aging।

**6. Round Robin (q = 2)** — Convention: quantum শেষ হওয়ার একই মুহূর্তে নতুন process এলে **নতুন process আগে queue-তে ঢোকে**, তারপর preempt হওয়া process:

```text
| P1 | P2 | P1 | P3 | P2 | P4 | P1 | P4 | P1 |
0    2    4    6    7    9    11   13   15   16

Queue trace: t=2 [P2, P1] → t=4 [P1, P3, P2] → t=6 [P3, P2, P4, P1] → ...
WT: P1=9, P2=3, P3=2, P4=6  → avg WT = 20/4 = 5;  avg RT = (0+0+2+4)/4 = 1.5
```

**তুলনা:**

| Algorithm | Avg TAT | Avg WT | Avg RT |
|---|---|---|---|
| FCFS | 8.75 | 4.75 | 4.75 |
| SJF | 8 | 4 | 4 |
| **SRTF** | **7** | **3** | **0.5** |
| Priority (non-preemptive) | 9.5 | 5.5 | 5.5 |
| Priority (preemptive) | 9 | 5 | 3 |
| RR (q = 2) | 9 | 5 | 1.5 |

**Exam traps:**

* SRTF সবসময় minimum average WT দেয় (context switch cost উপেক্ষা করলে)।
* কোনো সময় কোনো process ready না থাকলে CPU **idle** থাকে — Gantt chart-এ idle slot দেখাতে হয়।
* Non-preemptive algorithm-এ নতুন সিদ্ধান্ত হয় শুধু running process **শেষ হলে বা block/I/O-তে গেলে** (decision point 1 ও 4); তখন **যারা ইতিমধ্যে এসেছে শুধু তাদের মধ্যে** বাছাই হয়।
* RR-এ ঠিক quantum-এর সময় নতুন process এলে queue-এর ক্রম convention-নির্ভর — উত্তরে convention লিখে দিন।

### What is HRRN (Highest Response Ratio Next) scheduling?

SJF-এর starvation সমস্যার সমাধান হিসেবে **non-preemptive** একটি algorithm — যে process-এর **response ratio** সবচেয়ে বেশি, সে পরবর্তী CPU পায়:

> **Response Ratio = (W + S) / S** — W = এ পর্যন্ত অপেক্ষার সময়, S = burst (service) time

* ছোট job-এর ratio দ্রুত বাড়ে (S ছোট) → SJF-এর মতো সুবিধা পায়।
* লম্বা job যত অপেক্ষা করে, W বাড়ায় ratio-ও বাড়ে → একসময় সে নির্বাচিত হবেই — **built-in aging, starvation নেই**।
* উদাহরণ: t = 10-এ ready — A (অপেক্ষা 9, burst 3) → (9 + 3) / 3 = **4**; B (অপেক্ষা 5, burst 1) → (5 + 1) / 1 = **6** → **B** চলে। নতুন process-এর ratio শুরুতে 1 (W = 0)।
* অসুবিধা: SJF-এর মতোই burst time আগে জানতে (বা অনুমান করতে) হয়।

**Starvation কোথায় হয় — MCQ সারাংশ:** **হয়:** SJF, SRTF, Priority (aging ছাড়া), MLQ (fixed priority)। **হয় না:** FCFS, Round Robin, HRRN, aging-সহ Priority।

### What are Multilevel Queue and Multilevel Feedback Queue scheduling, and how do they adapt to process behavior?

এবার দেখা যাক **Multilevel Queue** এবং **Multilevel Feedback Queue** scheduling-এর পার্থক্য।

![Multilevel queue and feedback queue](./multilevel_queue_and_feedback_queue.svg)

**Multilevel Queue (MLQ)**

Processes-দের স্থায়ীভাবে (permanently) বিভিন্ন category-তে ভাগ করা হয়, যেমন—

* System Processes
* Interactive Processes
* Batch Processes

প্রতিটি queue নিজস্ব scheduling algorithm ব্যবহার করতে পারে (যেমন একটি queue Round Robin, অন্যটি FCFS)।

Inter-queue scheduling fixed-priority হলে উচ্চ priority-র queue খালি না হওয়া পর্যন্ত নিচের queue CPU পায় না। অন্য design-এ queue-গুলোর মধ্যেও time slice ভাগ করা যেতে পারে। Strict priority ব্যবহার করলে lower queue starvation-এর ঝুঁকিতে থাকে।

এর প্রধান অসুবিধা হলো, একটি process একবার যে queue-তে রাখা হয়, পরে সেটি আর অন্য queue-তে যেতে পারে না।


**Multilevel Feedback Queue (MLFQ)**

MLFQ আরও উন্নত ও adaptive scheduling algorithm।

এখানে একটি process তার runtime behavior অনুযায়ী এক queue থেকে অন্য queue-তে যেতে পারে।

সাধারণত নতুন process সর্বোচ্চ priority-র queue-তে শুরু করে।

* যদি process পুরো time quantum ব্যবহার করে (CPU-bound behavior), তাহলে সেটিকে নিচের priority queue-তে নামিয়ে দেওয়া হয়।
* যদি process দ্রুত I/O request করে বা quantum শেষ হওয়ার আগেই CPU ছেড়ে দেয় (Interactive/I/O-bound behavior), তাহলে সেটি উচ্চ priority queue-তে থেকেই যায় বা প্রয়োজনে উপরে promote হতে পারে।

Long-running lower-queue task যেন starve না করে, অনেক MLFQ design periodic **priority boost/aging** ব্যবহার করে। Exact promotion/demotion rule implementation-specific।

এভাবে scheduler process-এর behavior অনুযায়ী নিজেকে adapt করে এবং interactive process-কে দ্রুত response দিতে পারে।

**একটি MLFQ সংজ্ঞায়িত হয় 5টি parameter দিয়ে:** (1) queue-এর সংখ্যা, (2) প্রতিটি queue-এর scheduling algorithm, (3) কখন process উপরে **upgrade** হবে, (4) কখন নিচে **demote** হবে, (5) নতুন process কোন queue-তে ঢুকবে।

**Classic 3-queue উদাহরণ:**

| Queue | Algorithm | নিয়ম |
|---|---|---|
| Q0 (সর্বোচ্চ) | RR, q = 8 ms | নতুন process এখানে ঢোকে; 8 ms-এ শেষ না হলে Q1-এ নামে |
| Q1 | RR, q = 16 ms | Q0 খালি হলে চলে; 16 ms-এও শেষ না হলে Q2-এ নামে |
| Q2 (সর্বনিম্ন) | FCFS | Q0 ও Q1 খালি হলে চলে |

* 8 ms-এর কম burst-এর job (interactive) সবচেয়ে দ্রুত শেষ হয়; লম্বা CPU-bound job স্বয়ংক্রিয়ভাবে নিচে নামে।
* **উপরের queue-তে job এলে নিচের queue-এর running job preempt হয়।**
* MLQ-এর সাথে মূল পার্থক্য: **MLQ-এ process স্থায়ীভাবে এক queue-তে**; MLFQ-এ behavior অনুযায়ী **queue বদলায়**। MLFQ সবচেয়ে general কিন্তু সবচেয়ে জটিল algorithm।


### How does "aging" help prevent starvation in priority-based scheduling?

ধরুন **P1**-এর priority সবচেয়ে বেশি (সংখ্যায় 1), তাই সে বারবার CPU পাচ্ছে। অন্যদিকে **P3**-এর priority সবচেয়ে কম (সংখ্যায় 9), তাই সে দীর্ঘ সময় CPU পাচ্ছে না। এই অবস্থাকেই **Starvation** বলা হয়।

**Aging** হলো এই সমস্যার সমাধান।

এখানে একটি process যত বেশি সময় Ready Queue-তে অপেক্ষা করে, তার priority ধীরে ধীরে বাড়িয়ে দেওয়া হয়।

**Numerical উদাহরণ:** priority range 0 (সর্বোচ্চ) থেকে 127 (সর্বনিম্ন); প্রতি 15 মিনিট অপেক্ষায় priority number 1 কমে (অর্থাৎ priority বাড়ে)। তাহলে 127 priority-র একটি process সর্বোচ্চ 127 × 15 মিনিট ≈ **32 ঘণ্টা** পর priority 0-তে পৌঁছে অবশ্যই CPU পাবে — অপেক্ষার একটি **নিশ্চিত upper bound** তৈরি হলো।

ছোট scale-এ: P3-এর priority 9, প্রতি 3 time unit অপেক্ষায় 1 বাড়ে → 24 unit অপেক্ষার পর priority 1 হয়ে সে সর্বোচ্চ priority-র process-গুলোর সমান হয়ে যায়।

কিছুক্ষণ পরে দেখা যাবে, আগে low-priority হওয়া process-টিও যথেষ্ট priority অর্জন করে CPU পাবে। ফলে কোনো process-কেই অনির্দিষ্টকাল অপেক্ষা করতে হয় না এবং starvation দূর হয়।

MLFQ scheduler-এও Aging-এর ধারণা ব্যবহার করা হয়, যাতে দীর্ঘ সময় নিচের queue-তে থাকা process-গুলো প্রয়োজনে উপরের queue-তে promote হতে পারে।

> **নোট:** Linux-এর fair scheduler MLFQ নয়। Linux historically CFS ব্যবহার করেছে এবং Linux 6.6 থেকে EEVDF-based selection-এ transition করেছে; এগুলোর fairness mechanism MLFQ-এর queue promotion/aging থেকে আলাদা।

---

## 24. How does real-time CPU scheduling work (Rate Monotonic vs EDF)?

**Real-time system**-এ সঠিক ফলাফল যথেষ্ট নয় — ফলাফল **deadline-এর মধ্যে** আসতে হবে।

| ধরন | Deadline miss হলে | উদাহরণ |
|---|---|---|
| **Hard real-time** | System failure — অগ্রহণযোগ্য | Airbag, pacemaker, ABS brake |
| **Soft real-time** | Quality কমে, কিন্তু চলে | Video streaming, online game |

Real-time scheduler-কে অবশ্যই **preemptive, priority-based** হতে হয়। দুটি latency গুরুত্বপূর্ণ: **interrupt latency** (interrupt আসা থেকে ISR শুরু) ও **dispatch latency** (একটি process থামিয়ে আরেকটি চালু করা)।

**Periodic task model:** প্রতিটি task-এর period **p**, প্রতি period-এ CPU time **c**, deadline = পরবর্তী period-এর শুরু। **CPU utilization U = Σ (cᵢ / pᵢ)**। U > 1 হলে কোনো algorithm-ই schedule করতে পারে না।

### What is Rate Monotonic Scheduling (RMS)?

* **Static priority:** period যত ছোট, priority তত বেশি (rate বেশি = priority বেশি)। Preemptive।
* Static-priority algorithm-গুলোর মধ্যে **optimal** — RMS না পারলে অন্য কোনো static-priority algorithm-ও পারবে না।
* **Schedulability bound (Liu & Layland):** n task-এর জন্য **U ≤ n(2^(1/n) − 1)** হলে নিশ্চিতভাবে schedulable। n = 1 → **1** (100%); n = 2 → **0.828**; n → ∞ → **ln 2 ≈ 0.693**। এটি **sufficient** শর্ত, necessary নয় — bound-এর বেশি হলেও কখনো কখনো schedulable হতে পারে, তখন simulation করে দেখতে হয়।

**উদাহরণ 1 (schedulable):** T1 (p = 50, c = 20), T2 (p = 100, c = 35) → U = 0.40 + 0.35 = **0.75 ≤ 0.828** ✔

```text
| T1 | T2 | T1 | T2 | idle | T1 | ...
0    20   50   70   75     100
```

**উদাহরণ 2 (RMS ব্যর্থ):** T1 (p = 50, c = 25), T2 (p = 80, c = 35) → U = 0.50 + 0.4375 = **0.9375 > 0.828**

```text
RMS:  | T1 | T2 | T1 | T2 ...
      0    25   50   75   85   ← T2-এর deadline 80, কিন্তু শেষ হয় 85-এ → deadline MISS
```

t = 50-এ T1 (ছোট period, বেশি priority) এসে T2-কে preempt করে, তাই T2-এর বাকি 10 unit 80-এর আগে শেষ হয় না।

### What is Earliest Deadline First (EDF), and why can it succeed where RMS fails?

* **Dynamic priority:** যে task-এর deadline সবচেয়ে কাছে, সে সবচেয়ে বেশি priority পায়।
* Task-কে periodic হতে হয় না, burst নির্দিষ্ট হতে হয় না — শুধু deadline জানাতে হয়।
* তাত্ত্বিকভাবে **optimal**: **U ≤ 1** হলেই schedulable (context switch cost উপেক্ষা করে)।

একই উদাহরণ 2 EDF-এ:

```text
EDF:  | T1 | T2 | T1 | T2 | T1 | ...
      0    25   60   85   100
```

t = 50-এ T1-এর নতুন deadline 100, কিন্তু T2-এর deadline 80 (কাছে) — তাই T2 preempt হয় না, 60-এ শেষ করে deadline মেনে চলে।

| বিষয় | RMS | EDF |
|---|---|---|
| Priority | Static (period অনুযায়ী) | Dynamic (deadline অনুযায়ী) |
| Utilization bound | n(2^(1/n) − 1); n ≥ 2-এ ≈ 69%–83% (n = 1 → 100%) | 100% |
| Overhead | কম, predictable | বেশি (প্রতি arrival-এ priority বদলায়) |
| Overload-এ আচরণ | কম priority-র task আগে miss করে (predictable) | Cascade-এ অনেক task miss করতে পারে |

**Interview point:** Linux-এ real-time class **SCHED_FIFO** ও **SCHED_RR** (static priority 1–99) এবং **SCHED_DEADLINE** (EDF-ভিত্তিক) আছে; এগুলো সাধারণ process-এর scheduler-এর চেয়ে সবসময় আগে চলে (তবে default **RT throttling** — `sched_rt_runtime_us` = 950000 µs প্রতি 1 s — RT task-কে CPU-র সর্বোচ্চ ~95% দেয়, যাতে সাধারণ task একেবারে starve না করে)। Real-time system-এ **priority inversion** একটি বড় ঝুঁকি (synchronization chapter-এ বিস্তারিত)।

---

## 25. How does scheduling work on multiprocessor systems, and how does the Linux scheduler work?

### What are the main multiprocessor scheduling approaches?

* **Asymmetric multiprocessing (AMP):** একটি master CPU সব scheduling ও system কাজ করে, বাকিরা শুধু user code চালায় — সহজ, কিন্তু master bottleneck।
* **Symmetric multiprocessing (SMP):** প্রতিটি CPU নিজেই schedule করে — আধুনিক সব OS (Linux, Windows, macOS)। দুই রকম ready queue:

| Design | সুবিধা | অসুবিধা |
|---|---|---|
| সবার জন্য একটি **common ready queue** | Load স্বয়ংক্রিয়ভাবে balanced | Queue-এ lock contention, cache affinity নষ্ট |
| প্রতিটি CPU-র **নিজস্ব (per-CPU) queue** | Contention নেই, cache-friendly | Load imbalance — balancing লাগে |

আধুনিক OS **per-CPU run queue** ব্যবহার করে।

### What are processor affinity and load balancing?

* **Processor affinity:** একটি process যে CPU-তে চলছিল, তার cache-এ ওই process-এর data থাকে (**warm cache**)। অন্য CPU-তে সরালে cache আবার ভরতে হয় — তাই scheduler process-কে একই CPU-তে রাখার চেষ্টা করে।
  * **Soft affinity:** চেষ্টা করে, কিন্তু guarantee নেই। **Hard affinity:** process নির্দিষ্ট CPU set-এই চলবে (Linux: `sched_setaffinity()`, command `taskset`)।
  * **NUMA** system-এ affinity আরও গুরুত্বপূর্ণ — নিজের node-এর memory দ্রুত, অন্য node-এর ধীর।
* **Load balancing:** per-CPU queue-এ কাজ সমানভাবে বণ্টন।
  * **Push migration:** একটি periodic task overloaded CPU থেকে process অন্যত্র ঠেলে দেয়।
  * **Pull migration:** idle CPU ব্যস্ত CPU থেকে কাজ টেনে নেয়।
  * **Trade-off:** load balancing affinity-র বিপরীতে কাজ করে — migration-এ cache নষ্ট হয়।

**Multicore ও hardware thread (SMT/Hyper-Threading):** process memory-র জন্য অপেক্ষা করলে (**memory stall**, যা অনেক সময় নেয়) core অলস থাকে। তাই একটি core-এ দুটি hardware thread থাকে — একটি stall করলে core অন্যটি চালায়। OS প্রতিটি hardware thread-কে একটি **logical CPU** হিসেবে দেখে।

### How does the Linux scheduler (CFS / EEVDF) work?

Linux-এ scheduling class আছে, priority ক্রমে: **SCHED_DEADLINE → real-time (SCHED_FIFO, SCHED_RR) → normal (SCHED_OTHER/fair) → SCHED_IDLE**। সাধারণ process normal class-এ চলে, যার scheduler ছিল **CFS (Completely Fair Scheduler)**:

* প্রতিটি task-এর একটি **virtual runtime (vruntime)** আছে — task যত CPU পায়, vruntime তত বাড়ে।
* Scheduler সবসময় **সবচেয়ে কম vruntime-এর task** চালায় (যে সবচেয়ে কম CPU পেয়েছে)।
* Task-গুলো vruntime অনুযায়ী **red-black tree**-তে সাজানো; সবচেয়ে বাঁদিকের node = পরবর্তী task (O(log n) insert)।
* **Nice value** (−20 বেশি priority, 19 কম priority, default 0) task-এর **weight** নির্ধারণ করে; বেশি weight-এর task-এর vruntime **ধীরে** বাড়ে, তাই সে বেশি CPU পায়। প্রতি 1 nice ধাপে CPU share প্রায় **10%** বদলায়।
* কোনো fixed time quantum নেই — একটি **target latency**-র মধ্যে সব runnable task অন্তত একবার চলে, প্রতিটির ভাগ weight অনুপাতে।
* I/O-bound task কম CPU নেয়, তাই তার vruntime কম থাকে → জেগে উঠলে দ্রুত CPU পায় → interactive responsiveness।

**Linux 6.6 থেকে** fair class-এ CFS-এর জায়গায় **EEVDF (Earliest Eligible Virtual Deadline First)** এসেছে — fairness-এর ধারণা একই, কিন্তু latency-sensitive task-কে আরও নিয়ন্ত্রিতভাবে আগে চালাতে প্রতিটি task-এর একটি virtual deadline হিসাব করা হয়।

**Thread scheduling scope:** many-to-one/many-to-many model-এ thread library user thread-গুলোকে একই process-এর মধ্যে schedule করে — **PCS (Process-Contention Scope)**; kernel কোন kernel thread কোন CPU-তে চলবে তা ঠিক করে — **SCS (System-Contention Scope)**। One-to-one model-এ (Linux, Windows) শুধু SCS।
