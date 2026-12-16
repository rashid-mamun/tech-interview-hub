---
sidebar_position: 2
title: 'Agile, Scrum, and Kanban'
---

## 8. What is Agile, and how does it differ from Waterfall?

```mermaid
flowchart LR
    Waterfall[Waterfall: plan sequentially] --> Release[Large later release]
    Backlog[Agile backlog] --> Sprint1[Short iteration] --> Inc1[Working increment]
    Inc1 --> Feedback[Customer feedback] --> Sprint2[Next iteration]
```

**Agile** হলো software development-এর **values ও principles-ভিত্তিক mindset**, কোনো একক process নয়। Team ছোট batch, frequent feedback এবং adaptation ব্যবহার করে; sprint Scrum-এর time-box, সব Agile approach sprint ব্যবহার করে না। Working increment releaseযোগ্য রাখা হয়, কিন্তু প্রতিটি iteration শেষে production deployment বাধ্যতামূলক নয়।

**Agile বনাম Waterfall:**

| বিষয় | Waterfall | Agile |
|---|---|---|
| **Approach** | Linear, sequential | Iterative, incremental |
| **Requirement** | Baseline আগে বেশি detail-এ স্থির করা হয় | Backlog/requirement evidence অনুযায়ী evolve করে |
| **Delivery** | সাধারণত বড় phase/release শেষে | ছোট usable increment ঘন ঘন দেওয়া সম্ভব |
| **Customer Involvement** | Formal milestone-কেন্দ্রিক হতে পারে | Frequent stakeholder feedback উৎসাহিত করে |
| **Documentation** | Upfront/formal documentation বেশি | Useful documentation রাখে; working software-কে বেশি value দেয় |
| **Testing** | Dedicated later phase common | Development-এর সঙ্গে continuous testing common |
| **Change Management** | Formal re-baselining লাগে | Backlog reprioritization দিয়ে adapt করে; change free নয় |

---

### What are the core values and principles behind the Agile Manifesto?

**চারটি Core Values:**

1. **Individuals and interactions** over processes and tools
2. **Working software** over comprehensive documentation
3. **Customer collaboration** over contract negotiation
4. **Responding to change** over following a plan

(লক্ষ্য করুন — ডান পাশের বিষয়গুলোও গুরুত্বপূর্ণ, কিন্তু বাম পাশেরগুলোকে বেশি priority দেওয়া হয়)

**12টি Principles এর মধ্যে গুরুত্বপূর্ণ কিছু:**
- Customer satisfaction কে সর্বোচ্চ অগ্রাধিকার দেওয়া, **early এবং continuous delivery** এর মাধ্যমে
- Development এর যেকোনো পর্যায়ে **requirement change কে স্বাগত জানানো**, এমনকি late stage এও
- **Frequent delivery** — কয়েক সপ্তাহ থেকে কয়েক মাস পর পর working software দেওয়া (ছোট timeframe কে preference)
- Business people এবং developer দের **daily একসাথে কাজ করা**
- Motivated individuals দিয়ে project build করা এবং তাদের প্রয়োজনীয় support ও trust দেওয়া
- **Face-to-face conversation** কে সবচেয়ে efficient communication মাধ্যম হিসেবে বিবেচনা করা
- **Working software** কেই progress এর প্রধান measurement হিসেবে ধরা
- **Sustainable development pace** বজায় রাখা
- **Technical excellence** এবং ভালো design এর প্রতি continuous মনোযোগ
- **Simplicity** — অপ্রয়োজনীয় কাজ কমিয়ে ফেলা
- **Self-organizing team** থেকে সেরা architecture, requirement, এবং design বের হয়ে আসে
- Team নিয়মিত **retrospect** করে এবং সেই অনুযায়ী নিজেদের আচরণ adjust করে

---

## 9. What is Scrum, and what are its key roles, artifacts, and ceremonies?

```mermaid
flowchart LR
    Product[Product backlog] --> Planning[Sprint planning]
    Planning --> Sprint[Sprint backlog and sprint]
    Sprint --> Increment[Done increment]
    Sprint --> Daily[Daily Scrum]
    Increment --> Review[Sprint review]
    Review --> Product
    Review --> Retro[Retrospective]
    Retro --> Planning
```

