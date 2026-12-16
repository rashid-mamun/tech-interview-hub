---
sidebar_position: 5
title: 'Synchronization'
---



## 26. What is a race condition, and how does it occur?

**Race Condition** হলো এমন একটি correctness problem যেখানে program-এর ফলাফল concurrent operation-গুলোর timing বা execution order-এর ওপর অনাকাঙ্ক্ষিতভাবে নির্ভর করে। Shared memory-এর **data race**-এ দুই বা ততোধিক thread/process synchronization ছাড়া একই memory location access করে এবং অন্তত একটি access write হয়। Access-গুলোকে literally একই instant-এ ঘটতে হবে না; problematic interleaving-ই যথেষ্ট।

এটি ঘটে কারণ thread-গুলো প্রয়োজনীয় **synchronization** ছাড়া independently execute করে। Scheduler preemption, multi-core parallel execution, interrupt বা asynchronous event—সবই unpredictable interleaving তৈরি করতে পারে।


### Can you give a simple example involving two threads incrementing a shared counter?

ধরুন একটি **shared counter** আছে যার প্রাথমিক মান **0**। দুটি thread এটিকে একবার করে **increment** করবে। তাহলে expected result হওয়া উচিত **2**।

কিন্তু `counter++` (বা `counter += 1`) সাধারণত একটি **atomic operation** নয়। এটি মূলত তিনটি ধাপে সম্পন্ন হয়—

1. Memory থেকে বর্তমান মান **READ** করা।
2. মানটি **INCREMENT** করা।
3. নতুন মানটি আবার Memory-তে **WRITE** করা।

এই তিনটি ধাপের মাঝখানে যদি Operating System অন্য thread-কে CPU দিয়ে দেয়, তাহলে দুইটি thread একই পুরোনো মান পড়ে ফেলতে পারে এবং শেষে একটি update হারিয়ে যেতে পারে (**Lost Update Problem**)। এটিই Race Condition-এর মূল কারণ।


**কীভাবে Race Condition ঘটে?**

![Race condition counter example](./race_condition_counter_diagram.svg)

ধরুন শুরুতে,

> **Counter = 0**

| সময় | Thread A      | Thread B      | Counter |
| ---- | ------------- | ------------- | ------- |
| t1   | Read → 0      |               | 0       |
| t2   |               | Read → 0      | 0       |
| t3   | Increment → 1 |               | 0       |
| t4   |               | Increment → 1 | 0       |
| t5   |               | Write → 1     | 1       |
| t6   | Write → 1     |               | 1       |

Expected Result = **2**

Actual Result = **1**

কারণ দুইটি thread-ই একই পুরোনো মান (**0**) পড়েছিল এবং শেষ পর্যন্ত একজনের update অন্যজন overwrite করে দিয়েছে।


**Lock ব্যবহার করা safe version:**

```python
import threading

counter = 0
lock = threading.Lock()

def increment():
    global counter
    for _ in range(100000):
        with lock:          # Critical Section
            counter += 1

t1 = threading.Thread(target=increment)
t2 = threading.Thread(target=increment)

t1.start()
t2.start()

t1.join()
t2.join()

print(counter)   # সবসময় 200000
```

> **নোট:** CPython-এর **GIL** Python-level thread-কে একই সময়ে bytecode execute করা সীমিত করলেও compound shared-state operation-কে application-level synchronization guarantee দেয় না। তাই correctness-এর জন্য GIL-এর ওপর নির্ভর না করে lock বা উপযুক্ত thread-safe primitive ব্যবহার করা উচিত। উপরের interleaving table-টি conceptual lost-update scenario দেখায়; code block-টি তার synchronized solution।


**এর সমাধান কী?**

Race Condition এড়ানোর জন্য **Synchronization Mechanism** ব্যবহার করা হয়।

**Lock / Mutex**

একটি thread যখন **Critical Section**-এ প্রবেশ করে, তখন অন্য thread-গুলোকে অপেক্ষা করতে হয়। ফলে একই সময়ে একাধিক thread shared data modify করতে পারে না।


**Atomic Operation**

কিছু language, library বা hardware এমন operation প্রদান করে যেগুলো **Atomic**।

Atomic operation-এর বৈশিষ্ট্য হলো—

* Operation-টি একটিমাত্র indivisible step হিসেবে সম্পন্ন হয়।
* Operation চলাকালীন অন্য thread সেটিকে মাঝপথে পরিবর্তন করতে পারে না।
* তাই ঐ নির্দিষ্ট shared update-এর ক্ষেত্রে interleaving-এর কারণে lost update হয় না।

তবে atomic operation সব synchronization problem solve করে না। একাধিক step, complex invariant, বা একাধিক shared resource একসাথে protect করতে হলে lock/mutex/monitor-এর মতো mechanism দরকার হতে পারে।

**Interrupt disable (শুধু single-CPU-তে):** critical section-এর আগে interrupt বন্ধ করলে কোনো preemption হয় না, তাই uniprocessor-এ race এড়ানো যায় (পুরনো kernel এভাবে করত)। কিন্তু (1) multi-core-এ কাজ করে না — অন্য core একই data-তে চলতে পারে, সব core-এ interrupt বন্ধ করা খুব ধীর; (2) user program-কে এই ক্ষমতা দেওয়া বিপজ্জনক (privileged instruction); (3) লম্বা সময় বন্ধ থাকলে clock/I/O interrupt হারায়।


| বিষয়                | ব্যাখ্যা                                                                                           |
| -------------------- | -------------------------------------------------------------------------------------------------- |
| **Race Condition**   | একাধিক thread/process একই shared data নিয়ে একসাথে কাজ করলে execution order-এর কারণে ভুল ফলাফল আসা |
| **Shared Resource**  | Variable, Memory, File বা Shared Data Structure যা একাধিক thread ব্যবহার করে                       |
| **Critical Section** | এমন code block যেখানে shared resource access বা modify করা হয়                                     |
| **Mutex / Lock**     | একই সময়ে শুধুমাত্র একটি thread-কে Critical Section-এ প্রবেশ করতে দেয়                             |
| **Atomic Operation** | এমন operation যা একটিমাত্র indivisible step হিসেবে সম্পন্ন হয়                                     |
| **Deadlock**         | দুই বা ততোধিক thread একে অপরের lock-এর জন্য অনির্দিষ্টকাল অপেক্ষা করলে যে অবস্থা তৈরি হয়          |


## 27. What is a critical section, and what are the requirements for a correct solution to the critical-section problem?

**Critical Section** হলো কোনো program-এর এমন একটি **code block** যেখানে **shared resource** (যেমন: variable, memory, file, database বা shared data structure) access বা modify করা হয়।

একই protected resource/invariant-এর critical section-এ একই সময়ে **শুধুমাত্র একটি** process বা thread প্রবেশ করতে পারে। ভিন্ন independent resource-এর critical section অবশ্য parallel-এ চলতে পারে। প্রয়োজনীয় mutual exclusion ছাড়া একই critical section execute হলে **Race Condition** ও data inconsistency হতে পারে।

**Critical-section solution-এর conceptual structure:**
Critical-section problem বোঝাতে participating process/thread-এর code সাধারণত নিচের চারটি অংশে দেখানো হয়—

![Process structure with critical section](./process_structure_critical_section.svg)

