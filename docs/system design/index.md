---
sidebar_position: 1
title: System Design
description: Master system design interview questions covering scalability, databases, caching, queues, APIs, distributed systems, microservices, reliability, and security.
keywords: [system design interview questions, system design interview guide, distributed systems interview, backend architecture interview]
---

# System Design Interview Guide

System design interview-এর লক্ষ্য কোনো “perfect architecture” বলা নয়। লক্ষ্য হলো ambiguous problem পরিষ্কার করা, scale estimate করা, একটি coherent design তৈরি করা এবং constraints অনুযায়ী trade-off defend করা। এই section component list-এর বদলে সেই decision-making process শেখায়।

```mermaid
flowchart LR
    R[Requirements] --> E[Scale estimates]
    E --> A[API and data model]
    A --> H[High-level design]
    H --> B[Bottlenecks and failures]
    B --> T[Trade-offs]
```

## Core learning path

1. [Fundamentals and Interview Approach](./1-fundamentals-and-approach/index.md)
2. [Scalability](./2-scalability/index.md)
3. [Databases](./3-databases/index.md)
4. [Caching](./4-caching/index.md)
5. [Messaging and Queues](./5-messaging-queues/index.md)
6. [API Design](./6-api-design/index.md)

এখানে requirements, capacity estimation, stateless scaling, data model, cache strategy, asynchronous processing এবং external contract-এর ভিত্তি তৈরি হবে।

## Distributed architecture

1. [Distributed Systems](./7-distributed-systems/index.md)
2. [Microservices](./8-microservices/index.md)
3. [Storage Systems](./9-storage-systems/index.md)
4. [Real-World System Designs](./10-real-world-systems/index.md)

এই অংশে consistency, partitioning, replication, coordination, service boundary এবং workload-specific architecture নিয়ে practice করুন।

## Production readiness

1. [Reliability and Fault Tolerance](./11-reliability-fault-tolerance/index.md)
2. [Security](./12-security/index.md)
3. [Observability and Monitoring](./13-observability/index.md)
4. [Cloud Infrastructure](./14-cloud-infrastructure/index.md)

একটি design production-ready তখনই, যখন dependency failure, overload, data loss, unauthorized access এবং incident diagnosis-এর পরিকল্পনা থাকে।

## A repeatable interview framework

1. **Clarify:** users, use cases, scope এবং success criteria নির্ধারণ করুন।
2. **Quantify:** traffic, storage, bandwidth ও growth estimate করুন।
3. **Define contracts:** API এবং core data model লিখুন।
4. **Draw the flow:** client থেকে storage পর্যন্ত critical request path দেখান।
5. **Find pressure points:** hot key, large fan-out, slow dependency, queue backlog ও regional failure বিবেচনা করুন।
6. **Choose deliberately:** consistency, latency, availability, cost ও complexity-এর trade-off বলুন।
7. **Operate:** metrics, logs, traces, alerts, deployment ও recovery plan যোগ করুন।

## How to practice

প্রথম pass-এ 35–45 মিনিটের মধ্যে end-to-end design শেষ করুন। দ্বিতীয় pass-এ একটি subsystem—যেমন feed generation, rate limiter বা distributed cache—deep dive করুন। Answer review করার সময় assumptions স্পষ্ট ছিল কি না, numbers design-কে influence করেছে কি না এবং প্রতিটি major choice-এর alternative বলা হয়েছে কি না যাচাই করুন।