**Scrum** হলো একটি lightweight framework, যেখানে কাজ **Sprint** নামক fixed-length, এক মাস বা কম time-box-এ হয়। Scrum Guide “roles” নয়, **accountabilities** শব্দ ব্যবহার করে: Product Owner, Scrum Master এবং Developers।

### Key Roles

**Product Owner:**
- **Product Backlog** তৈরি এবং maintain করেন — কী কী feature বা requirement দরকার তার prioritized list
- Business value অনুযায়ী backlog item গুলো **prioritize** করেন
- Stakeholder এবং development team এর মধ্যে **bridge** হিসেবে কাজ করেন
- Product Goal ও Product Backlog item স্পষ্ট, visible এবং ordered রাখার accountability নেন
- Stakeholder input নিলেও Product Backlog management-এর accountability Product Owner-এর থাকে

**Scrum Master:**
- Team কে Scrum process এবং Agile principle মেনে চলতে **guide এবং facilitate** করেন (কিন্তু নিজে team কে command করেন না)
- **Obstacles/blockers** দূর করতে সাহায্য করেন, যাতে team নির্বিঘ্নে কাজ করতে পারে
- Scrum event productive এবং time-box-এর মধ্যে রাখতে team-কে সহায়তা করেন
- Impediment removal ও organization-এর Scrum adoption-এ সহায়তা করেন
- একজন **servant leader** হিসেবে কাজ করেন, boss হিসেবে নয়

**Developers:**
- Self-organizing এবং cross-functional group, যারা actual product তৈরি করেন (design, code, test)
- Sprint Backlog এ থাকা item গুলো কীভাবে সম্পন্ন করবেন, সেই সিদ্ধান্ত **নিজেরাই** নেন
- Scrum Team সাধারণত 10 বা কম মানুষ; Developers cross-functionalভাবে usable increment তৈরি করেন

### Key Artifacts

- **Product Backlog** — পুরো project এর জন্য সম্ভাব্য সব feature, requirement, bug fix এর prioritized list
- **Sprint Backlog** — Sprint Goal, selected Product Backlog items এবং increment deliver করার actionable plan
- **Increment (Product Increment)** — Sprint-এ তৈরি হওয়া usable product অংশ, যা Definition of Done পূরণ করে
- **Product Goal, Sprint Goal, Definition of Done** যথাক্রমে artifact-গুলোর commitments; burndown একটি optional forecasting practice, Scrum artifact নয়

### Key Ceremonies (Events)

**Sprint Planning:**
এই meeting এ team ঠিক করে সেই sprint এ কোন কোন Product Backlog item নিয়ে কাজ করবে (**Sprint Backlog** তৈরি হয়), এবং প্রতিটি item কীভাবে সম্পন্ন করা হবে তার task breakdown করা হয়। সাধারণত sprint শুরুর দিন এই meeting হয়।

**Daily Standup (Daily Scrum):**
এটি Developers-এর 15 মিনিটের event। Sprint Goal-এর দিকে progress inspect করে পরবর্তী দিনের plan adapt করা হয়। “গতকাল/আজ/blocker” তিন প্রশ্ন একটি জনপ্রিয় format, Scrum-এর বাধ্যতামূলক script নয়।

**Sprint Review:**
Sprint শেষে অনুষ্ঠিত হয়, যেখানে team তাদের তৈরি করা **increment** stakeholder দের সামনে inspect করে এবং feedback নেয়। এটি শুধু **demo** নয়, একটি collaborative working session, যেখানে Product Backlog-ও adapt করা হয়।

**Sprint Retrospective:**
Sprint Review এর পর অনুষ্ঠিত হয়, যেখানে team নিজেদের **process** নিয়ে reflect করে — কী ভালো হয়েছে, কী খারাপ হয়েছে, এবং পরবর্তী sprint এ কী improve করা যায়। এটি team এর **continuous improvement** এর জন্য অত্যন্ত গুরুত্বপূর্ণ।