1. **Entry Section** – Critical Section-এ প্রবেশের অনুমতি নেওয়া হয়।
2. **Critical Section** – Shared Resource access বা modify করা হয়।
3. **Exit Section** – কাজ শেষ করে অন্য process-কে প্রবেশের সুযোগ দেওয়া হয়।
4. **Remainder Section** – Program-এর বাকি অংশ, যেখানে shared resource ব্যবহার করা হয় না।


### What do mutual exclusion, progress, and bounded waiting mean in this context?

**Critical-Section Problem-এর তিনটি Requirement**

একটি সঠিক Critical-Section solution-এর জন্য নিচের তিনটি শর্ত অবশ্যই পূরণ করতে হবে।

**1. Mutual Exclusion**: একই সময়ে **শুধুমাত্র একটি** process বা thread Critical Section-এ থাকতে পারবে। যদি একটি process Critical Section-এ থাকে, তাহলে অন্য সব process-কে অপেক্ষা করতে হবে।
এটি নিশ্চিত না করলে **Race Condition** হবে।


**2. Progress**: যদি কোনো process Critical Section-এ না থাকে এবং এক বা একাধিক process প্রবেশ করতে চায়, তাহলে কে পরবর্তী প্রবেশ করবে সেই সিদ্ধান্ত অনির্দিষ্টকাল postpone করা যাবে না। Remainder Section-এ থাকা process এই decision-এ বাধা দিতে পারবে না।

অর্থাৎ, অপ্রয়োজনীয়ভাবে সবাইকে অপেক্ষা করিয়ে রাখা যাবে না।
এই শর্ত পূরণ না হলে **indefinite postponement** বা **Deadlock-এর মতো blocking পরিস্থিতি** তৈরি হতে পারে।


**3. Bounded Waiting**: কোনো process Critical Section-এ প্রবেশের অনুরোধ করার পরে, সে কতবার অন্য process-কে আগে যেতে দেবে তার একটি **সীমা (bound)** থাকতে হবে।

অর্থাৎ, কোনো process-কে অনির্দিষ্টকাল অপেক্ষা করানো যাবে না।
এই শর্ত পূরণ না হলে **Starvation** হতে পারে।

**তিনটি Requirement একসাথে দেখলে**

| Requirement          | প্রশ্ন যা সমাধান করে                                | ব্যর্থ হলে                                          |
| -------------------- | --------------------------------------------------- | --------------------------------------------------- |
| **Mutual Exclusion** | একসাথে দুজন Critical Section-এ ঢুকতে পারবে?         | Race Condition                                      |
| **Progress**         | Critical Section খালি থাকলে কেউ না কেউ ঢুকতে পারবে? | Indefinite Postponement বা Deadlock-এর মতো Blocking |
| **Bounded Waiting**  | কোনো Process কি অনির্দিষ্টকাল অপেক্ষা করবে?         | Starvation                                          |


Critical-Section Problem-এর একটি **সঠিক (Correct) Solution**-কে অবশ্যই **Mutual Exclusion**, **Progress**, এবং **Bounded Waiting**—এই তিনটি শর্ত পূরণ করতে হবে।

Solution-কে আরও একটি অনুমান ছাড়াই কাজ করতে হবে: **process-গুলোর আপেক্ষিক speed বা CPU-র সংখ্যা সম্পর্কে কোনো assumption করা যাবে না।**

**উদাহরণ — কেন Progress গুরুত্বপূর্ণ (Strict Alternation):**

```c
int turn = 0;                 // shared

// Process Pi (i = 0 বা 1, j = অন্যজন)
while (true) {
    while (turn != i) ;       // entry: নিজের পালা না আসা পর্যন্ত busy wait
    /* critical section */
    turn = j;                 // exit: পালা অন্যজনকে দাও
    /* remainder section */
}
```

* **Mutual exclusion ✔** — `turn` একসাথে দুটি মান হতে পারে না।
* **Progress ✘** — P0 critical section শেষ করে `turn = 1` দিল; P1 remainder section-এ ব্যস্ত, ঢুকতে চায় না। এখন P0 আবার ঢুকতে চাইলেও পারবে না, যদিও critical section খালি — remainder-এ থাকা process (P1) সিদ্ধান্তে বাধা দিচ্ছে।
* দুটি process-কে জোর করে পালাক্রমে চলতে হয় — তাই এটি সঠিক solution নয়। **Peterson's solution** এই সমস্যার সমাধান করে (নিচে আলাদা প্রশ্নে)।

**Mutex, Semaphore, Peterson's Algorithm, Monitor** ইত্যাদি synchronization mechanism এই লক্ষ্য অর্জনের জন্য ব্যবহৃত হয়। তবে কোনো mechanism বাস্তবে starvation-free হবে কি না বা bounded waiting নিশ্চিত করবে কি না, তা তার **implementation এবং scheduling policy**-এর উপর নির্ভর করে।



## 28. What is the difference between a mutex and a semaphore?
Mutex, semaphore এবং spinlock—সবই synchronization-এর জন্য ব্যবহৃত হয়। তবে এদের কাজের ধরন, ownership এবং ব্যবহারের ক্ষেত্র একে অপরের থেকে ভিন্ন।


**Mutex (Mutual Exclusion)**: Mutex হলো এমন একটি **lock** যা একই সময়ে শুধুমাত্র **একটি thread**-কে Critical Section-এ প্রবেশ করতে দেয়।

Mutex-এর সবচেয়ে গুরুত্বপূর্ণ বৈশিষ্ট্য হলো **Ownership**।

অর্থাৎ, **যে thread lock করবে, শুধুমাত্র সেই thread-ই unlock করতে পারবে।** (ধারণাগতভাবে এটাই নিয়ম; তবে default POSIX mutex এটি enforce করে না — অন্য thread unlock করলে undefined behavior; "error-checking", recursive ও robust type-এর mutex error (`EPERM`) ফেরত দেয়; undefined behavior শুধু NORMAL/DEFAULT type-এ। Java-র `ReentrantLock` অন্য thread unlock করলে `IllegalMonitorStateException` দেয়।)

Ownership-এর দুটি বড় সুবিধা: **priority inheritance** সম্ভব হয় (owner কে তা জানা থাকে বলে, দেখুন priority inversion প্রশ্ন), এবং **recursive/reentrant** mutex সম্ভব হয় (একই thread একই lock বারবার নিতে পারে)।

Mutex সবসময় **Binary** অবস্থায় থাকে—

* **Locked**
* **Unlocked**

তাই এটি মূলত **Mutual Exclusion** নিশ্চিত করার জন্য ব্যবহৃত হয়।


**Semaphore**: Semaphore হলো একটি **integer counter**, যা একসাথে একাধিক thread বা process-এর access নিয়ন্ত্রণ করতে ব্যবহৃত হয়।

Mutex-এর মতো এখানে **Ownership-এর ধারণা নেই।**

অর্থাৎ, যে thread `wait()` করেছে, সেই thread-ই `signal()` করবে—এমন কোনো বাধ্যবাধকতা নেই।

Semaphore সাধারণত দুটি operation ব্যবহার করে—

* **wait() (P operation, Dutch "proberen" = test)** → resource নেওয়ার চেষ্টা; না পেলে অপেক্ষা
* **signal() (V operation, "verhogen" = increment)** → resource ফেরত দেওয়া / একজন অপেক্ষমাণকে জাগানো

