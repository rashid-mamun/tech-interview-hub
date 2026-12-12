---
sidebar_position: 1
title: Computer Network
description: Study computer networking interview and exam questions covering the Internet, OSI model, physical and data link layers, IP addressing and subnetting, routing, TCP/IP, UDP, DNS, HTTP/HTTPS, application protocols and tools, wireless, network security, and network management.
keywords: [computer network interview questions, networking interview guide, subnetting, TCP IP interview, DNS HTTP interview, network security MCQ]
---

# Computer Networking Interview & Exam Guide

এই section software engineer interview এবং Bangladesh-এর সরকারি চাকরির পরীক্ষা (MCQ + written) দুটোর জন্য সাজানো। Layer অনুযায়ী নিচ থেকে ওপরে পড়লে একটি request-এর পুরো যাত্রা—cable থেকে HTTP response পর্যন্ত—পরিষ্কার হবে।

```mermaid
flowchart LR
    A[Internet basics] --> B[OSI model] --> C[Physical] --> D[Data link]
    D --> E[IP and subnetting] --> F[Routing] --> G[TCP/IP, UDP, handshake]
    G --> H[DNS, client-server, HTTP] --> I[Protocols and tools]
    I --> J[Wireless] --> K[Security] --> L[Management]
```

## Chapters

1. [Introduction to the Internet](./1-introduction-to-internet/index.md)
2. [Protocols & OSI Model](./2-internet-protocols/index.md)
3. [Physical Layer, Cabling & Devices](./3-physical-layer-cabling-devices/index.md)
4. [Data Link Layer](./4-data-link-layer/index.md)
5. [IP Addressing & Subnetting](./5-ip-addressing-subnetting/index.md)
6. [Routing](./6-routing/index.md)
7. [TCP/IP](./7-tcp-ip/index.md)
8. [UDP](./8-udp/index.md)
9. [TCP Handshakes](./9-tcp-handshakes/index.md)
10. [DNS Internals](./10-dns-internals/index.md)
11. [Client-Server & Proxies](./11-server-client-architecture/index.md)
12. [HTTP & HTTPS](./12-http-https/index.md)
13. [Application Protocols, Ports & Tools](./13-application-protocols-ports-tools/index.md)
14. [Wireless & Mobile](./14-wireless-mobile/index.md)
15. [Network Security](./15-network-security/index.md)
16. [Network Management & Automation](./16-network-management-automation/index.md)

## Suggested study order

- **Govt exam (MCQ/written):** Chapter 2–6 (OSI, cabling, devices, CRC/Hamming, subnetting, routing numerical), তারপর 13–16 (ports, tools, wireless security, security concepts, configuration management)।
- **SWE interview:** Chapter 7–12 (TCP/UDP, handshake, DNS, proxy/load balancer, HTTP/TLS), তারপর 5 ও 15।
- প্রতিটি প্রশ্নের **Exam trap** লাইনগুলো পরীক্ষার আগে আলাদা করে revise করুন।

## Interview focus

- DNS resolve হলেও request কেন fail করতে পারে?
- TCP reliability কীভাবে ordering, acknowledgement ও retransmission নিশ্চিত করে?
- Connection, read এবং idle timeout কীভাবে আলাদা?
- HTTPS কোন threat প্রতিরোধ করে, আর কোনটি করে না?
- Reverse proxy, load balancer ও API gateway-এর পার্থক্য কী?
- একটি /26 subnet-এ কয়টি usable host থাকে, এবং কেন?