### What are the Scrum event timeboxes?

Scrum Guide (2020) অনুযায়ী Scrum-এ **5টি event**। **Sprint** নিজেই একটি event — এটি বাকি 4টি event (Planning, Daily Scrum, Review, Retrospective) এবং সব development কাজের **container**। Sprint-এর length fixed, এক মাস বা কম, এবং একটি Sprint শেষ হওয়া মাত্র পরেরটি শুরু হয়।

Timebox মানে **maximum** সময় — উদ্দেশ্য পূরণ হলে event আগেই শেষ করা যায়। Timebox থাকার কারণ: inspection ও adaptation একটি নিয়মিত, predictable cadence-এ হয়, meeting অনির্দিষ্টভাবে লম্বা হয় না, এবং team focus বজায় থাকে।

| Event | Timebox (1-month Sprint) | কারা অংশ নেন | Purpose |
|---|---|---|---|
| **Sprint** | ≤ 1 month (fixed length) | পুরো Scrum Team | Sprint Goal অর্জন; বাকি সব event-এর container |
| **Sprint Planning** | ≤ 8 hours | পুরো Scrum Team (প্রয়োজনে অন্যদের invite করা যায়) | Why (Sprint Goal), What (কোন PBI), How (plan) ঠিক করা → Sprint Backlog |
| **Daily Scrum** | 15 minutes (Sprint length যাই হোক) | Developers (PO/SM backlog item-এ কাজ করলে Developer হিসেবে অংশ নেন) | Sprint Goal-এর দিকে progress inspect করে পরের 24 ঘণ্টার plan adapt |
| **Sprint Review** | ≤ 4 hours | Scrum Team + key stakeholders | Increment inspect করে feedback নেওয়া ও Product Backlog adapt — শুধু demo নয়, working session |
| **Sprint Retrospective** | ≤ 3 hours | Scrum Team | People, interaction, process, tools ও Definition of Done inspect করে improvement plan |

- ছোট Sprint-এ timebox সাধারণত proportionally ছোট হয় — যেমন 2-week Sprint-এ Planning ≤ 4 h, Review ≤ 2 h, Retrospective ≤ 1.5 h; কিন্তু Daily Scrum সবসময় 15 মিনিট
- Order: Sprint Planning → প্রতিদিন Daily Scrum → Sprint Review → Sprint Retrospective; Retrospective দিয়েই Sprint শেষ হয়
- **Product Backlog Refinement** কোনো event নয়; এটি একটি **ongoing activity**, যেখানে PBI-কে ছোট, স্পষ্ট ও estimate-যোগ্য করা হয়, যাতে Sprint Planning-এর জন্য item ready থাকে
- Sprint Goal obsolete হয়ে গেলে শুধু **Product Owner** Sprint cancel করতে পারেন

**Exam trap:** "Scrum-এ কয়টি event?" — উত্তর 5 (Sprint সহ), 4 নয়; Backlog Refinement event নয়, আর Daily Scrum-এর timebox Sprint length-এর সাথে বদলায় না (সবসময় 15 মিনিট)।

---

## 10. What is Kanban, and how does it differ from Scrum?

```mermaid
flowchart LR
    Backlog[Backlog] --> Ready[Ready: limit 3]
    Ready --> Doing[Doing: limit 2]
    Doing --> Review[Review: limit 2]
    Review --> Done[Done]
```

**Kanban** হলো একটি Agile-based **visual workflow management method**, যা মূলত Toyota এর manufacturing process থেকে অনুপ্রাণিত। এখানে কাজের প্রতিটি ধাপ একটি **Kanban Board**-এ visually represent করা হয় — সাধারণত কলাম আকারে (যেমন: **To Do → In Progress → Testing → Done**), এবং প্রতিটি task একটি **card** হিসেবে board এ move করানো হয়।

**Kanban বনাম Scrum:**