**Formal definition — দুই রূপ (exam-এ লিখতে হয়):**

```c
// ১. Busy-waiting (spinlock) রূপ — S কখনো negative হয় না
wait(S)   { while (S <= 0) ;  /* spin */   S--; }
signal(S) { S++; }

// ২. Blocking রূপ — CPU নষ্ট হয় না; S negative হতে পারে
typedef struct { int value; struct process *list; } semaphore;

wait(semaphore *S) {
    S->value--;
    if (S->value < 0) { add this process to S->list; block(); }
}
signal(semaphore *S) {
    S->value++;
    if (S->value <= 0) { remove a process P from S->list; wakeup(P); }
}
```

* `wait()` ও `signal()` নিজেই **atomic** হতে হবে — দুটি process একই সময়ে একই semaphore-এ এগুলো চালাতে পারবে না (না হলে semaphore নিজেই race-এর শিকার)। Kernel এটি নিশ্চিত করে (single CPU-তে interrupt disable, multi-core-এ spinlock/CAS দিয়ে)।
* Blocking রূপে **value negative হলে |value| = কতজন অপেক্ষা করছে**। যেমন value = −3 মানে 3টি process block হয়ে আছে।
* Busy-waiting-এর সমস্যা: অপেক্ষার সময় CPU নষ্ট হয়। তবে খুব ছোট critical section-এ এটি সুবিধাজনক, কারণ context switch লাগে না।

**Exam trap:** semaphore-এর initial value দিয়ে তার কাজ ঠিক হয় — **1** হলে mutual exclusion, **0** হলে signaling (একটি event ঘটার জন্য অপেক্ষা), **N** হলে N-টি resource-এর pool।

**Semaphore-এর সাধারণ ভুল ব্যবহার (exam-এ আসে):**

```c
// ১. দুই process বিপরীত ক্রমে wait → deadlock
//    P0: wait(S); wait(Q);      P1: wait(Q); wait(S);
//    P0 S নিল, P1 Q নিল → দুজনই চিরকাল অপেক্ষা

// ২. ক্রম উল্টে ফেলা → mutual exclusion নষ্ট (একাধিক process critical section-এ)
signal(mutex);  /* critical section */  wait(mutex);

// ৩. signal-এর জায়গায় wait → process চিরকাল block (deadlock)
wait(mutex);    /* critical section */  wait(mutex);

// ৪. wait বা signal বাদ দেওয়া → mutual exclusion নষ্ট বা deadlock
```

**Starvation (indefinite blocking):** semaphore-এর waiting list যদি **LIFO** ক্রমে চলে, প্রথমে অপেক্ষা শুরু করা process হয়তো কখনো জাগবে না — তাই সাধারণত FIFO queue ব্যবহার করা হয়।

![Mutex vs semaphore](./mutex_vs_semaphore.svg)


### What is the difference between a binary semaphore and a counting semaphore?

**Binary Semaphore**: Binary Semaphore-এর counter-এর মান শুধুমাত্র **0** অথবা **1** হতে পারে। এটি দেখতে অনেকটা Mutex-এর মতো হলেও একটি গুরুত্বপূর্ণ পার্থক্য রয়েছে।
এখানে Ownership নেই। তাই যে thread `wait()` করেছে, অন্য কোনো thread-ও `signal()` করতে পারে।
এই কারণে এটি **Producer–Consumer**, **Event Notification** বা **Thread Signaling**-এর মতো ক্ষেত্রেও ব্যবহার করা যায় (mutex দিয়ে যা করা যায় না)। তবে textbook-এ binary semaphore-এর প্রধান ব্যবহার হলো **mutual exclusion** (initial value 1, `wait()` দিয়ে ঢোকা, `signal()` দিয়ে বের হওয়া) — যেসব system-এ mutex নেই, সেখানে এটিই lock।

**Counting Semaphore**: Counting Semaphore-এর counter-এর available value **0 থেকে N** পর্যন্ত চলে (classical blocking implementation-এ value negative হয়ে অপেক্ষমাণদের সংখ্যাও বোঝায়)। এটি তখন ব্যবহার করা হয় যখন একই ধরনের **একাধিক resource** একসাথে ব্যবহার করার সুযোগ দিতে হয়।

![Binary vs counting semaphore](./binary_vs_counting_semaphore.svg)

উদাহরণ—

* 10টি Database Connection
* 5টি Printer
* 20টি Network Socket

যদি Semaphore-এর মান **10** হয়, তাহলে সর্বোচ্চ **10টি thread** একসাথে resource ব্যবহার করতে পারবে।

### Semaphore and shared-variable numericals (exam style)

**(a) Counting semaphore-এর final value** — blocking definition-এ প্রতিটি P (wait) value 1 কমায়, প্রতিটি V (signal) 1 বাড়ায়, ক্রম যা-ই হোক:

> **Final S = Initial S − (P-এর সংখ্যা) + (V-এর সংখ্যা)**

- S = 10, তারপর 6টি P ও 4টি V → 10 − 6 + 4 = **8**।
- **Negative variant:** S = 3, তারপর 7টি P ও 2টি V → 3 − 7 + 2 = **−2**। 7টি P-এর পর S = −4 (4টি process block); 2টি V দুজনকে জাগায় → S = −2, অর্থাৎ এখনো **2টি process waiting list-এ**। Blocking implementation-এ negative value-এর magnitude = অপেক্ষমাণ process-এর সংখ্যা।

**(b) Shared variable-এর min/max final value** — `x++` আসলে তিনটি ধাপ: `load r = x` → `r = r + 1` → `store x = r`। x = 0, দুটি thread A ও B প্রত্যেকে synchronization ছাড়া 5 বার `x++` করে:

- **Maximum = 10** — কোনো overlap না হলে (A-র 5টি, তারপর B-র 5টি) কোনো update হারায় না।
- **Minimum = 2** (1 নয়) — এই interleaving-এ:
  1. A load করে 0 (register-এ রাখে, store করেনি)।
  2. B তার প্রথম 4টি increment পুরো করে → x = 4।
  3. A store করে 1 → x = 1 (B-র 4টি update হারাল)।
  4. B তার 5ম increment-এর load করে 1 (store করেনি)।
  5. A বাকি 4টি increment পুরো করে → x = 5।
  6. B store করে 2 → **x = 2**।
- **1 কেন অসম্ভব:** শেষ store-টি কোনো thread-এর শেষ (5ম) increment-এর। তার load-এর আগে ওই thread নিজে অন্তত একবার store করেছে, আর প্রতিটি store-এর মান ≥ 1 — তাই সেই load ≥ 1 পড়ে, final ≥ 2। সব সম্ভাব্য final value: **2 থেকে 10**-এর যেকোনো মান।
- **Variant:** x = 0, A একবার `x++`, B একবার `x--` → সম্ভাব্য final value **−1, 0, 1** (0 হয় শুধু serial হলে; বাকি দুটি lost update)।

**Exam trap:** semaphore-এর final value P/V-এর ক্রমের ওপর নির্ভর করে না, কিন্তু shared variable-এর final value interleaving-এর ওপর নির্ভর করে। দুই thread × n increment (n ≥ 2)-এ minimum **2**, 1 নয়; আর n = 1 হলে minimum 1। Busy-waiting definition-এ S কখনো negative হয় না — তখন অপেক্ষমাণরা spin করছে, value 0-তে থাকে।


