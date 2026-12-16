---
sidebar_position: 8
title: 'Estimation, Planning, and Project Management'
---

## Overview

Software project management হলো people, scope, schedule, risk, budget, and quality coordinate করে useful outcome deliver করা। Plan কোনো promise carved in stone না; it is current knowledge-এর উপর best forecast। Good planning uncertainty hide করে না, visible করে।

```text
Goal + constraints
       |
Scope -> estimate -> plan -> execute -> monitor -> adapt
  ^                                               |
  +--------------- feedback / change -------------+
```

Example: Eid-এর আগে scheduled delivery launch করতে হবে। Project management-এর কাজ শুধু task list বানানো না; payment dependency, holiday traffic, QA capacity, rollout plan, and fallback policy আগেই consider করা।

---

## 59. What are the main activities involved in software project management?

```mermaid
flowchart LR
    Initiate --> Plan --> Execute --> Monitor[Monitor and control] --> Close
    Monitor -. corrective action .-> Plan
    Monitor -. adjustment .-> Execute
```

| Activity | Main question | Example output |
|---|---|---|
| Scope planning | কী deliver করব, কী করব না? | release scope |
| Estimation | কত effort/time/cost? | range forecast |
| Scheduling | কোন কাজ কখন, dependency কী? | milestone plan |
| Staffing | কার skill/capacity দরকার? | team allocation |
| Risk management | কী ভুল হতে পারে? | risk register |
| Quality management | done মানে কী? | test/release criteria |
| Monitoring | plan vs actual কেমন? | burndown, dashboard |
| Change control | new request কীভাবে decide হবে? | change decision log |

Project manager alone সব কাজ করেন এমন না। Product, engineering, design, QA, and leadership share responsibility। Healthy management gives team clarity and removes friction, not just status collection।

---

## 60. What is the COCOMO model, and how is it used for estimation?

```mermaid
flowchart LR
    Size[Estimated software size] --> Mode[Project mode and coefficients]
    Drivers[Cost drivers] --> Adjust[Effort adjustment]
    Mode --> Effort[Person-month estimate]
    Adjust --> Effort
    Effort --> Schedule[Schedule and staffing estimate]
```

**COCOMO (Constructive Cost Model)** software size এবং project factors ব্যবহার করে effort/cost estimate করার family of models। Classic basic form roughly:

```text
Effort = a * (KLOC)^b
```

Where KLOC হলো estimated thousand lines of code and constants project type অনুযায়ী vary করে। Intermediate/detailed versions team capability, tool support, reliability need, schedule, platform complexity-এর মতো cost drivers include করে।

### Practical caution

Modern product work-এ code reuse, cloud services, AI tooling, configuration, integration, and changing scope থাকায় line count early estimate weak signal হতে পারে। COCOMO historical planning model হিসেবে important, কিন্তু current team-এর empirical delivery data often more useful।

### How do you estimate effort with Basic COCOMO?

Basic COCOMO (Boehm, 1981) শুধু size (KLOC) ও project mode দিয়ে effort, duration ও staff estimate করে। Exponent b > 1 হওয়ায় size দ্বিগুণ হলে effort দ্বিগুণের বেশি বাড়ে — বড় project-এ communication ও integration overhead বাড়ে (diseconomy of scale)।

```text
Effort   E = a * (KLOC)^b      person-months (PM)
Duration D = c * (E)^d         months
Staff      = E / D             average persons
```

| Mode | a | b | c | d | কখন |
|---|---|---|---|---|---|
| Organic | 2.4 | 1.05 | 2.5 | 0.38 | ছোট, experienced team, familiar domain, flexible requirement (যেমন payroll, inventory) |
| Semi-detached | 3.0 | 1.12 | 2.5 | 0.35 | মাঝারি size, mixed experience, কিছু rigid requirement (যেমন compiler, DBMS) |
| Embedded | 3.6 | 1.20 | 2.5 | 0.32 | কঠোর hardware/real-time/regulatory constraint (যেমন avionics, ATM, flight control) |

Worked example — 32 KLOC, organic mode:

```text
E     = 2.4 * 32^1.05 = 2.4 * 38.05   = 91.3 PM   (about 91 PM)
D     = 2.5 * 91.3^0.38 = 2.5 * 5.56  = 13.9 months (about 14 months)
Staff = 91.3 / 13.9                   = 6.6       (about 7 persons)
```