| বিষয় | Scrum | Kanban |
|---|---|---|
| **Structure** | Fixed-length **Sprint** (time-boxed) | কোনো fixed time-box নেই, **continuous flow** |
| **Roles** | নির্দিষ্ট accountabilities (Product Owner, Scrum Master, Developers) | কোনো mandatory specific role নেই |
| **Ceremonies** | নির্দিষ্ট meeting (Planning, Standup, Review, Retro) | কোনো mandatory meeting নেই (যদিও অনেক team standup রাখে) |
| **Change Mid-Cycle** | Sprint Goal বিপন্ন করা যায় না; scope Product Owner ও Developers clarify/re-negotiate করতে পারে | Pull policy ও WIP capacity মেনে নতুন কাজ flow-তে আসে |
| **Delivery** | Increment Sprint-এর মধ্যে তৈরি হয়; release Sprint end-এ বাধ্যতামূলক নয় | Continuous delivery সম্ভব, তবে Kanban নিজে deployment বাধ্য করে না |
| **Core Mechanism** | Sprint-based iteration | **WIP Limit** এবং continuous flow |
| **উপযুক্ত ক্ষেত্র** | Project-based কাজ, যেখানে predictable delivery cycle দরকার | Continuous, unpredictable workflow — যেমন support/maintenance team |

---

### What is a WIP (Work In Progress) limit, and why is it important in Kanban?

**WIP Limit** হলো Kanban board এর প্রতিটি column (stage) এ **একই সময়ে সর্বোচ্চ কতগুলো task** থাকতে পারবে তার একটি নির্দিষ্ট সংখ্যা। উদাহরণস্বরূপ, "In Progress" column এ যদি WIP limit 3 সেট করা থাকে, তাহলে একসাথে সর্বোচ্চ 3টি task-ই সেই column এ থাকতে পারবে — নতুন task যোগ করতে হলে আগে থেকে থাকা কোনো task সম্পূর্ণ করে সরাতে হবে।

**WIP Limit কেন গুরুত্বপূর্ণ:**

- **Multitasking কমায়** — team member রা একসাথে অনেক কাজে হাত না দিয়ে, সীমিত সংখ্যক task এ **focus** করতে পারেন, যা efficiency বাড়ায়
- **Bottleneck সহজে চিহ্নিত করা যায়** — কোনো column এ যদি task জমে যায় এবং WIP limit ছাড়িয়ে যাওয়ার উপক্রম হয়, তাহলে সেটা স্পষ্টভাবে বোঝা যায় যে সেই stage এ কোনো সমস্যা (bottleneck) আছে
- **Faster Delivery/Cycle Time কমায়** — কাজ শেষ না করে নতুন কাজ শুরু করার প্রবণতা কমে যায়, ফলে task গুলো দ্রুত "Done" এ পৌঁছায়
- **Quality বৃদ্ধি পায়** — কম কাজে বেশি মনোযোগ দেওয়ার কারণে ভুল হওয়ার সম্ভাবনা কমে
- **Team এর Overload প্রতিরোধ করে** — অতিরিক্ত কাজের চাপ এড়ানো যায়, যা burnout প্রতিরোধে সাহায্য করে
- Continuous flow বজায় রাখতে সাহায্য করে, যা Kanban এর মূল লক্ষ্য — **Lean principle** অনুযায়ী "waste" (এক্ষেত্রে অতিরিক্ত WIP) কমানো

### What metrics do Scrum and Kanban use, and what is Little's Law?

Scrum time-boxed, তাই এর metric উত্তর দেয় "প্রতি Sprint-এ কতটুকু কাজ হয়?"; Kanban flow-based, তাই এর metric উত্তর দেয় "একটি item কত দ্রুত system-এর মধ্য দিয়ে flow করে?"।