### What is the difference between a mutex and a spinlock, and when would you use each?

**Spinlock**: Spinlock-ও Mutual Exclusion নিশ্চিত করার জন্য ব্যবহৃত হয়।
তবে Mutex-এর মতো waiting thread-কে **sleep** করানো হয় না।
বরং thread বারবার lock available হয়েছে কিনা পরীক্ষা করতে থাকে। একে **Busy Waiting** বা **Spinning** বলা হয়।
এতে waiting অবস্থায় CPU continuously ব্যবহার হয়।

Spinlock সাধারণত **খুব অল্প সময়ের জন্য lock ধরে রাখার ক্ষেত্রে**, বিশেষ করে **kernel** বা **low-level system programming**-এ ব্যবহৃত হয়, যেখানে sleep করা সম্ভব নয় বা context-switch overhead lock hold-time-এর চেয়ে বেশি হতে পারে। Interrupt context-এ spinlock ব্যবহার করলে interrupt/preemption rules সঠিকভাবে মানতে হয়; interrupted code একই lock ধরে থাকলে ordinary spinlock deadlock করতে পারে।

**গুরুত্বপূর্ণ নিয়ম:**

* **Single-CPU system-এ spinlock অর্থহীন** (preemption বন্ধ না করলে): lock holder চলতেই পারছে না, কারণ CPU-তে তো spinner ঘুরছে — তাই spin করা শুধু time slice নষ্ট। এজন্য uniprocessor kernel-এ spinlock আসলে শুধু preemption বন্ধ করে।
* **Spinlock ধরে রেখে কখনো sleep/block করা যাবে না** — অন্য CPU-গুলো অনির্দিষ্টকাল spin করবে।
* **কখন কোনটি:** lock hold-time < দুটি context switch-এর সময় এবং multi-core → **spinlock**; lock অনেকক্ষণ ধরা থাকতে পারে বা holder block হতে পারে (I/O) → **mutex**। আধুনিক mutex প্রায়ই **adaptive**: কিছুক্ষণ spin করে, তারপর sleep করে।

**সবকিছু একসাথে তুলনা**

| বৈশিষ্ট্য                   | Mutex                              | Binary Semaphore                      | Counting Semaphore       | Spinlock                                             |
| --------------------------- | ---------------------------------- | ------------------------------------- | ------------------------ | ---------------------------------------------------- |
| Ownership                   | আছে (Lock করা thread-ই Unlock করে) | নেই                                   | নেই                      | সাধারণত Lock করা thread-ই Unlock করে                 |
| Counter Range               | 0 / 1                              | 0 / 1                                 | 0 থেকে N                 | 0 / 1                                                |
| Contention behavior         | সাধারণত block/park; adaptive mutex briefly spin করতে পারে | সাধারণত block/park | সাধারণত block/park | Busy Waiting (Spin)                                  |
| Waiting-এর সময় CPU ব্যবহার | খুব কম                             | খুব কম                                | খুব কম                   | বেশি (Continuous CPU Use)                            |
| Scheduler-এর সাহায্য        | লাগে                               | লাগে                                  | লাগে                     | Waiting-এর সময় লাগে না                              |
| মূল ব্যবহার                 | Mutual Exclusion                   | Mutual Exclusion (textbook) ও Signaling | Resource Pool Management | Kernel, Interrupt Handler, Low-level Synchronization |


**সংক্ষেপে**

* **Mutex** হলো **Ownership**-সহ একটি lock, যা একই সময়ে শুধুমাত্র একটি thread-কে Critical Section-এ প্রবেশ করতে দেয়।
* **Binary Semaphore** দেখতে Mutex-এর মতো (এবং textbook-এ এটি মূলত **mutual exclusion**-এর জন্যই — যেসব system-এ mutex নেই সেখানে এটিই lock), কিন্তু এতে Ownership নেই বলে **signaling**-এর জন্যও (এক thread অপেক্ষা করে, অন্য thread জানায়) ব্যবহার করা যায়।
* **Counting Semaphore** একাধিক একই ধরনের resource (Resource Pool) নিয়ন্ত্রণ করতে ব্যবহৃত হয়।
* **Spinlock** waiting-এর সময় sleep না করে **Busy Waiting** করে। তাই এটি খুব স্বল্প সময়ের lock এবং kernel-level programming-এর জন্য উপযুক্ত, যেখানে context switch-এর overhead এড়ানো গুরুত্বপূর্ণ।


## 29. What are monitors, and how do they simplify synchronization compared to raw semaphores?

**Monitor** হলো একটি **high-level synchronization construct**, যা shared data, সেই data access করার procedures (methods), এবং synchronization mechanism-কে একটি **একক unit**-এর মধ্যে সংগঠিত করে।

Monitor-এর সবচেয়ে বড় বৈশিষ্ট্য হলো **automatic mutual exclusion**।

অর্থাৎ, কোনো thread monitor-এর একটি procedure-এ প্রবেশ করলে monitor নিজেই lock নিয়ে নেয় এবং procedure শেষ হলে lock স্বয়ংক্রিয়ভাবে ছেড়ে দেয়। ফলে programmer-কে আলাদাভাবে `lock()` বা `unlock()` লিখতে হয় না।

![Monitor structure vs semaphore](./monitor_structure_vs_semaphore.svg)


**Monitor কেন Semaphore-এর চেয়ে সহজ?**

Raw **Semaphore** ব্যবহার করলে programmer-কে প্রতিটি `wait()` এবং `signal()` নিজে সঠিকভাবে ব্যবহার করতে হয়।

যদি একটি `wait()` বা `signal()` ভুল জায়গায় লেখা হয়, তাহলে **Race Condition**, **Deadlock** বা **Synchronization Error** হওয়ার সম্ভাবনা থাকে।

Monitor এই কাজগুলো অনেক সহজ করে দেয়।

Programmer শুধুমাত্র shared data নিয়ে কাজ করেন, আর mutual exclusion-এর দায়িত্ব language বা runtime নিজেই পরিচালনা করে।


**Condition Variable কীভাবে কাজ করে?**

শুধু Mutual Exclusion থাকলেই সব synchronization problem সমাধান হয় না।

উদাহরণস্বরূপ—

* Buffer খালি থাকলে Consumer কী করবে?
* Buffer পূর্ণ থাকলে Producer কী করবে?

এই ধরনের **condition-based waiting** পরিচালনা করার জন্য Monitor-এর ভিতরে **Condition Variable** ব্যবহার করা হয়।

Condition Variable মূলত একটি **waiting queue**, যেখানে অপেক্ষমাণ thread-গুলো রাখা হয়।

এটি সাধারণত দুটি operation support করে—

* **wait()**
* **signal()** (বা **notify()**)

![Monitor internal queues](./monitor_internal_queues.svg)


**wait()**

যখন কোনো thread `wait()` করে,

* Monitor-এর lock স্বয়ংক্রিয়ভাবে ছেড়ে দেয়।
* Thread waiting state-এ চলে যায়।

এটি অত্যন্ত গুরুত্বপূর্ণ।

কারণ lock ছাড়া না হলে অন্য thread Monitor-এ প্রবেশ করে condition পরিবর্তন করতে পারত না।


**signal() / notify()**