- **Intermediate COCOMO:** Basic effort-কে 15টি cost driver-এর rating গুণ করে পাওয়া **EAF (Effort Adjustment Factor)** দিয়ে গুণ করা হয়: E = a × (KLOC)^b × EAF (intermediate-এ organic a = 3.2)।
- **COCOMO II:** modern version; early design-এ object/function point ব্যবহার করে, scale factor দিয়ে exponent ঠিক করে, reuse ও iterative development হিসাব করে।
- Duration effort-এর তুলনায় অনেক ধীরে বাড়ে (d ≈ 0.32–0.38), তাই মানুষ দ্বিগুণ করলেই সময় অর্ধেক হয় না।

**Exam trap:** E-এর unit person-month, D-এর unit month; staff = E/D, D = E/staff নয় — আর mode বদলালে a, b দুটোই বদলায়, c = 2.5 তিনটি mode-এই একই।

### How do you calculate Function Points?

**Function Point (FP)** (Albrecht, IBM) user-এর দৃষ্টিতে software-এর functionality মাপে, language বা code line দিয়ে নয়। তাই requirement/design phase-এই size estimate করা যায়।

| Component | কী বোঝায় | Simple | Average | Complex |
|---|---|---|---|---|
| EI (External Input) | বাইরে থেকে data ঢোকা (form submit) | 3 | 4 | 6 |
| EO (External Output) | calculation-সহ output (report, invoice) | 4 | 5 | 7 |
| EQ (External Inquiry) | calculation ছাড়া input-output (search/lookup) | 3 | 4 | 6 |
| ILF (Internal Logical File) | system নিজে maintain করে এমন data group | 7 | 10 | 15 |
| EIF (External Interface File) | অন্য system-এর data, শুধু reference করা হয় | 5 | 7 | 10 |

```text
UFP = Σ (count × weight)                       Unadjusted FP
VAF = 0.65 + 0.01 × ΣFi                         14 GSC, each Fi = 0..5
      ΣFi range 0..70  ->  VAF range 0.65..1.35
FP  = UFP × VAF
```

Worked example — সব average complexity, ΣFi = 42:

```text
EI   20 × 4  = 80
EO   15 × 5  = 75
EQ   10 × 4  = 40
ILF   5 × 10 = 50
EIF   3 × 7  = 21
UFP          = 266
VAF = 0.65 + 0.01 × 42 = 1.07
FP  = 266 × 1.07 = 284.62  (about 285 FP)
```

| দিক | FP | LOC |
|---|---|---|
| কখন পাওয়া যায় | requirement phase-এ | মূলত code লেখার পর |
| Language dependence | independent | dependent (একই কাজ Java vs C-তে ভিন্ন LOC) |
| মাপে | user-visible functionality | physical code size |
| দুর্বলতা | counting subjective, training লাগে | style/language ভেদে বিভ্রান্তিকর |

FP-কে language-ভিত্তিক backfiring ratio (LOC per FP) দিয়ে KLOC-এ রূপান্তর করে COCOMO-তে input দেওয়া যায়।

**Exam trap:** VAF-এর 0.65 হলো constant এবং GSC 14টি (প্রতিটি 0–5) — তাই adjustment সর্বোচ্চ ±35%; আর ILF-এর weight সবচেয়ে বেশি (7/10/15), EI নয়।

---

## 61. How do you estimate the time required for a software development task?

```mermaid
flowchart TD
    Scope[Clarify scope and acceptance criteria] --> Break[Break into small tasks]
    Break --> Estimate[Estimate optimistic, likely and pessimistic]
    Estimate --> Dependencies[Account for dependencies and risk]
    Dependencies --> Capacity[Map effort to team capacity]
    Capacity --> Reforecast[Track actuals and reforecast]
```

Estimate uncertaintyসহ future effort predict করে। Unknown থাকলে single exact number misleading হয়।

```text
Weak: "Payment retry will take exactly 3 days."

Better: "Likely 3-5 days. If gateway lacks idempotency support,
          risk case may add 2 days. We can validate that today."
```

### Decompose work first

Big item “add scheduled delivery” estimate করা hard। Smaller work breakdown uncertainty visible করে।

```text
Scheduled delivery
  |- clarify restaurant time-slot policy
  |- data model + API
  |- customer UI
  |- restaurant dashboard
  |- notification scheduling
  |- test normal/edge cases
  |- rollout metrics and support guide
```