| Metric | Framework | কী মাপে | ব্যবহার |
|---|---|---|---|
| **Velocity** | Scrum | প্রতি Sprint-এ complete হওয়া story point (গড়) | পরের Sprint/release forecast; অন্য team-এর সাথে তুলনার জন্য নয় |
| **Burndown chart** | Scrum | বাকি কাজ vs সময় (নিম্নমুখী line) | Sprint Goal অর্জনের পথে আছে কি না |
| **Burnup chart** | Scrum | Completed কাজ এবং total scope আলাদা line-এ (ঊর্ধ্বমুখী) | Scope change দৃশ্যমান হয়, যা burndown-এ লুকিয়ে যায় |
| **Lead time** | Kanban | Request আসা (board-এ ঢোকা) থেকে delivery পর্যন্ত সময় | Customer-এর দৃষ্টিতে মোট অপেক্ষা |
| **Cycle time** | Kanban | কাজ আসলে **শুরু** হওয়া (In Progress) থেকে Done পর্যন্ত সময় | Team-এর process efficiency |
| **Throughput** | Kanban | প্রতি unit সময়ে complete হওয়া item সংখ্যা | Capacity ও delivery forecast |
| **Cumulative Flow Diagram (CFD)** | Kanban | সময়ের সাথে প্রতিটি column-এর item সংখ্যা, stacked band আকারে | কোনো band চওড়া হতে থাকলে সেখানে WIP জমছে বা bottleneck; band-এর horizontal দূরত্ব আনুমানিক lead time |

- Lead time সবসময় cycle time-এর সমান বা বেশি, কারণ lead time-এ backlog-এ অপেক্ষার সময়ও ধরা থাকে

**Little's Law** (queueing theory, John Little):

```text
Average WIP = Throughput x Average Lead Time
Average Lead Time = Average WIP / Throughput
```

**Numerical:** Board-এ গড়ে 12টি item WIP, throughput 4 item/day → Lead time = 12 / 4 = **3 days**। Throughput একই রেখে WIP limit 8 করলে lead time = 8 / 4 = **2 days**।

**কেন WIP কমালে lead time কমে:** স্বল্পমেয়াদে throughput team capacity দিয়ে সীমাবদ্ধ, তাই হঠাৎ বাড়ানো যায় না; কিন্তু WIP সরাসরি নিয়ন্ত্রণযোগ্য। একসাথে বেশি কাজ শুরু করলে প্রতিটি item queue-তে বেশি সময় অপেক্ষা করে, আর context switching-এর কারণে throughput উল্টো কমে যায় — দুই দিক থেকেই lead time বাড়ে। তাই WIP limit হলো lead time কমানোর সবচেয়ে সরাসরি lever: "stop starting, start finishing"। মনে রাখবেন, law টি long-run average-এর জন্য এবং stable system ধরে নেয় (arrival rate ≈ completion rate); একটি নির্দিষ্ট item-এর exact সময় এটি predict করে না।

**Exam trap:** Lead time শুরু হয় request আসার সময় থেকে, cycle time শুরু হয় কাজ শুরু করার সময় থেকে; Little's Law-এ Lead time = WIP ÷ Throughput (Throughput ÷ WIP নয়), আর velocity দিয়ে দুই team-এর productivity তুলনা করা ভুল।

---

## 11. What is a user story, and what makes a good one?

```mermaid
flowchart LR
    Role[As a user or role] --> Goal[I want a capability]
    Goal --> Value[So that business value]
    Value --> Criteria[Given-When-Then acceptance criteria]
```

**User Story** হলো একটি **short, simple description** যা একটি feature বা functionality কে **end-user এর perspective** থেকে বর্ণনা করে। এটি সাধারণত একটি নির্দিষ্ট template অনুসরণ করে লেখা হয়:

> **"As a** [user role/persona], **I want** [some goal/functionality], **so that** [some reason/benefit/value]"

**উদাহরণ:** "As a registered user, I want to reset my password via email, so that I can regain access to my account if I forget it."

User Story এর মূল উদ্দেশ্য হলো technical specification নয়, বরং **feature এর পেছনের business value এবং user need** কে সামনে আনা, এবং team ও client এর মধ্যে **conversation** শুরু করা (documentation এর বদলে discussion কে priority দেওয়া, যা Agile philosophy এর সাথে সামঞ্জস্যপূর্ণ)।

---

### What does the INVEST acronym (Independent, Negotiable, Valuable, Estimable, Small, Testable) stand for?