যখন অন্য কোনো thread `signal()` করে,

* Waiting thread-টিকে runnable/eligible করা হয়; waiter না থাকলে signal সাধারণত remembered থাকে না।
* Java/POSIX-এর মতো common **Mesa-style semantics**-এ জেগে ওঠা thread-কে monitor lock পুনরায় acquire করতে হয়, তাই সেটি সঙ্গে সঙ্গে execution শুরু করে না।
* Classical **Hoare-style monitor**-এ control সরাসরি signaled thread-এর কাছে transfer হতে পারে।

এই semantic difference এবং spurious wakeup-এর কারণে condition জেগে ওঠার পর predicate আবার check করা জরুরি।


**Bounded Buffer উদাহরণ**

ধরুন একটি **Bounded Buffer** আছে।

* Buffer পূর্ণ হলে Producer `notFull.wait()` করে অপেক্ষা করবে।
* Consumer একটি item remove করলে `notFull.signal()` করে Producer-কে জাগাবে।

অন্যদিকে,

* Buffer খালি থাকলে Consumer `notEmpty.wait()` করবে।
* Producer নতুন item যোগ করার পরে `notEmpty.signal()` দিয়ে Consumer-কে জাগাবে।

এভাবে Producer এবং Consumer নিরাপদভাবে একই buffer ব্যবহার করতে পারে।


**Semaphore বনাম Monitor**

| বিষয়                 | Raw Semaphore                                              | Monitor                                                                                                                     |
| --------------------- | ---------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| Mutual Exclusion      | Programmer নিজে `wait()` / `signal()` দিয়ে নিয়ন্ত্রণ করে | Automatically নিশ্চিত হয়                                                                                                   |
| Lock Management       | Manual                                                     | Automatic                                                                                                                   |
| Synchronization Error | হওয়ার সম্ভাবনা বেশি                                       | তুলনামূলক কম                                                                                                                |
| Condition Waiting     | Programmer নিজে manage করে                                 | Condition Variable দিয়ে করা হয়                                                                                            |
| Encapsulation         | Shared data ও synchronization আলাদা                        | Shared data + procedures + synchronization একসাথে থাকে                                                                      |
| Language Support      | Low-level primitive                                        | Java (`synchronized`), C# (`lock`), C++ (`std::mutex` + `std::condition_variable`) দিয়ে monitor-style pattern implement করা যায় |


**কেন `while` ব্যবহার করা হয়?**

Condition Variable ব্যবহার করার সময় `wait()` সাধারণত **`while` loop**-এর ভিতরে লেখা হয়।

```java
// ভুল — একবার জেগেই ধরে নেওয়া হলো buffer-এ item আছে
if (buffer.isEmpty())
    notEmpty.await();          // java.util.concurrent.locks.Condition

// সঠিক — জেগে উঠে আবার শর্ত যাচাই
while (buffer.isEmpty())
    notEmpty.await();
```

(Java-তে `Condition` object-এর method হলো `await()`/`signal()`/`signalAll()`; `wait()`/`notify()` হলো `synchronized` monitor-এর method। `Condition`-এর ওপর `wait()` call করলে `IllegalMonitorStateException` হয়।)

এর কারণ—

* **Spurious Wakeup** হতে পারে।
* অন্য কোনো thread আগে condition পরিবর্তন করে ফেলতে পারে।

তাই thread জেগে ওঠার পরে condition আবার পরীক্ষা করা প্রয়োজন।

### What is the difference between Hoare and Mesa monitor semantics?

`signal()` call হওয়ার পর **কে চলবে** — signaler নাকি জাগানো thread — তার ওপর ভিত্তি করে দুই ধরনের semantics:

| বিষয় | Hoare (signal-and-wait) | Mesa (signal-and-continue) |
|---|---|---|
| Signal-এর পর | Signaler সাথে সাথে block হয়, জাগানো thread তৎক্ষণাৎ চলে | Signaler চলতেই থাকে; জাগানো thread শুধু ready হয় |
| Condition জাগার পরও সত্য? | **হ্যাঁ, guaranteed** | **না** — মাঝে অন্য thread বদলে দিতে পারে |
| Wait লেখার নিয়ম | `if` যথেষ্ট | **`while` বাধ্যতামূলক** |
| Context switch | বেশি | কম |
| ব্যবহার | তাত্ত্বিক / textbook | Java, POSIX pthreads, C# — বাস্তবের প্রায় সব |

### What are the key rules of condition variables?

* **`wait()` atomically lock ছেড়ে দেয় এবং ঘুমায়** — এই দুটি কাজ আলাদা হলে, lock ছাড়া ও ঘুমানোর মাঝে আসা signal হারিয়ে যেত (**lost wakeup**)। জেগে উঠে return করার আগে lock আবার acquire করে।
* **`signal()`** একজন অপেক্ষমাণকে জাগায়; **`broadcast()`** (`signalAll()`/`notifyAll()`) সবাইকে জাগায়। একাধিক ভিন্ন শর্তে thread অপেক্ষা করলে broadcast নিরাপদ, তবে **thundering herd** (সবাই জেগে আবার ঘুমাতে যায়) overhead আনে।
* **Semaphore-এর signal "মনে থাকে", condition variable-এর signal থাকে না:** semaphore-এ `signal()` count বাড়ায়, পরে আসা `wait()` সেটি পায়। Condition variable-এ কেউ অপেক্ষা না করলে `signal()`-এর কোনো প্রভাব নেই — হারিয়ে যায়। তাই condition variable-কে সবসময় একটি shared **predicate** (যেমন `count == 0`) ও lock-এর সাথে ব্যবহার করতে হয়।

**Bounded buffer — Java monitor (`synchronized`) দিয়ে সম্পূর্ণ code:**

```java
class BoundedBuffer<T> {
    private final Object[] items;
    private int count = 0, putIndex = 0, takeIndex = 0;

    BoundedBuffer(int capacity) { items = new Object[capacity]; }

    public synchronized void put(T item) throws InterruptedException {
        while (count == items.length) wait();      // buffer পূর্ণ → অপেক্ষা
        items[putIndex] = item;
        putIndex = (putIndex + 1) % items.length;
        count++;
        notifyAll();                               // অপেক্ষমাণ consumer-কে জাগাও
    }

    @SuppressWarnings("unchecked")
    public synchronized T take() throws InterruptedException {
        while (count == 0) wait();                 // buffer খালি → অপেক্ষা
        T item = (T) items[takeIndex];
        takeIndex = (takeIndex + 1) % items.length;
        count--;
        notifyAll();                               // অপেক্ষমাণ producer-কে জাগাও
        return item;
    }
}
```

এখানে `synchronized` monitor lock দেয়, আর `wait()`/`notifyAll()` দুই ধরনের অপেক্ষা (পূর্ণ/খালি) একটিই condition queue দিয়ে সামলায় — তাই `notify()` নয়, `notifyAll()` নিরাপদ। আলাদা `notFull`/`notEmpty` condition চাইলে `ReentrantLock` + দুটি `Condition` ব্যবহার করতে হয় (`ArrayBlockingQueue` এভাবেই লেখা)।


**সংক্ষেপে**

Monitor হলো **Semaphore-এর তুলনায় আরও উচ্চস্তরের (high-level), structured এবং নিরাপদ synchronization mechanism**।