Decomposition estimate improve করে, কিন্তু false precision তৈরি করা উচিত না। Unknown research item আলাদা spike হিসেবে estimate করা useful।

---

## Three-point estimation and PERT

একটি task-এর optimistic (O), most likely (M), pessimistic (P) estimate নেয়া যায়।

```text
Example: payment-provider integration
Optimistic (O): 2 days  - existing API works cleanly
Likely (M):     4 days  - expected testing and review
Pessimistic(P): 9 days  - SDK issue or provider support delay
```

PERT expected estimate:

```text
Expected = (O + 4M + P) / 6
         = (2 + 4*4 + 9) / 6
         = 4.5 days
```

Most likely outcome বেশি weight পায়, কিন্তু risk range হারায় না। Stakeholder-কে 4.5 days বলার পাশাপাশি uncertainty এবং assumptions explain করাই honest forecasting।

---

## 62. What is story point estimation, and how does planning poker help?

```mermaid
sequenceDiagram
    participant P as Product owner
    participant T as Team members
    P->>T: Explain story and acceptance criteria
    T->>T: Select estimates privately
    T-->>P: Reveal simultaneously
    P->>T: Discuss high and low assumptions
    T-->>P: Re-estimate toward shared understanding
```

**Story point** time নয়; team-এর relative complexity, effort, and uncertainty measure।

```text
Reference story: Add simple address form = 3 points
Save address with validation/API = 5 points
Payment retry with provider behavior unknown = 13 points
```

Different team-এর 5 points compare করা ভুল। একই team-এর past throughput দিয়ে planning করা যায়।

### Planning poker

1. Product owner story explain করে
2. Team question করে acceptance criteria/assumption clear করে
3. Everyone privately chooses estimate
4. Estimates simultaneously reveal হয়
5. Highest and lowest explain their reasoning
6. Team agrees on estimate or splits the work

```text
Developer A: 3, "CRUD only মনে হচ্ছে"
QA:          8, "Offline retry and migration missing"
Discussion reveals hidden work -> estimate 5 or split story
```

The value is not the card number; it is assumption discovery and shared understanding।

---

## 63. What is scope creep, and how do you manage it?

```mermaid
flowchart TD
    Request[New scope request] --> Impact[Analyze value, cost, risk and schedule]
    Impact --> Decision{Approve through change control?}
    Decision -->|yes| Rebaseline[Update scope, backlog, budget and date]
    Decision -->|no| Later[Reject or defer]
```

**Scope creep** হলো evaluated trade-off ছাড়া scope ধীরে ধীরে বাড়া। Change itself normal; invisible change dangerous।

```text
Original release: schedule one-time delivery
New request: recurring schedule
Then: add calendar sync
Then: redesign rider assignment

Same deadline + more scope = quality/cost/schedule pressure
```

Change request flow:

```text
Request -> clarify value -> impact analysis -> decision -> update plan/backlog -> communicate
```

Impact analysis ask করে:

- user/business value কী?
- estimate, risk, and dependency কী change করবে?
- কোন existing item defer/remove হবে?
- test, security, documentation impact কী?

Agile backlog reprioritization is lightweight change control. It still needs transparent decision; “just squeeze it in” usually creates hidden cost।

---

## 64. What is risk management in software projects?

```mermaid
flowchart LR
    Identify --> Assess[Probability times impact] --> Prioritize --> Respond[Avoid, mitigate, transfer or accept]
    Respond --> Monitor
    Monitor -. new evidence .-> Assess
```

**Risk** হলো uncertain future event যা outcome impact করতে পারে। Issue হলো risk ইতিমধ্যে ঘটেছে।

```text
Risk: payment provider may not support refund idempotency
Issue: provider has confirmed it does not support it
```

### Risk management cycle

```text
Identify -> Analyze -> Prioritize -> Mitigate / contingency -> Monitor
```

| Risk | Probability | Impact | Mitigation | Contingency |
|---|---|---|---|---|
| provider outage | medium | high | retry/circuit breaker | disable online payment |
| key engineer unavailable | low | high | documentation, pairing | adjust scope/team |
| traffic spike | high | high | load test and cache | rate limit / queue |
| requirement ambiguity | high | medium | prototype/workshop | defer unclear item |

Risk score may be probability x impact, but discussion and ownership matters more than pretty color charts। Each important risk needs owner, review date, early warning signal, and action।

---