একটি ভালো User Story লেখার জন্য **INVEST** নামক একটি guideline ব্যবহার করা হয়, যা Bill Wake প্রস্তাব করেছিলেন:

- **I — Independent:** Story টি যতটা সম্ভব **স্বাধীন** হওয়া উচিত, অন্য story এর উপর নির্ভরশীল না হয়ে, যাতে যেকোনো order এ implement এবং prioritize করা যায়
- **N — Negotiable:** Story টি fixed contract নয়, বরং এটি একটি **placeholder for conversation** — details নিয়ে client এবং team আলোচনা করে চূড়ান্ত করবে
- **V — Valuable:** প্রতিটি story থেকে **end-user বা customer এর জন্য স্পষ্ট business value** থাকতে হবে, শুধু technical task নয়
- **E — Estimable:** Team যেন story টির **size বা effort estimate** করতে পারে — অর্থাৎ এটি যথেষ্ট clear হতে হবে
- **S — Small:** Story টি যথেষ্ট **ছোট** হতে হবে, যাতে একটি single sprint এর মধ্যে সম্পন্ন করা যায় (বড় হলে ভেঙে ছোট story তে ভাগ করতে হয়)
- **T — Testable:** Story টির জন্য স্পষ্ট **acceptance criteria** থাকতে হবে, যা দিয়ে verify করা যায় কাজটি সঠিকভাবে সম্পন্ন হয়েছে কিনা

---

## 12. What is the difference between epics, stories, and tasks?

```mermaid
flowchart TD
    Epic[Epic: improve checkout] --> Story1[Story: pay by card]
    Epic --> Story2[Story: save delivery address]
    Story1 --> Task1[Task: payment API]
    Story1 --> Task2[Task: checkout UI]
    Story1 --> Task3[Task: automated tests]
```

| বিষয় | **Epic** | **User Story** | **Task** |
|---|---|---|---|
| **Size** | সবচেয়ে বড়, high-level | মাঝারি | সবচেয়ে ছোট |
| **Definition** | একটি বড় feature বা goal, যা একাধিক story নিয়ে গঠিত | একটি নির্দিষ্ট, deliverable feature/requirement, user perspective থেকে লেখা | Story সম্পন্ন করতে যে technical কাজ করতে হয় তার breakdown |
| **Timeframe** | কয়েক sprint বা এমনকি পুরো release জুড়ে বিস্তৃত হতে পারে | সাধারণত একটি sprint এর মধ্যে সম্পন্ন করা যায় | কয়েক ঘণ্টা থেকে 1-2 দিনের কাজ |
| **উদাহরণ** | "User Account Management" | "As a user, I want to reset my password" | "Design password-reset email template", "Write API endpoint for token generation", "Write unit tests" |
| **কে লেখে** | Product Owner/Business stakeholder | Product Owner (team এর সাহায্যে) | Developers |

**সম্পর্ক:** একটি **Epic** ভেঙে একাধিক **User Story** তৈরি হয়, এবং প্রতিটি **User Story** আবার ভেঙে একাধিক **Task** এ পরিণত হয় — যা developer রা বাস্তবে সম্পন্ন করেন। এটি একটি **hierarchical breakdown**: Epic → Stories → Tasks।

---

### How do these relate to a product backlog and a sprint backlog?

- **Product Backlog** এ সাধারণত **Epic** এবং **User Story** — উভয়ই থাকে, prioritized আকারে। বড় Epic গুলো সাধারণত backlog এর নিচের দিকে থাকে (কারণ সেগুলো এখনো breakdown করা হয়নি), এবং যেসব story আসন্ন sprint এ কাজ করা হবে, সেগুলো ছোট ছোট, well-defined আকারে উপরের দিকে থাকে
- **Sprint Planning** এর সময়, Product Backlog থেকে নির্দিষ্ট কিছু **User Story** বেছে নিয়ে **Sprint Backlog** এ যোগ করা হয় — এগুলোই সেই sprint এ সম্পন্ন করা হবে
- Sprint Backlog এ থাকা প্রতিটি User Story কে development team আরও ছোট **Task** এ ভেঙে ফেলেন (যেমন: design task, coding task, testing task), যাতে দৈনন্দিন কাজ manage করা সহজ হয়