এখানে **Mutual Exclusion** স্বয়ংক্রিয়ভাবে পরিচালিত হয় এবং **Condition Variable** ব্যবহার করে thread-গুলোর মধ্যে নিরাপদ synchronization নিশ্চিত করা হয়। ফলে programmer-কে lock management-এর পরিবর্তে মূল program logic-এর উপর বেশি মনোযোগ দিতে হয় এবং synchronization-সংক্রান্ত ভুল হওয়ার সম্ভাবনা উল্লেখযোগ্যভাবে কমে যায়।

---

**Preemptive বনাম non-preemptive kernel:** **non-preemptive kernel**-এ kernel mode-এ চলমান process-কে মাঝপথে থামানো যায় না (সে নিজে বের হওয়া, block হওয়া বা CPU ছাড়া পর্যন্ত) — তাই single CPU-তে kernel data structure-এ race condition প্রায় হয়ই না। **Preemptive kernel**-এ (আধুনিক Linux, Windows) তা সম্ভব, তাই kernel-এর ভেতরেও সাবধানে locking লাগে — বিনিময়ে বেশি responsive ও real-time-এর উপযোগী।


## 30. What is Peterson's solution to the critical-section problem?

**Peterson's solution** হলো **দুটি process**-এর জন্য একটি software-only (কোনো বিশেষ hardware instruction ছাড়া) critical-section solution, যা তিনটি requirement-ই পূরণ করে। দুটি shared variable ব্যবহার করে:

* `boolean flag[2]` — `flag[i] = true` মানে Pi ঢুকতে **চায়**
* `int turn` — কার **পালা** (দুজনই চাইলে কে আগে যাবে)

```c
// Process Pi  (j = 1 − i, অর্থাৎ অন্য process)
while (true) {
    flag[i] = true;            // আমি ঢুকতে চাই
    turn = j;                  // কিন্তু আগে আপনাকে সুযোগ দিচ্ছি (ভদ্রতা)
    while (flag[j] && turn == j)
        ;                      // অন্যজন চাইলে এবং তার পালা হলে অপেক্ষা

    /* critical section */

    flag[i] = false;           // আমার কাজ শেষ
    /* remainder section */
}
```

### How does Peterson's solution satisfy all three requirements?

* **Mutual exclusion:** দুজনই critical section-এ থাকতে হলে দুজনের loop-ই ভাঙতে হবে, অর্থাৎ P0-এর জন্য `turn == 0` এবং P1-এর জন্য `turn == 1` — একই সময়ে দুটোই সত্য হওয়া অসম্ভব (`turn` একটি মানই রাখে)। শেষে যে `turn` লিখেছে, সে অপেক্ষা করে।
* **Progress:** Pi আটকে থাকে শুধু যদি `flag[j] == true` **এবং** `turn == j`। Pj ঢুকতে না চাইলে `flag[j] = false`, তাই Pi সাথে সাথে ঢোকে — remainder-এ থাকা process বাধা দেয় না (strict alternation-এর সমস্যা নেই)।
* **Bounded waiting:** Pj বের হয়ে আবার ঢুকতে চাইলে সে নিজেই `turn = i` সেট করে, তাই Pi **সর্বোচ্চ একবার** অপেক্ষার পরই ঢোকে।

### Why doesn't Peterson's solution work reliably on modern hardware?

আধুনিক CPU ও compiler performance-এর জন্য **independent memory operation-এর ক্রম বদলাতে (reorder)** পারে। Pi-এর `flag[i] = true` ও `turn = j` লেখা যদি অন্য core-এ উল্টো ক্রমে দৃশ্যমান হয়, দুটি process একসাথে critical section-এ ঢুকে যেতে পারে। x86-এর মতো strongly-ordered (TSO) CPU-তেও এটি ভাঙে: store buffer-এর কারণে নিজের store (`flag[i]`, `turn`) অন্য core-এ দৃশ্যমান হওয়ার আগেই পরের load (`flag[j]` পড়া) হয়ে যেতে পারে (**store→load reordering**) — তখন দুজনই অন্যের `flag` false দেখে ঢুকে পড়ে। সমাধান: **full memory barrier/fence** — x86-এ `mfence`, বা C11/C++ `seq_cst` atomic (Java-তে `volatile`) ব্যবহার করা। তাই Peterson's solution মূলত **ধারণা বোঝানোর** জন্য; বাস্তবে hardware atomic instruction ব্যবহৃত হয়। এটি busy waiting-ও করে এবং শুধু দুটি process-এর জন্য (n process-এর জন্য generalization হলো Bakery algorithm)।

**Dekker's algorithm:** দুটি process-এর জন্য **প্রথম সঠিক software-only** mutual-exclusion solution (ডাচ গণিতবিদ Th. J. Dekker, Dijkstra প্রকাশ করেন) — `flag[2]` ও `turn` ব্যবহার করে, কিন্তু Peterson-এর চেয়ে জটিল (অপেক্ষার সময় নিজের flag সাময়িক নামিয়ে আবার তোলে)। Peterson (1981) একই লক্ষ্য অনেক সরলভাবে অর্জন করে। MCQ: "First correct software solution to the critical-section problem for two processes" → **Dekker's algorithm**।

---

## 31. What hardware support exists for synchronization (test-and-set, compare-and-swap)?

Software-only solution ধীর ও hardware reordering-এ ভাঙে, তাই CPU এমন **atomic instruction** দেয় যা একটি memory word **পড়া ও লেখা একটি অবিভাজ্য ধাপে** করে — অন্য কোনো core মাঝখানে ঢুকতে পারে না।

### How do test-and-set and compare-and-swap work?

```c
// Test-and-Set: পুরনো মান ফেরত দেয় এবং target-কে true করে — atomically
bool test_and_set(bool *target) {
    bool rv = *target;
    *target = true;
    return rv;
}

// Spinlock (lock = false দিয়ে শুরু)
while (test_and_set(&lock)) ;    // false ফেরত পেলে lock আমার
/* critical section */
lock = false;

// Compare-and-Swap: শুধু যদি মান expected-এর সমান হয়, তবেই নতুন মান বসাও
int compare_and_swap(int *value, int expected, int new_value) {
    int temp = *value;
    if (*value == expected) *value = new_value;
    return temp;                 // সবসময় পুরনো মান ফেরত
}

while (compare_and_swap(&lock, 0, 1) != 0) ;   // 0 ছিল → আমি 1 বসালাম → lock আমার
/* critical section */
lock = 0;
```

* এই সাধারণ lock-গুলো **mutual exclusion ও progress** পূরণ করে, কিন্তু **bounded waiting নয়** — একটি unlucky process বারবার হারতে পারে। (Bounded-waiting সংস্করণে একটি `waiting[n]` array দিয়ে বের হওয়ার সময় পরের অপেক্ষমাণকে সরাসরি পালা দেওয়া হয়।)
* বাস্তব instruction: x86-এ `XCHG`, `LOCK CMPXCHG`; ARMv7-এ `LDREX/STREX` (load-linked/store-conditional), ARMv8-এ `LDXR/STXR` বা LSE extension-এর `CAS` instruction।

### What are atomic variables, and how does a CAS loop work?

Atomic variable (C++ `std::atomic`, Java `AtomicInteger`) CAS-এর ওপর তৈরি — lock ছাড়াই একটি variable নিরাপদে update করে:

```java
// AtomicInteger.incrementAndGet()-এর মূল idea — CAS loop
int oldValue, newValue;
do {
    oldValue = counter.get();
    newValue = oldValue + 1;
} while (!counter.compareAndSet(oldValue, newValue));   // মাঝে কেউ বদলালে আবার চেষ্টা
```

এটিই **lock-free** programming-এর ভিত্তি: কেউ block হয় না, সংঘর্ষ হলে শুধু retry। Contention কম হলে lock-এর চেয়ে দ্রুত; অনেক বেশি contention-এ বারবার retry-তে CPU নষ্ট হয়।

### What is the ABA problem?

CAS শুধু দেখে "মান কি এখনো A?" — কিন্তু মাঝখানে মান A → B → A হয়ে ফিরে এলে CAS ভুলভাবে সফল হয়, যদিও data structure বদলে গেছে (যেমন lock-free stack-এ একটি node free হয়ে একই address-এ নতুন node বসেছে)। সমাধান: মানের সাথে একটি **version counter/stamp** রাখা (Java `AtomicStampedReference`), অথবা safe memory reclamation (hazard pointer)।

### What is a memory barrier?

**Memory barrier (fence)** একটি instruction যা নিশ্চিত করে barrier-এর আগের সব memory operation পরেরগুলোর আগে সম্পূর্ণ ও অন্য core-এ দৃশ্যমান হবে। Strongly-ordered (x86) CPU-তে কম লাগে, weakly-ordered (ARM) CPU-তে বেশি। Java-তে `volatile` write/read এবং `synchronized` block-এর শুরু/শেষে JVM নিজেই barrier বসায় — তাই `volatile` **visibility ও ordering** দেয়, কিন্তু `count++`-এর মতো compound operation-কে **atomic করে না**।

---

## 32. How is the Producer–Consumer (Bounded-Buffer) problem solved with semaphores?

**সমস্যা:** n-slot-এর একটি shared buffer। Producer item রাখে, Consumer item নেয়। শর্ত: buffer পূর্ণ হলে producer অপেক্ষা করবে, খালি হলে consumer অপেক্ষা করবে, এবং buffer-এ একসাথে একজনই কাজ করবে।

**তিনটি semaphore:**

| Semaphore | Initial | কাজ |
|---|---|---|
| `mutex` | 1 | Buffer-এ mutual exclusion |
| `empty` | n | কতগুলো **খালি** slot আছে |
| `full` | 0 | কতগুলো **ভরা** slot আছে |

```c
// Producer
while (true) {
    item = produce_item();
    wait(empty);        // খালি slot না থাকলে অপেক্ষা
    wait(mutex);
    add_to_buffer(item);
    signal(mutex);
    signal(full);       // একটি ভরা slot বাড়ল → consumer জাগতে পারে
}

// Consumer
while (true) {
    wait(full);         // ভরা slot না থাকলে অপেক্ষা
    wait(mutex);
    item = remove_from_buffer();
    signal(mutex);
    signal(empty);      // একটি খালি slot বাড়ল → producer জাগতে পারে
    consume_item(item);
}
```

### Why does the order of wait() calls matter here?

Producer-এ `wait(mutex)` যদি `wait(empty)`-এর **আগে** লেখা হয়:

1. Buffer পূর্ণ; producer `mutex` নিল, তারপর `wait(empty)`-এ block হলো — **mutex ধরে রেখেই**।
2. Consumer `wait(full)` পার হলো, কিন্তু `wait(mutex)`-এ block — mutex তো producer-এর কাছে।
3. কেউ এগোতে পারে না → **deadlock**।

**নিয়ম:** counting semaphore (`empty`/`full`)-এর wait **আগে**, `mutex`-এর wait **পরে**। `signal()`-এর ক্রম বদলালে deadlock হয় না (signal কখনো block করে না), শুধু সামান্য efficiency প্রভাবিত হয়।

**বাস্তব প্রয়োগ:** Java `BlockingQueue` (`ArrayBlockingQueue`), Go buffered channel, message queue, thread pool-এর task queue, OS-এর pipe buffer — সবই producer-consumer।

---

## 33. What is the Readers–Writers problem, and how is it solved?

**সমস্যা:** একটি shared data (যেমন database)। অনেক **reader একসাথে** পড়তে পারে (data বদলায় না), কিন্তু **writer-এর exclusive access** লাগে — writer লেখার সময় অন্য কোনো reader বা writer থাকতে পারবে না।

**First readers-writers solution (reader preference):**

```c
semaphore rw_mutex = 1;   // writer-এর exclusive access (প্রথম reader-ও এটি নেয়)
semaphore mutex = 1;      // read_count রক্ষা করে
int read_count = 0;

// Writer
wait(rw_mutex);
    /* writing */
signal(rw_mutex);

// Reader
wait(mutex);
read_count++;
if (read_count == 1) wait(rw_mutex);   // প্রথম reader writer-দের আটকায়
signal(mutex);
    /* reading — অনেক reader একসাথে */
wait(mutex);
read_count--;
if (read_count == 0) signal(rw_mutex); // শেষ reader writer-দের ছাড়ে
signal(mutex);
```

### What starvation risks exist in readers-writers solutions?

| Variant | নিয়ম | কে starve করতে পারে |
|---|---|---|
| **First (reader preference)** | একজন reader ভেতরে থাকলে নতুন reader-রাও ঢুকে যায় | **Writer** — reader-এর ধারা না থামলে writer কখনো ঢোকে না |
| **Second (writer preference)** | একজন writer অপেক্ষা করলে নতুন reader ঢুকতে পারে না | **Reader** |
| Fair (FIFO queue) | আসার ক্রম অনুযায়ী | কেউ না, কিন্তু concurrency কম |

**বাস্তবে:** **reader-writer lock** — Java `ReentrantReadWriteLock`, POSIX `pthread_rwlock_t`, Linux kernel `rwlock`/`seqlock`। এটি উপকারী যখন **read অনেক বেশি, write কম** (যেমন cache, configuration); write-heavy workload-এ সাধারণ mutex-এর চেয়ে ধীর হতে পারে, কারণ rwlock-এর নিজস্ব overhead বেশি।

---

## 34. What is the Dining Philosophers problem, and how can deadlock be avoided?

**সমস্যা:** 5 জন philosopher গোল টেবিলে, প্রতি দুজনের মাঝে একটি করে chopstick (মোট 5টি)। খেতে **দুটি** chopstick (বাম ও ডান) লাগে। এটি **একাধিক resource-এর মধ্যে deadlock ও starvation-মুক্ত বণ্টনের** classic মডেল।

**Naive solution (deadlock হয়):**

```c
semaphore chopstick[5] = {1, 1, 1, 1, 1};

// Philosopher i
while (true) {
    wait(chopstick[i]);               // বাম
    wait(chopstick[(i + 1) % 5]);     // ডান
    /* eat */
    signal(chopstick[i]);
    signal(chopstick[(i + 1) % 5]);
    /* think */
}
```

পাঁচজনই একসাথে বাম chopstick তুললে প্রত্যেকে ডানেরটার জন্য অপেক্ষা করবে, যেটি পাশের জনের হাতে — **circular wait → deadlock**। চারটি Coffman condition-ই উপস্থিত।

### What are the solutions to the Dining Philosophers problem?