## 65. What are Gantt charts, PERT charts, and the critical path?

```mermaid
flowchart LR
    A[A: 3d] --> B[B: 4d]
    A --> C[C: 2d]
    B --> D[D: 5d]
    C --> E[E: 3d]
    D --> F[F: 2d]
    E --> F
```

উপরের network টি নিচের CPM worked example-এর A–F task set; critical path A → B → D → F = 14 days। নিচের Gantt ও network sketch আলাদা illustrative example।

### Gantt chart

Gantt chart time axis-এ task duration, overlap, milestone দেখায়।

```text
Week:             1     2     3     4
Requirements:    [===]
API design:            [===]
Mobile UI:                  [====]
Testing:                         [====]
Release:                                [*]
```

It is intuitive for stakeholder communication, but large plan rapidly outdated হতে পারে। Update it based on actual progress।

### PERT/network view and critical path

```text
Requirements (2d) -> API design (3d) -> Build (5d) -----------> Test (3d) -> Release
                         |                                       ^
                         +-> UI design (2d) -> UI build (4d) ----+
```

**Critical path** হলো dependent tasks-এর longest path; delay হলে overall project release delay হয়। Non-critical task কিছু slack থাকতে পারে। Critical path identify করে management focus কোথায় দিতে হবে বোঝে।

### How are PERT, critical path and Earned Value calculated?

**PERT spread:** Expected time te = (O + 4M + P)/6 উপরের "Three-point estimation and PERT" section-এ আছে। Uncertainty মাপতে:

```text
SD (σ)   = (P - O) / 6
Variance = σ^2 = ((P - O) / 6)^2
Example (O=2, M=4, P=9): σ = 7/6 = 1.17 days, variance = 1.36
Path-এর variance = path-এর activity variance-গুলোর যোগফল; path σ = sqrt(sum)
```

**Critical Path Method (CPM):** Forward pass-এ ES = predecessor-দের সর্বোচ্চ EF, EF = ES + duration। Backward pass-এ LF = successor-দের সর্বনিম্ন LS, LS = LF − duration। Slack (float) = LS − ES = LF − EF; slack 0 হলে activity critical।

```text
Activity  Duration  Depends on
A         3         -
B         4         A
C         2         A
D         5         B
E         3         C
F         2         D, E

Act  Dur  ES  EF  LS  LF  Slack
A    3    0   3   0   3   0   critical
B    4    3   7   3   7   0   critical
C    2    3   5   7   9   4
D    5    7   12  7   12  0   critical
E    3    5   8   9   12  4
F    2    12  14  12  14  0   critical

F-এর ES = max(EF of D, EF of E) = max(12, 8) = 12
C-এর LF = LS of E = 9;  B-এর LF = LS of D = 7
Critical path = A -> B -> D -> F = 3 + 4 + 5 + 2 = 14 days
Other path    = A -> C -> E -> F = 3 + 2 + 3 + 2 = 10 days (slack 4)
```

C বা E মোট 4 দিন পর্যন্ত দেরি হলেও project 14 দিনেই শেষ হবে; কিন্তু B বা D একদিন দেরি হলে পুরো project একদিন পিছাবে।

**Earned Value Management (EVM):** plan, সম্পন্ন কাজের মূল্য ও প্রকৃত খরচ এক scale-এ তুলনা করে।

| Metric | Formula | মানে |
|---|---|---|
| PV (Planned Value) | planned % × BAC | এখন পর্যন্ত যতটুকু কাজ হওয়ার কথা |
| EV (Earned Value) | actual % complete × BAC | যতটুকু কাজ আসলে হয়েছে তার budgeted মূল্য |
| AC (Actual Cost) | প্রকৃত খরচ | এখন পর্যন্ত যা খরচ হয়েছে |
| CV (Cost Variance) | EV − AC | negative = over budget |
| SV (Schedule Variance) | EV − PV | negative = behind schedule |
| CPI | EV / AC | 1-এর বেশি = budget-এর নিচে, 1-এর কম = over budget |
| SPI | EV / PV | 1-এর বেশি = ahead, 1-এর কম = behind schedule |

Worked example — BAC 100,000, 50% planned, 40% done, AC 50,000:

```text
PV  = 0.50 × 100,000 = 50,000
EV  = 0.40 × 100,000 = 40,000
AC  = 50,000
CV  = 40,000 - 50,000 = -10,000   (over budget)
SV  = 40,000 - 50,000 = -10,000   (behind schedule)
CPI = 40,000 / 50,000 = 0.8       (প্রতি 1 টাকা খরচে 0.8 টাকার কাজ)
SPI = 40,000 / 50,000 = 0.8       (planned গতির 80%)
EAC = BAC / CPI = 100,000 / 0.8 = 125,000
```

**EAC (Estimate At Completion) = BAC / CPI** — বর্তমান cost efficiency চলতে থাকলে পুরো project-এর মোট খরচ কত হবে তার forecast।

**Exam trap:** সব variance ও index-এ EV প্রথমে থাকে (CV = EV − AC, SV = EV − PV, CPI = EV/AC, SPI = EV/PV); আর critical path হলো সবচেয়ে **দীর্ঘ** path, সবচেয়ে ছোট নয়।

---

## 66. What is Software Configuration Management (SCM)?

```mermaid
flowchart LR
    Change[Source or configuration change] --> Version[Version control]
    Version --> Review[Review and approval]
    Review --> Build[Reproducible build]
    Build --> Artifact[Versioned artifact]
    Artifact --> Deploy[Controlled deployment]
```

**SCM** হলো source code, configuration, documentation, build artifact, and release state controlledভাবে manage করা। Goal: any released version কী ছিল, কী change হলো, এবং rollback কীভাবে হবে তা জানা।

| SCM practice | Purpose |
|---|---|
| Version control | code/history/branch manage |
| Code review | change quality and knowledge sharing |
| Build automation | reproducible artifact create |
| Configuration control | environment setting tracked/manage |
| Change control | approved change trace করা |
| Release management | version, rollout, rollback coordinate |

```text
Commit -> CI build/test -> versioned artifact -> staging -> approved production rollout
                                                   |
                                             rollback candidate retained
```

“Works on my machine” SCM failure-এর classic symptom। Build, dependency, and configuration reproducible হওয়া দরকার। Secrets version control-এ রাখা যাবে না; secret reference and access policy manage করতে হবে।

---

## 67. How do you handle a deadline at risk?

```mermaid
flowchart TD
    Signal[Forecast shows deadline risk] --> Cause[Identify critical cause and evidence]
    Cause --> Options{Choose explicit trade-off}
    Options --> Scope[Reduce or phase scope]
    Options --> Date[Renegotiate date]
    Options --> Capacity[Add suitable capacity carefully]
    Scope & Date & Capacity --> Communicate[Communicate decision, owner and new forecast]
```

Bad response হলো bad news hide করা। Risk দেখা দিলে early evidenceসহ communicate করুন।

```text
Signal: payment integration expected 4 days, day 3-এ SDK blocker unresolved
Action: update forecast, explain impact, present options
```

Possible trade-offs:

| Lever | Action | Consequence |
|---|---|---|
| Scope | low-value feature defer | fewer features, date protected |
| Schedule | date move | business timing impact |
| Resources | add skilled help | onboarding/coordination cost |
| Quality | reduce non-critical polish only | debt/risk may rise |
| Approach | simpler implementation | future capability limited |

Quality and security arbitraryভাবে cut করা rarely smart; production incident often deadline saving-এর চেয়ে expensive। Better option হতে পারে phased rollout: first cash-on-delivery scheduling, later prepaid scheduling।

## Monitoring and communication

Useful status report answers:

- What outcome was completed since last update?
- What is next milestone and current confidence?
- What risk/decision needs attention now?
- What changed from previous plan and why?

Metric select context অনুযায়ী: milestone forecast, cycle time, escaped defects, budget burn, availability, adoption. Metric team punish করার weapon হলে people game the number; learning tool হলে decision improve করে।

## Interview-ready answers

### Story points and hours-এর difference কী?

Hours are duration estimate; story points are team-relative measure of complexity, effort, and uncertainty. A team uses its historical throughput to turn points into a forecast, not a universal hour conversion.

### Deadline risk হলে কী করবেন?

First verify the signal and communicate early. Then explain impact, root cause, and options: reduce scope, move date, add appropriate help, simplify approach, or phase rollout. Stakeholder-এর সঙ্গে explicit trade-off decide করব rather than silently sacrificing quality.

### Risk management-এর steps কী?

Identify risks, analyze probability/impact, prioritize, define mitigation and contingency, assign owner, and monitor early warning signals. When a risk occurs, it becomes an issue and needs active resolution.