**সংক্ষেপে:** Epic → breakdown হয়ে Story (Product Backlog এ থাকে) → Sprint Planning এর মাধ্যমে নির্বাচিত হয়ে Sprint Backlog এ যায় → আরও breakdown হয়ে Task (দৈনন্দিন কাজের একক) এ পরিণত হয়।

---

## 13. What is a "Definition of Done," and why is it important for a team?

```mermaid
flowchart LR
    Story[Story implemented] --> Review{Definition of Done checks}
    Review --> Test[Tests pass]
    Review --> ReviewCode[Code reviewed]
    Review --> Docs[Docs and security checks complete]
    Test & ReviewCode & Docs --> Done[Potentially releasable increment]
```

**Definition of Done (DoD)** হলো team এর একটি **shared, agreed-upon checklist**, যা নির্ধারণ করে একটি কাজ (User Story, Task, বা পুরো Sprint Increment) কখন সত্যিকার অর্থে **"সম্পন্ন" বা "done"** বলে গণ্য হবে। এটি পুরো team এর জন্য একটি **consistent, objective standard**, যা প্রতিটি item এর ক্ষেত্রেই প্রযোজ্য (individual story-specific নয়)।

**একটি typical Definition of Done এ থাকতে পারে:**
- Code সম্পূর্ণ লেখা হয়েছে এবং **code review** সম্পন্ন হয়েছে
- **Unit test** লেখা হয়েছে এবং pass করেছে
- **Integration testing** সম্পন্ন হয়েছে
- Code **documentation** আপডেট করা হয়েছে
- **No critical bugs** অবশিষ্ট নেই
- Feature টি **staging/QA environment** এ deploy এবং verify করা হয়েছে
- (Product Owner-এর story acceptance আলাদা বিষয় — সেটি acceptance criteria-র সাথে যুক্ত; DoD হলো Increment-এর quality standard)

**কেন এটি গুরুত্বপূর্ণ:**

- **Consistency এবং Quality বজায় রাখে** — প্রতিটি feature একই standard মেনে সম্পন্ন হয়, কারো ব্যক্তিগত ধারণার উপর নির্ভর করে না
- **"Done" মানে কী তা নিয়ে ভুল বোঝাবুঝি দূর করে** — team member, Product Owner, এবং stakeholder — সবার একই বোঝাপড়া থাকে
- **Technical debt এবং hidden work এড়ানো যায়** — testing বা documentation বাদ দিয়ে অসম্পূর্ণ কাজ "done" হিসেবে দেখানো বন্ধ হয়
- **Sprint এর প্রকৃত progress সঠিকভাবে measure করা যায়** — অসম্পূর্ণ কাজকে সম্পূর্ণ বলে ভুল করে গণনা করা হয় না
- Team এর মধ্যে **accountability এবং transparency** বাড়ায়

---

### How does a Definition of Done differ from acceptance criteria for a specific story?

| বিষয় | **Definition of Done** | **Acceptance Criteria** |
|---|---|---|
| **Scope** | **সব** User Story/Task এর জন্য প্রযোজ্য — general, team-wide standard | শুধুমাত্র **একটি নির্দিষ্ট** User Story এর জন্য specific |
| **তৈরি করে কে** | পুরো Scrum Team একসাথে সিদ্ধান্ত নেয় | সাধারণত Product Owner (developer দের সাথে আলোচনা করে) নির্দিষ্ট story এর জন্য লেখেন |
| **Focus** | Process এবং quality standard (যেমন: testing হয়েছে কিনা, code review হয়েছে কিনা) | সেই নির্দিষ্ট feature এর **functional behavior** কী হবে |
| **উদাহরণ** | "সব code review এবং unit test pass করতে হবে" | "যদি user ভুল password দেয়, তাহলে system একটি error message দেখাবে" |
| **পরিবর্তনশীলতা** | তুলনামূলক স্থায়ী, তবে Retrospective-এর মাধ্যমে ধীরে ধীরে evolve/strengthen হয় | প্রতিটি story এর জন্য আলাদা, নতুন করে লেখা হয় |