| সমাধান | কীভাবে | কোন condition ভাঙে |
|---|---|---|
| সর্বোচ্চ **4 জন** একসাথে টেবিলে (semaphore `room = 4`) | অন্তত একজন সবসময় দুটি chopstick পাবে | Circular wait |
| **Asymmetric:** বিজোড় philosopher আগে বাম, জোড় আগে ডান তোলে | সবাই একই দিকে ঘুরে অপেক্ষা করতে পারে না | Circular wait (resource ordering) |
| **দুটিই একসাথে তোলা** — শুধু দুটিই free থাকলে (critical section বা monitor-এ) | কেউ একটি ধরে রেখে অপেক্ষা করে না | Hold and wait |

**Monitor solution (state-based):** প্রতিটি philosopher-এর state `THINKING / HUNGRY / EATING`। `pickup(i)`-এ state HUNGRY করে `test(i)` call — যদি দুই পাশের কেউ EATING না হয়, তবেই EATING; নইলে condition-এ অপেক্ষা। `putdown(i)`-এ দুই পাশের প্রতিবেশীর জন্য `test()` চালানো হয়।

**Exam trap:** এই সমাধানগুলো **deadlock-free**, কিন্তু সবগুলো **starvation-free নয়** — দুই প্রতিবেশী পালাক্রমে খেতে থাকলে মাঝের জন কখনো দুটি chopstick একসাথে free পায় না।

---

## 35. What is priority inversion, and how is it solved?

**Priority inversion** ঘটে যখন একটি **high-priority** task এমন একটি lock-এর জন্য অপেক্ষা করে যা একটি **low-priority** task ধরে আছে — আর এর মধ্যে একটি **medium-priority** task (যার lock লাগে না) low-priority task-কে preempt করে চলতে থাকে। ফলে high-priority task কার্যত medium-priority task-এর জন্য অপেক্ষা করে, এবং অপেক্ষা **অনির্দিষ্ট (unbounded)** হতে পারে।

```text
priority:  H > M > L
1. L lock R নেয়
2. H আসে, L-কে preempt করে, R চায় → block (R তো L-এর কাছে)
3. M আসে; L-এর চেয়ে বেশি priority, তাই M চলে — L চলতে পারে না, R ছাড়তে পারে না
4. H অপেক্ষা করছে M-এর জন্য, যদিও M-এর সাথে H-এর কোনো সম্পর্ক নেই
```

### What happened on the Mars Pathfinder?

1997 সালে NASA-র Mars Pathfinder বারবার নিজে থেকে **reset** হচ্ছিল। কারণ: একটি low-priority meteorological task একটি shared bus-এর mutex ধরে রাখত, high-priority bus management task সেটির জন্য অপেক্ষা করত, আর মাঝে medium-priority communication task চলতে থাকত। High-priority task সময়মতো চলতে না পারায় **watchdog timer** system reset করে দিত। সমাধান: পৃথিবী থেকে VxWorks RTOS-এ সেই mutex-এর **priority inheritance** option চালু করা হয়।

### What are priority inheritance and priority ceiling?

* **Priority inheritance:** যখন একটি high-priority task কোনো lock-এর জন্য অপেক্ষা করে, lock-ধারী low-priority task **সাময়িকভাবে সেই high priority পায়**। ফলে M তাকে preempt করতে পারে না; L দ্রুত কাজ শেষ করে lock ছাড়ে, তারপর তার আসল priority ফিরে আসে।
* **Priority ceiling protocol:** প্রতিটি lock-এর একটি "ceiling" থাকে = যারা lock-টি ব্যবহার করতে পারে তাদের সর্বোচ্চ priority। Lock নেওয়ামাত্র task ceiling priority-তে চলে — এটি **immediate ceiling** (highest-locker) রূপ, POSIX-এ `PTHREAD_PRIO_PROTECT`। মূল **Priority Ceiling Protocol**-এ (Sha, Rajkumar, Lehoczky) একটি task lock নিতে পারে শুধু যদি তার priority অন্য task-দের ধরে রাখা সব lock-এর ceiling-এর চেয়ে বেশি হয়, এবং তার priority বাড়ে কেবল তখন যখন সে কোনো বেশি priority-র task-কে আটকায়। এটি deadlock-ও প্রতিরোধ করে, তবে আগে থেকে জানতে হয় কে কোন lock ব্যবহার করবে।

এজন্যই **owner-যুক্ত mutex** (দেখুন mutex vs semaphore) priority inheritance সমর্থন করতে পারে, কিন্তু semaphore পারে না — semaphore-এর কোনো নির্দিষ্ট owner নেই যাকে priority দেওয়া যায়। Linux-এ `PTHREAD_PRIO_INHERIT` mutex attribute ও kernel `rt_mutex` এটি দেয়।

---

## 36. What other synchronization tools are used in practice, and how do you choose?

| Tool | কাজ | উদাহরণ / API | কখন |
|---|---|---|---|
| **Mutex / Lock** | একজন একসাথে | `pthread_mutex`, Java `synchronized`, `ReentrantLock` | সাধারণ shared state রক্ষা |
| **Spinlock** | Busy-wait lock | Linux kernel `spin_lock` | খুব ছোট critical section, multi-core, sleep অসম্ভব |
| **Semaphore** | N জন একসাথে / signaling | `sem_wait`, Java `Semaphore` | Resource pool (connection, rate limit) |
| **Condition variable** | শর্ত সত্য হওয়া পর্যন্ত অপেক্ষা | `pthread_cond`, `Condition.await()` | Queue খালি/পূর্ণ, কোনো state-এর জন্য অপেক্ষা |
| **Read-write lock** | অনেক reader বা একজন writer | `ReentrantReadWriteLock`, `pthread_rwlock` | Read-heavy shared data |
| **Barrier** | সবাই একটি বিন্দুতে না পৌঁছানো পর্যন্ত অপেক্ষা | `CyclicBarrier`, `pthread_barrier` | Parallel algorithm-এর phase শেষ |
| **Latch** | N টি event ঘটার পর একবার খোলে | Java `CountDownLatch` | "সব service চালু হলে শুরু করো" |
| **Atomic variable** | Lock ছাড়া একটি variable update | `AtomicInteger`, `std::atomic` | Counter, flag, simple CAS |

**Java-তে `synchronized` বনাম `ReentrantLock`:** `ReentrantLock` অতিরিক্ত দেয় — `tryLock()` (না পেলে অপেক্ষা না করে ফেরে, deadlock এড়াতে কাজের), timeout, interruptible wait, fairness option, এবং একাধিক `Condition`। বিনিময়ে `unlock()` নিজে `finally`-তে লিখতে হয়; `synchronized` এটি স্বয়ংক্রিয়ভাবে করে।

**Common interview mistakes:**

* `volatile` দিয়ে `count++` safe করা যায় — **ভুল**; `volatile` শুধু visibility দেয়, atomicity নয়।
* Lock ছাড়াই `if (map.containsKey(k)) map.put(...)` — check-then-act race; `putIfAbsent()`/`computeIfAbsent()` ব্যবহার করুন।
* একাধিক lock ভিন্ন ভিন্ন ক্রমে নেওয়া → deadlock; সবসময় একটি নির্দিষ্ট global ক্রমে lock নিন।
* Lock ধরে রেখে I/O বা network call করা → contention ও throughput কমে।