**সহজভাবে বলতে গেলে:** Definition of Done উত্তর দেয় "**আমরা কি ভালোভাবে কাজটি করেছি?**" (quality/process প্রশ্ন), আর Acceptance Criteria উত্তর দেয় "**আমরা কি সঠিক জিনিসটি তৈরি করেছি?**" (functionality প্রশ্ন)।

---

## 14. What is the difference between a sprint and a release?

```mermaid
flowchart LR
    S1[Sprint 1: search increment] --> S2[Sprint 2: cart increment]
    S2 --> S3[Sprint 3: payment increment]
    S3 --> Release[Release selected done increments]
```

| বিষয় | **Sprint** | **Release** |
|---|---|---|
| **Definition** | এক মাস বা কম fixed-length time-box, যেখানে Sprint Goal-এর দিকে usable increment তৈরি হয় | নির্দিষ্ট audience/environment-এ product capability available করার business/technical event |
| **Duration** | ছোট, fixed (যেমন 2 সপ্তাহ) | বড়, variable — একাধিক sprint নিয়ে গঠিত হতে পারে |
| **Output** | Definition of Done পূরণ করা একটি **usable increment** (যা shipped নাও হতে পারে) | Actual, end-user দের কাছে **deployed/live** product version |
| **Frequency** | নিয়মিত, নির্দিষ্ট interval এ | Business need অনুযায়ী — সাপ্তাহিক, মাসিক, বা quarterly হতে পারে |
| **উদ্দেশ্য** | Development এবং internal progress measurement | Market/customer এর কাছে value delivery |

**গুরুত্বপূর্ণ পার্থক্য:** প্রতিটি sprint এর শেষে একটি **increment** তৈরি হয়, কিন্তু এর মানে এই না যে সেটা সাথে সাথেই customer দের কাছে release করা হবে। কয়েকটি sprint এর increment একসাথে জমা হয়ে, একটি নির্দিষ্ট সময়ে একটি **Release** হিসেবে launch করা হতে পারে।

---

### How do teams decide what gets included in a given release?

- **Business Priority এবং Market Timing** — কোন feature গুলো market এ আগে দরকার, কোনটা competitive advantage দেবে, তার উপর ভিত্তি করে Product Owner সিদ্ধান্ত নেন
- **Release Planning/Roadmap** — Product Owner এবং stakeholder রা মিলে একটি **release roadmap** তৈরি করেন, যেখানে কোন feature কোন release এ যাবে তা মোটামুটি ঠিক করা থাকে
- **Feature Completeness এবং Dependencies** — একটি feature সম্পূর্ণভাবে কাজ করার জন্য যদি একাধিক related story লাগে, তাহলে সবগুলো সম্পন্ন না হওয়া পর্যন্ত সেই feature release এ অন্তর্ভুক্ত করা হয় না
- **Quality এবং Testing Status** — যেসব feature Definition of Done পূরণ করেছে এবং QA/UAT pass করেছে, শুধুমাত্র সেগুলোই release এ যায়
- **Minimum Viable Product (MVP) Concept** — অনেক সময় প্রথম release এ শুধু core, essential feature গুলো রাখা হয়, বাকিগুলো পরবর্তী release এ যোগ করা হয়
- **Stakeholder Feedback** — sprint review থেকে পাওয়া feedback অনুযায়ী কোন feature ready, কোনটা আরও refinement দরকার, তা বিবেচনা করা হয়
- **Technical Constraints** — infrastructure readiness, third-party integration, বা deployment complexity ও বিবেচনা করা হয় release timing ঠিক করার সময়

Agile এ সাধারণত এই সিদ্ধান্ত নেওয়ার জন্য একটি **Release Planning meeting** করা হয়, যেখানে Product Owner, Scrum Master, এবং কখনো কখনো পুরো team মিলে ঠিক করেন কোন sprint গুলোর কাজ মিলিয়ে একটি coherent, valuable release তৈরি করা যাবে।
