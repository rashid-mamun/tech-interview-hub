---
sidebar_position: 1
title: 'DNS Internals'
---

## 83. What is the Domain Name System (DNS)?
**DNS (Domain Name System)** হলো ইন্টারনেটের একটি ডিস্ট্রিবিউটেড ডেটাবেস সিস্টেম, যা মানুষের পড়ার উপযোগী ডোমেইন নেমকে (যেমন: `google.com`) মেশিনের পড়ার উপযোগী IP অ্যাড্রেসে (যেমন: `142.250.190.46`) রূপান্তর করে। সহজ কথায়, এটি ইন্টারনেটের ডিরেক্টরি হিসেবে কাজ করে।

### Which ports and transport protocols does DNS use?

| Fact | Value |
| :--- | :--- |
| Layer | Application layer protocol |
| Transport | **UDP 53** (সাধারণ query), **TCP 53** (truncated/বড় response, zone transfer) |
| Encrypted DNS | **DoT** (DNS over TLS) = TCP **853** (RFC 7858); **DoH** (DNS over HTTPS) = **443** (RFC 8484); DoQ (DNS over QUIC) = UDP 853 |
| Core RFC | RFC 1034, RFC 1035 (1987); আবিষ্কারক Paul Mockapetris (1983) |
| Header size | 12 byte |
| Limits | একটি label সর্বোচ্চ 63 byte; পুরো name সর্বোচ্চ 255 byte (text-এ 253 character) |
| Classic UDP payload | 512 byte; **EDNS(0)** দিয়ে বড় (সাধারণত 1232 byte recommended) |

- Response UDP size limit ছাড়ালে server **TC (truncated) bit** set করে; client তখন একই query **TCP 53**-এ আবার পাঠায়।

**Exam trap:** "DNS শুধু UDP ব্যবহার করে" ভুল; zone transfer ও বড় response-এর জন্য **TCP 53** লাগে। DoT port 853, DoH port 443।

### Why was DNS created instead of using IP addresses directly?
মানুষের মস্তিষ্কের পক্ষে হাজার হাজার ওয়েবসাইটের জটিল সংখ্যার IP অ্যাড্রেস মুখস্থ রাখা প্রায় অসম্ভব। কিন্তু কোনো ওয়েবসাইটের নাম (যেমন `facebook.com`) মনে রাখা খুব সহজ। মানুষের এই সুবিধার জন্যই IP অ্যাড্রেসের বিকল্প হিসেবে ডোমেইন নেম এবং এদের রেজল্যুশনের জন্য DNS সিস্টেম তৈরি করা হয়েছে। এছাড়া DNS-এর আগে ARPANET-এ সবাই একটি central `HOSTS.TXT` file download করত; host বাড়ায় সেটি অচল হয়ে যায়, তাই distributed DNS আসে (1983)।

**Exam trap:** DNS-এর পূর্বসূরি central **HOSTS.TXT** file; তার উত্তরসূরি local `hosts` file আজও DNS query-র **আগে** check হয়।

### How does DNS help with load balancing and fault tolerance?
DNS শুধুমাত্র নামকে আইপিতেই রূপান্তর করে না, এটি ট্রাফিক ম্যানেজমেন্টেও সাহায্য করে:
- **Load Balancing (Round-Robin DNS):** একটি ডোমেইনের বিপরীতে একাধিক IP অ্যাড্রেস অ্যাসাইন করা যায়। যখন ইউজাররা ওই ডোমেইনে রিকোয়েস্ট পাঠায়, DNS তখন পর্যায়ক্রমে (round-robin) ভিন্ন ভিন্ন IP রিটার্ন করে, ফলে ট্রাফিক একাধিক সার্ভারে ভাগ হয়ে যায়।
- **Fault Tolerance/Failover:** যদি কোনো সার্ভার ডাউন বা অফলাইন হয়ে যায়, ব্যাকএন্ড ডেভেলপাররা DNS রেকর্ড আপডেট করে ট্রাফিক অন্য একটি সুস্থ (healthy) সার্ভারের IP-তে রিডাইরেক্ট করে দিতে পারেন (কার্যকর হতে record-এর TTL পর্যন্ত সময় লাগে)।

**Exam trap:** Round-robin DNS load ভাগ করে, কিন্তু নিজে health check বা failover করে না।

### What is the difference between a DNS zone and a DNS record?

| বৈশিষ্ট্য | 📝 DNS Record | 🗂️ DNS Zone |
| :--- | :--- | :--- |
| **সংজ্ঞা** | এটি হলো DNS ডেটাবেসের একটি সিঙ্গেল এন্ট্রি বা তথ্য (যেমন A রেকর্ড, MX রেকর্ড)। | এটি হলো একটি ডোমেইন স্পেসের অংশ, যার পরিচালনার দায়িত্ব নির্দিষ্ট কোনো অ্যাডমিনিস্ট্রেটরের কাছে থাকে। |
| **কাজ** | এটি নির্দিষ্ট একটি ডোমেইনের কোনো একটি প্রপার্টি ডিফাইন করে। | একটি DNS Zone-এর ভেতরে ওই ডোমেইন এবং তার সাবডোমেইনের সমস্ত DNS Record গুলোকে একটি ফাইলে (Zone File) সংগঠিত রাখা হয়। প্রতিটি zone-এ একটি **SOA** ও কমপক্ষে একটি **NS** record থাকে। |

- **Zone transfer:** primary থেকে secondary authoritative server-এ zone copy হয় **TCP 53**-এ: **AXFR** = full transfer, **IXFR** = incremental transfer। Primary পরিবর্তনের পর **NOTIFY** পাঠায়; secondary SOA-র **serial number** বেড়েছে কিনা দেখে transfer নেয়।

**Exam trap:** Domain আর zone এক নয় (একটি domain-এর অংশ আলাদা zone হিসেবে delegate করা যায়)। Zone transfer **TCP**-তে হয়; unrestricted AXFR একটি security flaw।

### Why is DNS often called the "Phonebook of the Internet"?
টেলিফোন ডিরেক্টরিতে যেমন মানুষের নামের পাশে তাদের ফোন নম্বর লেখা থাকে, ঠিক তেমনি DNS সার্ভারে ওয়েবসাইটের ডোমেইন নেমের পাশে তাদের IP অ্যাড্রেস লেখা থাকে। আপনি নাম খুঁজলে DNS আপনাকে রিয়েল আইপি অ্যাড্রেস বা নম্বরটা বের করে দেয়। এ কারণেই একে ইন্টারনেটের ফোনবুক বলা হয়।

**Exam trap:** Phonebook analogy-তে নাম = domain name, নম্বর = IP address; lookup-এর দিক name → IP হলো forward lookup।

### What is the difference between forward and reverse DNS lookup?
- **▶️ Forward DNS Lookup:** ডোমেইন নেম (যেমন `google.com`) থেকে IP অ্যাড্রেস বের করার প্রক্রিয়াকে ফরোয়ার্ড লুকআপ বলে। এটিই সবচেয়ে বেশি ব্যবহৃত হয়।
- **◀️ Reverse DNS Lookup (rDNS):** IP অ্যাড্রেস (যেমন `142.250.190.46`) থেকে সেই আইপিটি কোন ডোমেইনের সাথে যুক্ত, তা বের করার প্রক্রিয়াকে রিভার্স লুকআপ বলে। এটি স্প্যাম চেকিং এবং ট্রাবলশুটিং-এর কাজে ব্যবহৃত হয়। এর জন্য **PTR** record ব্যবহৃত হয়, যা বিশেষ domain-এ থাকে: IPv4-এ `in-addr.arpa` (octet উল্টো ক্রমে), IPv6-এ `ip6.arpa`।

```text
IP: 142.250.190.46
Reverse query name: 46.190.250.142.in-addr.arpa. → PTR → hostname
```

**Exam trap:** PTR record domain owner-এর zone-এ নয়, **IP block-এর owner-এর** (সাধারণত ISP/hosting provider) reverse zone-এ থাকে। Forward = A/AAAA, reverse = PTR।

---

## 84. How does DNS resolve domain names to IP addresses?

![DNS resolution flow: stub resolver, recursive resolver, root, TLD and authoritative servers](./dns_resolution_flow.svg)

> DNS রেজল্যুশন ফ্লো (Browser Cache -> OS Cache/hosts file -> Resolver -> Root -> TLD -> Authoritative -> Cache)

### Step-by-step DNS Resolution

1. **Browser -> Local Cache**  
   প্রথমে ব্রাউজারের ক্যাশে, তারপর OS-এর ক্যাশে ও **hosts file**-এ খোঁজে (OS-এর এই অংশটিকে **stub resolver** বলে)। আগে ভিজিট করা থাকলে এখানেই পাওয়া যায়, বাকি ধাপের দরকার হয় না।

2. **Recursive Resolver**  
   না পেলে ISP-এর বা পাবলিক রিজলভারের (যেমন Google-এর `8.8.8.8`) কাছে যায়। এটি পুরো চেইনটি পরিচালনা করে।

3. **Root Server -> TLD ঠিকানা**  
   রিজলভার Root Server-কে জিজ্ঞেস করে। Root Server জানে না `example.com`-এর IP, কিন্তু জানে `.com`-এর TLD সার্ভার কোথায়, সেটি দিয়ে দেয়।

4. **TLD Server -> Authoritative ঠিকানা**  
   `.com` TLD সার্ভার জানে `example.com` কোন Authoritative Server ব্যবহার করে, সেটির ঠিকানা দেয়।

5. **Authoritative Server -> চূড়ান্ত IP**  
   এটিই আসল উত্তর দেয়। Domain-এর DNS রেকর্ড এখানেই থাকে।

6. **ক্যাশ করা হয়**  
   পুরো উত্তরটি TTL (Time to Live) সময়ের জন্য ক্যাশে সংরক্ষিত হয়, যাতে পরের বার আবার পুরো চেইন না ঘুরতে হয়।

> Tip: Cache hit হলে প্রক্রিয়াটি মাত্র **কয়েক মিলিসেকেন্ডে** শেষ হয়; cache না থাকলে পুরো chain-এ সাধারণত কয়েক দশ থেকে কয়েকশো মিলিসেকেন্ড লাগে।

### What are the stub resolver and the hosts file?

- **Stub resolver:** OS-এর ছোট resolver library (Windows DNS Client service, Linux glibc/systemd-resolved)। এটি cache ও hosts file দেখে, না পেলে configured recursive resolver-কে একটি **recursive query** পাঠায়। Stub resolver নিজে root/TLD-এ iteration করে না।
- **hosts file:** local static name → IP mapping। Linux/macOS: `/etc/hosts`, Windows: `C:\Windows\System32\drivers\etc\hosts`। Linux-এ hosts file আগে নাকি DNS আগে, তা `/etc/nsswitch.conf` ঠিক করে (সাধারণত `hosts: files dns`)।
- ব্যবহার: local testing, ad/malware domain block; আবার malware-ও hosts file বদলে user-কে fake site-এ পাঠাতে পারে।

**Exam trap:** Resolution order: browser cache → OS cache/**hosts file** → recursive resolver → root → TLD → authoritative। hosts file DNS server query-র **আগে** check হয়।

### What is the difference between an authoritative DNS server and a recursive resolver?

| সার্ভার | 🛡️ Authoritative DNS Server | 🕵️‍♂️ Recursive Resolver |
| :--- | :--- | :--- |
| **সংজ্ঞা** | এটি হলো ডেটাবেসের সেই অরিজিনাল সার্ভার, যার কাছে নির্দিষ্ট ডোমেইনটির জন্য সর্বশেষ এবং সঠিক DNS রেকর্ডগুলো জমা থাকে। এটিই চূড়ান্ত উত্তর দেয়। | এটি হলো ইউজারের ডিভাইস (বা ISP) থেকে পাঠানো রিকোয়েস্ট গ্রহণকারী সার্ভার। |
| **কাজের ধরন** | এর কাছে সব রেকর্ড সেভ করা থাকে। | এর নিজের কাছে সব উত্তর থাকে না, বরং ইউজারের হয়ে এটি অন্যান্য সার্ভারকে পর্যায়ক্রমে প্রশ্ন করে আইপি অ্যাড্রেসটি খুঁজে এনে ইউজারকে দেয়। |

**Exam trap:** Cache থেকে দেওয়া উত্তর **non-authoritative** (nslookup-এ "Non-authoritative answer" দেখায়); শুধু authoritative server-এর উত্তরে **AA** flag থাকে। উদাহরণ: resolver = `8.8.8.8`, `1.1.1.1`; authoritative = Route 53, Cloudflare DNS।

### What is the role of a DNS resolver in the DNS resolution process?

**DNS Resolver** (বা Recursive Resolver) হলো ক্লায়েন্ট এবং DNS ইনফ্রাস্ট্রাকচারের মধ্যকার **মধ্যস্থতাকারী (Middleman)**। পুরো DNS রেজোলিউশন প্রক্রিয়ায় এটিই সবচেয়ে সক্রিয় ভূমিকা পালন করে।

যখন আপনি ব্রাউজারে `www.example.com` টাইপ করেন:

**1. ব্রাউজার শুধু Resolver-কে চেনে**  
ব্রাউজার সরাসরি কোনো Root বা TLD সার্ভারের সঙ্গে কথা বলে না — শুধু Resolver-এর কাছে প্রশ্ন পাঠায়।

**2. Resolver নিজে তদন্ত শুরু করে**  
Resolver তখন একে একে তিনটি জায়গায় যায়:

| ধাপ | কার কাছে যায় | কী জানতে চায় |
| --- | --- | --- |
| 1 | **Root Server** | `.com`-এর TLD সার্ভার কোথায়? |
| 2 | **TLD Server** | `example.com`-এর Authoritative সার্ভার কোথায়? |
| 3 | **Authoritative Server** | `www.example.com`-এর IP কত? |

**3. উত্তর Cache করে রাখে**  
চূড়ান্ত IP পেলে সেটি নির্দিষ্ট সময় (TTL) পর্যন্ত Cache-এ সংরক্ষণ করে। পরবর্তীতে একই প্রশ্ন এলে সব ধাপ না ঘুরে সরাসরি Cache থেকেই উত্তর দেয় — এতে সময় ও ব্যান্ডউইথ দুটোই বাঁচে।

**Exam trap:** Browser কখনো সরাসরি Root বা TLD-এর সাথে কথা বলে না। যে resolver Internet-এর যে কারো query নেয় তাকে **open resolver** বলে; এটি amplification attack-এ অপব্যবহার হয়।

### Describe the difference between an Iterative and a Recursive DNS query.

DNS রেজোলিউশনে দুটি ভিন্ন পদ্ধতিতে প্রশ্ন করা যায় — **Recursive** এবং **Iterative**। মূল পার্থক্য হলো **কে কাজটা করে।**

#### Recursive Query — "আপনিই খুঁজে দিন"

এখানে ক্লায়েন্ট Resolver-কে বলে: *"আমি শুধু চূড়ান্ত উত্তর চাই, বাকিটা আপনি সামলান।"*

Resolver তখন নিজেই Root → TLD → Authoritative সার্ভারে গিয়ে পুরো কাজ শেষ করে ক্লায়েন্টকে শুধু IP ফেরত দেয়।

```text
Client ──► Resolver ──► Root Server
                    ◄──
                    ──► TLD Server
                    ◄──
                    ──► Authoritative Server
                    ◄──
Client ◄── Resolver (চূড়ান্ত IP)
```

> ক্লায়েন্ট একটাই প্রশ্ন করে, একটাই উত্তর পায়। মাঝের সব ঝামেলা Resolver-এর।

#### Iterative Query — "যতটুকু জানেন বলুন"

এখানে Resolver প্রতিটি সার্ভারকে জিজ্ঞেস করে, আর সার্ভার সম্পূর্ণ উত্তর না দিয়ে বলে: *"আমি জানি না, তবে এই সার্ভারকে জিজ্ঞেস করো।"*

Resolver নিজেই পর্যায়ক্রমে এগিয়ে যায়।

```text
Resolver ──► Root Server
         ◄── "জানি না, TLD-কে জিজ্ঞেস করো"
Resolver ──► TLD Server
         ◄── "জানি না, Authoritative-কে জিজ্ঞেস করো"
Resolver ──► Authoritative Server
         ◄── "IP হলো 93.184.216.34" ✅
```

> প্রতিটি সার্ভার শুধু **পরের ঠিকানা** দেয় — চূড়ান্ত উত্তর নয় (শেষ ধাপে Authoritative সার্ভার ছাড়া)।

**Exam trap:** একটি সাধারণ lookup-এ **দুটোই** ঘটে: stub → resolver recursive (RD flag = 1), resolver → root/TLD/authoritative iterative। Root server recursion সমর্থন করে না।

### Can you walk through a full DNS resolution step by step?
ধরা যাক একজন ইউজার `example.com` ভিজিট করতে চাইছে:
1. **💾 Local Cache Check:** প্রথমে ব্রাউজার এবং ওএস (OS) তাদের নিজেদের ক্যাশ চেক করবে। না পেলে রিকোয়েস্ট যাবে ISP-এর Recursive Resolver-এর কাছে।
2. **🌐 Recursive Resolver to Root Server:** রিসলভারের ক্যাশেও উত্তর না থাকলে, সে প্রথমে একটি গ্লোবাল **Root DNS Server**-কে প্রশ্ন করবে।
3. **🏷️ Root to TLD Server:** রুট সার্ভার আইপি জানে না, কিন্তু সে `.com`-এর দায়িত্বে থাকা **TLD (Top-Level Domain) Server**-এর ঠিকানা বলে দেবে।
4. **🏢 Resolver to TLD Server:** রিসলভার এবার TLD সার্ভারকে প্রশ্ন করবে। TLD সার্ভার `example.com`-এর **Authoritative Name Server**-এর ঠিকানা (NS record) বলে দেবে।
5. **🛡️ Resolver to Authoritative Server:** রিসলভার এবার অথরিটেটিভ সার্ভারকে প্রশ্ন করবে। এই সার্ভার তার ডেটাবেস থেকে `example.com`-এর আইপি অ্যাড্রেসটি রিসলভারকে দেবে।
6. **✅ Return to User:** রিসলভার আইপিটি পেয়ে ব্রাউজারকে রিটার্ন করবে এবং ভবিষ্যতের জন্য নিজের কাছে ক্যাশ করে রাখবে।

**Exam trap:** Root ও TLD server **কখনো চূড়ান্ত উত্তরের IP দেয় না, শুধু referral দেয়** (পরের server-এর NS record + তাদের glue A/AAAA IP); root/TLD একে অপরকে query করে না, resolver নিজে প্রত্যেককে query করে।

### How do TTL and negative caching work?

- **TTL (Time to Live):** প্রতিটি record-এর সাথে seconds-এ একটি 32-bit value; resolver ওই সময় পর্যন্ত record cache রাখে।
- **Low TTL (60–300 s):** পরিবর্তন দ্রুত কার্যকর (failover, migration), কিন্তু query বেশি। **High TTL (3600–86400 s):** কম query, কিন্তু পরিবর্তন কার্যকর হতে দেরি।
- "DNS propagation" আসলে কোনো push নয়; পুরনো cache-এর TTL শেষ হওয়ার অপেক্ষা।
- **Negative caching (RFC 2308):** NXDOMAIN বা NODATA উত্তরও cache হয়; TTL হয় SOA record-এর **MINIMUM** field ও SOA-র নিজস্ব TTL-এর মধ্যে যেটি ছোট।

**Exam trap:** Migration-এর আগে TTL কমিয়ে রাখতে হয়; "record নেই" উত্তরও cache হয়।

---

## 85. What are the types of DNS records (A, CNAME, MX, and more)?

DNS Record হলো DNS ডেটাবেজে সংরক্ষিত নির্দেশিকা, যা বলে দেয় একটি ডোমেইনের সাথে কোন IP বা সার্ভার যুক্ত। প্রতিটি রেকর্ডের আলাদা উদ্দেশ্য আছে।

#### A Record — Address Record

একটি ডোমেইনকে **IPv4 ঠিকানার** সাথে যুক্ত করে। সবচেয়ে মৌলিক এবং বহুল ব্যবহৃত রেকর্ড।

```text
example.com  →  93.184.216.34
```

> ব্রাউজারে ডোমেইন লিখলে শেষ পর্যন্ত এই রেকর্ডই (IPv6-এর ক্ষেত্রে AAAA) কাজে আসে।

#### AAAA Record — IPv6 Address Record

A Record-এর মতোই, তবে **IPv6 ঠিকানার** জন্য।

```text
example.com  →  2606:2800:220:1:248:1893:25c8:1946
```

#### CNAME Record — Canonical Name Record

একটি ডোমেইনকে অন্য একটি ডোমেইনের দিকে **নির্দেশ করে** (IP-র দিকে নয়)।

```text
www.example.com  →  example.com
blog.example.com →  example.com
```

> একটি মূল ডোমেইনের একাধিক Alias তৈরি করতে ব্যবহার হয়। CNAME কখনো সরাসরি IP ধরে না। একই নামে CNAME-এর সাথে অন্য কোনো record থাকতে পারে না, তাই apex domain-এ CNAME রাখা যায় না।

#### MX Record — Mail Exchange Record

ডোমেইনের **ইমেইল কোন সার্ভারে যাবে** তা নির্ধারণ করে। Priority নম্বর দিয়ে কোন সার্ভার আগে ব্যবহার হবে তা ঠিক করা যায়।

```text
example.com  →  Priority 10  →  mail1.example.com
example.com  →  Priority 20  →  mail2.example.com  (backup)
```

> Priority সংখ্যা যত কম, সার্ভার তত বেশি অগ্রাধিকার পায়। MX-এর target অবশ্যই একটি hostname (যার A/AAAA আছে); সরাসরি IP বা CNAME হওয়া উচিত নয় (RFC 2181)।

#### TXT Record — Text Record

ডোমেইন সম্পর্কে যেকোনো **টেক্সট তথ্য** সংরক্ষণ করে। মূলত যাচাইকরণ ও নিরাপত্তার কাজে ব্যবহৃত হয়।

```text
example.com  →  "v=spf1 include:_spf.google.com ~all"
```

সাধারণ ব্যবহার:

| উদ্দেশ্য | উদাহরণ |
| --- | --- |
| SPF | ইমেইল স্প্যাম রোধ |
| DKIM | ইমেইল সত্যতা যাচাই |
| DMARC | SPF/DKIM fail করলে কী করতে হবে তার policy (`_dmarc.example.com`-এ) |
| Domain Verification | Google, Facebook সাইট যাচাই |

#### NS Record — Name Server Record

ডোমেইনের জন্য কোন **Authoritative Name Server** দায়িত্বপ্রাপ্ত তা জানায়।

```text
example.com  →  ns1.hostingprovider.com
example.com  →  ns2.hostingprovider.com
```

> ডোমেইন কিনলে এই রেকর্ড দিয়েই DNS কোথায় পরিচালিত হবে তা ঠিক করা হয়।

#### PTR Record — Pointer Record

A Record-এর **বিপরীত কাজ** করে — IP ঠিকানা থেকে ডোমেইন নাম খোঁজে বের করে। এটিকে Reverse DNS-ও বলা হয়।

```text
93.184.216.34  →  example.com
```

> ইমেইল সার্ভার যাচাই এবং নেটওয়ার্ক ট্রাবলশুটিংয়ে কাজে আসে।

#### SOA Record — Start of Authority Record

একটি DNS Zone-এর **প্রাথমিক তথ্য** ধারণ করে। প্রতিটি Zone-এ একটিমাত্র SOA Record থাকে।

ধারণ করে: Primary Name Server (MNAME), Admin ইমেইল (RNAME; `@`-এর জায়গায় `.`), Serial Number (প্রতি পরিবর্তনে বাড়াতে হয়, সাধারণত `YYYYMMDDnn`), Refresh/Retry/Expire সময়, এবং MINIMUM (negative caching TTL)।

#### SRV Record — Service Record

নির্দিষ্ট **সার্ভিসের** (যেমন VoIP, গেমিং) হোস্ট ও পোর্ট নম্বর নির্ধারণ করে।

```text
_sip._tcp.example.com  →  Priority 10, Weight 60, Port 5060, sip.example.com
```

> Format: `_service._proto.name TTL IN SRV priority weight port target`। কম priority আগে; একই priority-তে weight অনুপাতে load ভাগ হয়।

#### CAA Record — Certification Authority Authorization

কোন **Certificate Authority (CA)** এই domain-এর TLS certificate issue করতে পারবে তা নির্ধারণ করে (RFC 8659)। CA certificate দেওয়ার আগে CAA check করতে বাধ্য; browser এটি check করে না।

```text
example.com  →  CAA 0 issue "letsencrypt.org"
```

#### DNSSEC Records — DNSKEY, RRSIG, DS

| Record | কাজ |
| --- | --- |
| DNSKEY | Zone-এর public key (ZSK ও KSK) |
| RRSIG | একটি record set-এর digital signature |
| DS | Parent zone-এ রাখা child-এর key-এর hash (chain of trust) |
| NSEC/NSEC3 | "এই নাম নেই" — এর signed প্রমাণ |

**Exam trap:** AAAA = IPv6 (128-bit)। MX-এ **কম number = বেশি priority**। SPF, DKIM, DMARC আলাদা record type নয়, সবই **TXT**। CAA check করে CA, browser নয়।

### What is the difference between an A record and an AAAA record?

| রেকর্ড | 🔹 IPv4 (A Record) | 🔹 IPv6 (AAAA Record) |
| :--- | :--- | :--- |
| **সংজ্ঞা** | ডোমেইন নেমকে 32-bit **IPv4** অ্যাড্রেসের সাথে যুক্ত করে। | ডোমেইন নেমকে 128-bit **IPv6** অ্যাড্রেসের সাথে যুক্ত করে। |
| **উদাহরণ** | `192.168.1.1` | `2001:0db8::8a2e:0370:7334` |

### What is a PTR record and when is it used?
**PTR (Pointer) Record** হলো A Record-এর ঠিক উল্টো। এটি একটি আইপি অ্যাড্রেসকে ডোমেইন নেমের সাথে যুক্ত করে এবং **Reverse DNS Lookup**-এর কাজে ব্যবহৃত হয়।
- **ব্যবহার:** মূলত অ্যান্টি-স্প্যাম ভেরিফিকেশনে এটি বেশি ব্যবহৃত হয়। ইমেইল রিসিভিং সার্ভার চেক করে যে আইপি থেকে ইমেইল এসেছে, সেই আইপির পিটিআর রেকর্ডে ডোমেইনটি উল্লেখ আছে কি না, যাতে স্প্যামারদের ব্লক করা যায়।

### What is a TXT record used for in backend configurations?
**TXT (Text) Record** মূলত ডোমেইনের সাথে সম্পর্কিত কোনো টেক্সট বা মেশিন-রিডেবল ডেটা স্টোর করতে ব্যবহৃত হয়। ব্যাকএন্ড এবং ডেভপ্সে এর ব্যাপক ব্যবহার রয়েছে:
- **Domain Verification:** Google Workspace, Office 365, বা AWS-এর মতো সার্ভিস ভেরিফাই করতে যে আপনি ডোমেইনের মালিক।
- **Email Security:** SPF, DKIM, এবং DMARC পলিসি সেট করতে, যা ইমেইল স্পুফিং রোধ করে।

### When would you use an ALIAS record instead of a CNAME?
- **CNAME-এর সীমাবদ্ধতা:** DNS রুলস অনুযায়ী, রুট বা এপেক্স ডোমেইনে (যেমন শুধু `example.com`) কোনো CNAME রেকর্ড বসানো যায় না, CNAME শুধু সাবডোমেইনে (যেমন `www.example.com`) ব্যবহার করা যায়।
- **ALIAS-এর সুবিধা:** ALIAS বা ANAME রেকর্ড এই সীমাবদ্ধতা দূর করে। এটি রুট ডোমেইনেই বসানো যায় এবং ব্যাকএন্ডে এটি CNAME এর মতই আরেকটি ডোমেইন বা সার্ভিসকে (যেমন AWS CloudFront, Heroku) পয়েন্ট করে, কিন্তু ক্লায়েন্ট যখন রিকোয়েস্ট করে তখন এটি ফাইনাল IP অ্যাড্রেসটাই রিটার্ন করে (যেন এটি একটি A রেকর্ড)।

**Exam trap:** ALIAS/ANAME কোনো RFC-standard record type নয়; এটি provider feature (Route 53 Alias, Cloudflare CNAME flattening)। Client শুধু A/AAAA দেখে।

---

## 86. What is the DNS hierarchy (Root DNS servers, TLDs, and authoritative DNS servers)?

```mermaid
flowchart TD
    Root[Root zone] --> COM[.com TLD]
    Root --> ORG[.org TLD]
    Root --> BD[.bd TLD]
    COM --> EX[example.com authoritative zone]
    EX --> WWW[www.example.com A or AAAA]
    EX --> MAIL[example.com MX]
```

DNS একটি **Tree-shaped** হায়ারার্কি অনুসরণ করে। একদম উপরে Root, তারপর TLD, তারপর Authoritative — এভাবে ধাপে ধাপে নিচে নামে।

#### Root DNS Server

DNS হায়ারার্কির একদম **শীর্ষে** অবস্থান। এটিকে `.` (dot) দিয়ে প্রকাশ করা হয়। বিশ্বে মাত্র **13টি Root Server identity** আছে (A থেকে M পর্যন্ত, পরিচালনা করে 12টি প্রতিষ্ঠান), যদিও আসল anycast instance-এর সংখ্যা ~1,900+।

এটি চূড়ান্ত উত্তরের IP জানে না — শুধু জানে কোন TLD-র দায়িত্ব কোন সার্ভারের (referral: NS record + glue A/AAAA IP)।

```text
প্রশ্ন: "google.com কোথায়?"
উত্তর: "জানি না, .com TLD সার্ভারকে জিজ্ঞেস করো → 192.5.6.30"
```

#### TLD Server

TLD মানে **Top-Level Domain**। Root-এর নিচের স্তর।

| TLD ধরন | উদাহরণ | পরিচালক |
| --- | --- | --- |
| Generic (gTLD) | `.com`, `.org`, `.net` | Registry: Verisign (`.com`, `.net`), PIR (`.org`); ICANN শুধু policy ও contract দেখে |
| Country Code (ccTLD) | `.bd`, `.uk`, `.jp` | সংশ্লিষ্ট দেশ (`.bd` ও `.বাংলা`: **BTCL**) |
| Sponsored (sTLD) | `.edu`, `.gov`, `.mil` | নির্দিষ্ট সংস্থা |
| New gTLD | `.app`, `.shop`, `.xyz` | বেসরকারি প্রতিষ্ঠান |
| Infrastructure | `.arpa` | IANA/IAB (reverse DNS) |

TLD সার্ভারও চূড়ান্ত উত্তরের IP জানে না — শুধু জানে কোন ডোমেইনের Authoritative সার্ভার কোথায় (NS record + glue IP)।

```text
প্রশ্ন: "google.com কোথায়?"
উত্তর: "জানি না, এর Authoritative সার্ভার → ns1.google.com"
```

#### Authoritative DNS Server

এটিই DNS হায়ারার্কির **চূড়ান্ত উত্তরদাতা**। কোনো ডোমেইনের সব DNS Record এখানেই সংরক্ষিত থাকে।

```text
প্রশ্ন: "google.com-এর IP কত?"
উত্তর: "142.250.185.46" ✅  ← চূড়ান্ত উত্তর
```

দুই ধরনের Authoritative Server:

**Primary** — মূল সার্ভার, যেখানে রেকর্ড সরাসরি সম্পাদনা হয়।  
**Secondary** — Primary-র কপি, Redundancy ও Load Balancing-এর জন্য।

```text
ব্রাউজার → Resolver → Root ("কোথায়?")
                     ↓
              TLD Server ("কোথায়?")
                     ↓
         Authoritative Server ("এই নাও IP") ✅
                     ↓
              Resolver → ব্রাউজার
```

> 💡 **মূল কথা:** Root জানে শুধু TLD-কে, TLD জানে শুধু Authoritative-কে, আর Authoritative জানে আসল উত্তর। এই তিন স্তরের মিলিত কাজেই DNS রেজোলিউশন সম্পন্ন হয়।

**Exam trap:** `.bd` ccTLD চালায় **BTCL**, BTRC নয়। ICANN `.com` চালায় না, চালায় **Verisign**। Registry TLD database চালায়, registrar (যেমন GoDaddy) customer-এর কাছে domain বিক্রি করে। `.bd`-এ সরাসরি second-level registration নেই (`.com.bd`, `.gov.bd` ইত্যাদি)।

### How many root DNS servers exist, and how are they managed?
এখানে একটি গুরুত্বপূর্ণ পার্থক্য বোঝা দরকার:

| বিষয় | সংখ্যা |
| --- | --- |
| **Root Server পরিচয়** (A–M) | 13টি |
| **Root server operator প্রতিষ্ঠান** | 12 (Verisign A ও J দুটো চালায়) |
| **আসল ভৌগোলিক সার্ভার (anycast instance)** | ~1,900+ (সারা বিশ্বে, ক্রমাগত বাড়ছে) |

এই 13টি নাম ঐতিহাসিকভাবে root-hints response-কে classic 512-byte DNS/UDP সীমার মধ্যে রাখার design constraint থেকে এসেছে। আধুনিক DNS-এ EDNS(0) এবং TCP থাকায় “DNS সর্বোচ্চ 512 byte”—এটি বর্তমানের absolute limit নয়; 13টি হলো logical root-server identity, physical instance নয়।

### Anycast — ~1,900+ সার্ভারের রহস্য

13টি পরিচয় থাকলেও প্রতিটি পরিচয়ের পেছনে শত শত ভৌগোলিক সার্ভার আছে — এই কৌশলের নাম **Anycast Routing**।

```text
আপনি বাংলাদেশ থেকে "F-Root" জিজ্ঞেস করলে
        ↓
Anycast সবচেয়ে কাছের F-Root সার্ভারে পাঠায়
        ↓
হয়তো সিঙ্গাপুর বা মুম্বাইয়ের সার্ভার উত্তর দেয়
        ↓
আপনি জানতেই পারেন না কোনটি উত্তর দিল ✅
```

ফলে বিশ্বের যেকোনো প্রান্ত থেকে Root Server দ্রুত ও নির্ভরযোগ্যভাবে পাওয়া যায়।

### 13টি Root Server ও তাদের পরিচালক

| নাম | IP ঠিকানা | পরিচালক |
| --- | --- | --- |
| **A** | 198.41.0.4 | Verisign |
| **B** | 170.247.170.2 (Nov 2023 থেকে; আগে 199.9.14.201) | USC-ISI |
| **C** | 192.33.4.12 | Cogent Communications |
| **D** | 199.7.91.13 | University of Maryland |
| **E** | 192.203.230.10 | NASA |
| **F** | 192.5.5.241 | Internet Systems Consortium (ISC) |
| **G** | 192.112.36.4 | US DoD (DISA) |
| **H** | 198.97.190.53 | US Army Research Lab |
| **I** | 192.36.148.17 | Netnod (Sweden) |
| **J** | 192.58.128.30 | Verisign |
| **K** | 193.0.14.129 | RIPE NCC (Europe) |
| **L** | 199.7.83.42 | ICANN |
| **M** | 202.12.27.33 | WIDE Project (Japan) |

### কীভাবে পরিচালিত হয়?

**ICANN (Internet Corporation for Assigned Names and Numbers)**-এর affiliate **PTI** IANA function হিসেবে root zone-এর content পরিচালনা করে, তবে প্রতিটি Root Server আলাদা প্রতিষ্ঠান স্বাধীনভাবে পরিচালনা করে (RSSAC-এ coordinate করে)।

পরিচালনার মূল স্তম্ভ তিনটি:

**1. বিকেন্দ্রীভূত নিয়ন্ত্রণ**  
কোনো একটি সরকার বা কোম্পানির একক নিয়ন্ত্রণ নেই। NASA, বিশ্ববিদ্যালয়, বেসরকারি প্রতিষ্ঠান — সবাই মিলে পরিচালনা করে।

**2. Root Zone File**  
সব Root Server একটি কেন্দ্রীয় ফাইল অনুসরণ করে — **Root Zone File** — যেখানে সব TLD-র তথ্য থাকে। IANA (PTI) এর content পরিচালনা করে, আর Verisign (Root Zone Maintainer) এটি compile, sign ও বিতরণ করে।

**3. DNSSEC**  
Root Zone File-এ ডিজিটাল স্বাক্ষর যোগ করে (2010 থেকে) নিরাপত্তা নিশ্চিত করা হয়, যাতে কেউ ভুয়া তথ্য ঢোকাতে না পারে।

### যদি Root Server ডাউন হয়?

```text
একটি Root Server ডাউন
        ↓
Anycast স্বয়ংক্রিয়ভাবে
পরবর্তী কাছের সার্ভারে রুট করে
        ↓
ব্যবহারকারী কিছুই টের পায় না ✅
```

তাছাড়া Resolver-এ **Cache** থাকে — তাই Root Server ছাড়াও কিছুক্ষণ ইন্টারনেট চলতে পারে। আর একটি পুরো letter (যেমন সব F-root instance) down হলে resolver বাকি 12টি letter-এর যেকোনোটিতে query করে।

> 💡 **সহজ কথা:** Root Server 13টি *নামে*, কিন্তু ~1,900+ *শরীরে* — বিশ্বজুড়ে ছড়িয়ে আছে। ICANN/IANA root zone-এর content দেখে, কিন্তু একা নিয়ন্ত্রণ করে না — এটাই ইন্টারনেটের শক্তি।

**Exam trap:** "13টি physical root server" ভুল; 13টি **identity/letter**, operator 12টি, physical instance হাজারের বেশি। 13 সংখ্যাটি এসেছে পুরনো 512-byte UDP limit থেকে।

---

## 87. What happens when a DNS query fails, and how is it handled?

![DNS query failure resolution flow](./dns_query_failure_flow.svg)

### DNS Query Fail হলে কী হয়?

DNS query বিভিন্ন কারণে fail করতে পারে। প্রতিটি ব্যর্থতার নিজস্ব কারণ এবং সমাধান আছে।

#### ব্যর্থতার ধাপগুলো বিস্তারিত

#### 1. Timeout — সময়সীমা শেষ

Resolver নির্দিষ্ট সময়ের মধ্যে উত্তর না পেলে **Timeout** হয়। সাধারণত 2–5 সেকেন্ড অপেক্ষা করে।

```text
Recursive resolver path:
Resolver → Root Server (কোনো সাড়া নেই)
         → 2 সেকেন্ড পর আবার চেষ্টা (ওই zone-এর অন্য NS server-এ)
         → আবার নেই → পরের ধাপ
```

#### 2. Retry — পুনরায় চেষ্টা

দুই জায়গায় retry আলাদা:
- **Stub resolver (OS/client) path:** Timeout হলে stub **একই resolver-এ 2–3 বার** পুনরায় চেষ্টা করে। তারপরও ব্যর্থ হলে configured **Fallback Resolver**-এ যায় (নিচের table)।
- **Recursive resolver path:** Root/TLD/authoritative সাড়া না দিলে recursive resolver ওই zone-এর **অন্য NS server**-এ retry করে; সব ব্যর্থ হলে serve-stale (enabled থাকলে, নিচে) বা SERVFAIL।

| ধাপ | কী হয় |
| --- | --- |
| 1ম চেষ্টা | Primary Resolver |
| 2য় চেষ্টা | একই Resolver, retry |
| 3য় চেষ্টা | Fallback Resolver (যেমন `8.8.8.8`) |

#### 3. Cache — প্রথম ধাপ, আর serve-stale শেষ ভরসা

বাস্তবে cache কোনো query পাঠানোর **আগেই** check হয়। Recursive resolver প্রথমে TTL-valid cached answer ব্যবহার করতে পারে—এটি normal cache hit, stale নয়। TTL শেষ হলে সাধারণত answer expire হয়; কেবল resolver-এর **serve-stale** (RFC 8767) policy enabled থাকলে, সব authoritative server unreachable হলে শেষ উপায় হিসেবে সীমিত সময়ের জন্য (সাধারণত 30 s TTL দিয়ে) expired answer দেওয়া হতে পারে।

#### 4. Error Response — চূড়ান্ত ব্যর্থতা

Cache-ও না থাকলে সবচেয়ে সাধারণ দুটি Error:

**`NXDOMAIN` — Non-Existent Domain**  
ডোমেইনটি DNS-এ নিবন্ধিত নেই। টাইপো বা মুছে ফেলা ডোমেইনের ক্ষেত্রে হয়।
```text
"www.examplee.com" → NXDOMAIN
```

**`SERVFAIL` — Server Failure**  
Resolver উত্তর বের করতে পারেনি: Authoritative সার্ভার সাড়া দিচ্ছে না, lame delegation (NS ভুল server-এ point করছে), অথবা **DNSSEC validation fail**।
```text
"example.com" → SERVFAIL (সার্ভার ডাউন)
```

#### 5. অন্যান্য সাধারণ DNS Error

| Error | কারণ | সমাধান |
| --- | --- | --- |
| `REFUSED` | সার্ভার query প্রত্যাখ্যান করেছে | অন্য DNS ব্যবহার |
| `FORMERR` | Query-র গঠন ভুল | ক্লায়েন্ট বাগ |
| `NOTIMP` | সার্ভার এই opcode (query-র ধরন) support করে না; অজানা record type (QTYPE) হলে NOTIMP নয়, NOERROR/NODATA আসে | DNS আপগ্রেড |

> `TIMEOUT` কোনো DNS RCODE নয়: উত্তরই আসেনি, তাই কোনো code-ও নেই। এটি client-side condition (নেটওয়ার্ক বিচ্ছিন্ন, firewall UDP 53 block করছে); সমাধান সংযোগ পরীক্ষা।

#### RCODE number এক নজরে

| RCODE | Name | অর্থ |
| --- | --- | --- |
| 0 | NOERROR | সফল। Answer খালি হলে তাকে **NODATA** বলে: name আছে, কিন্তু চাওয়া type-এর record নেই |
| 1 | FORMERR | Query-র format ভুল |
| 2 | SERVFAIL | Server উত্তর বের করতে পারেনি |
| 3 | NXDOMAIN | Name-টি একেবারেই নেই |
| 4 | NOTIMP | এই opcode support করে না (অজানা QTYPE-এ NOERROR/NODATA) |
| 5 | REFUSED | Policy কারণে উত্তর দেবে না |

**Exam trap:** NXDOMAIN = name **নেই**; NODATA = name আছে কিন্তু ওই type নেই (RCODE 0); SERVFAIL = server উত্তর বের করতে পারেনি। NXDOMAIN-ও cache হয় (negative caching)।

#### ব্যবহারিক সমাধান

যদি DNS ব্যর্থ হয়, নিচের পদ্ধতিতে ঠিক করা যায়:

**DNS ফ্লাশ করুন** — পুরনো Cache মুছে নতুন করে শুরু:
```bash
# Windows
ipconfig /flushdns

# macOS
sudo dscacheutil -flushcache; sudo killall -HUP mDNSResponder

# Linux (systemd-resolved; পুরনো command: systemd-resolve --flush-caches)
resolvectl flush-caches
```

**বিকল্প DNS ব্যবহার করুন:**
```text
Google DNS  → 8.8.8.8 / 8.8.4.4
Cloudflare  → 1.1.1.1 / 1.0.0.1
```

> 💡 **মূল কথা:** DNS ব্যর্থতা মানে ইন্টারনেট বন্ধ নয় — শুধু নাম-থেকে-IP রূপান্তরে সমস্যা। Valid Cache → Retry → Fallback → (Serve-stale, enabled থাকলে) → Error — এই ধাপেই সব সমাধান হয় বা ব্যর্থ হয়।

#### How do applications handle DNS failures gracefully?

- **🔁 Retry Logic:** ব্যাকএন্ড অ্যাপ্লিকেশনগুলো অনেক সময় কোনো থার্ড-পার্টি এপিআই (API) কল করার সময় DNS ফেইলিউর হলে একটি নির্দিষ্ট সময় পর পুনরায় বা এক্সপোনেনশিয়াল ব্যাকঅফ (Exponential Backoff) এর মাধ্যমে আবার রিকোয়েস্ট করার চেষ্টা করে।
- **🔀 Secondary endpoint:** Critical system আলাদা hostname/provider-এর tested secondary endpoint রাখতে পারে। সাধারণ HTTPS service-এর IP hardcode করা ঝুঁকিপূর্ণ—IP বদলাতে পারে এবং virtual hosting/TLS certificate validation ভেঙে যেতে পারে।
- **⚖️ Multiple Resolvers:** সার্ভার লেভেলে প্রাইমারি এবং সেকেন্ডারি DNS কনফিগার (যেমন `8.8.8.8` এবং `1.1.1.1`) করা থাকে যাতে একটি রিসলভার কাজ না করলে অন্যটি কাজ করে।

**Exam trap:** NXDOMAIN-এ retry অর্থহীন (name নেই); retry বা fallback কার্যকর **timeout ও SERVFAIL**-এর ক্ষেত্রে।

#### What is DNS failover and how is it configured?

**DNS Failover** হলো এমন একটি মেকানিজম, যেখানে যদি আপনার মূল বা প্রাইমারি সার্ভার কোনো কারণে ডাউন হয়ে যায়, তবে DNS স্বয়ংক্রিয়ভাবে ট্রাফিককে বিকল্প বা সেকেন্ডারি সার্ভারে পাঠিয়ে দেয়।

- **কনফিগারেশন:** এই সার্ভিসের জন্য থার্ড পার্টি DNS প্রোভাইডার (যেমন Route 53, Cloudflare) সার্ভারগুলোর হেলথ চেক (Health Check) করে। যদি প্রাইমারি সার্ভার ডেড বা আনরেসপন্সিভ হয়, তখন প্রোভাইডার অটোমেটিক তাদের A রেকর্ড পরিবর্তন করে ব্যাকআপ সার্ভারের আইপি বসিয়ে দেয়।

**Exam trap:** DNS failover instant নয়: failover time ≈ health-check detection time + record-এর **TTL** (তাই failover record-এ low TTL, যেমন 30–60 s রাখা হয়)।

---

## 88. What is DNS security, and how do attacks like DNS spoofing work?

```mermaid
sequenceDiagram
    participant C as Client
    participant R as Recursive resolver
    participant A as Attacker
    participant N as Authoritative DNS
    C->>R: Query bank.example
    A-->>R: Forged answer
    N-->>R: Legitimate signed answer
    Note over R: DNSSEC validation rejects forged data
    R-->>C: Validated answer or SERVFAIL
```

DNS তৈরি করার সময় সিকিউরিটি নিয়ে তেমন মাথা ঘামানো হয়নি, এর ডেটাগুলো সাধারণত প্লেইন টেক্সট বা ওপেন ফর্মে আদান-প্রদান হয়। এই দুর্বলতার সুযোগে দুষ্কৃতিকারীরা বিভিন্ন আক্রমণ করে।

- **🏴‍☠️ DNS Spoofing (বা Cache Poisoning):** এই আক্রমণে হ্যাকার কোনোভাবে একটি রিসলভার এর ক্যাশে ভুয়া বা ফেক আইপি (Fake IP) ঢুকিয়ে দেয়। এর ফলে ইউজার যখন বৈধ ডোমেইনে (যেমন `bank.com`) ভিজিট করতে চায়, রিসলভার ক্যাশ থেকে হ্যাকারের বসানো ভুয়া আইপি দেয় এবং ইউজার ওই ফেক ওয়েবসাইটে গিয়ে পাসওয়ার্ড দিয়ে দিলে হ্যাকার তা পেয়ে যায়।

### How is DNS cache poisoning mitigated?

Classic DNS-এ উত্তর মেলানো হতো শুধু 16-bit **transaction ID** দিয়ে; attacker আসল উত্তরের আগে সঠিক ID-সহ নকল উত্তর পাঠাতে পারলে তা cache হয়ে যেত। **Kaminsky attack (2008)** অসংখ্য random non-existent subdomain query করিয়ে বারবার race জেতার চেষ্টা করে এবং জিতলে fake NS delegation ঢুকিয়ে পুরো domain hijack করে।

- **Random transaction ID + source port randomization:** guess করার space প্রায় 16 bit থেকে প্রায় 32 bit-এ বাড়ে (Kaminsky-র পর সব resolver-এ বাধ্যতামূলক)।
- **0x20 encoding:** query name-এর letter-এর case random করা (`wWw.ExAmPle.cOm`); উত্তরে একই case না এলে reject।
- **Bailiwick checking:** query-র zone-এর বাইরের record উত্তরে এলে গ্রহণ না করা।
- **DNSSEC validation:** একমাত্র cryptographic সমাধান।
- Open resolver বন্ধ রাখা ও resolver software update রাখা।

**Exam trap:** Cache poisoning-এ attacker **resolver-এর cache** দূষিত করে, user-এর device নয়। Kaminsky attack-এর প্রধান প্রতিকার **source port randomization**; পূর্ণ সমাধান DNSSEC।

### What is DNSSEC and how does it protect DNS records?
**DNSSEC (Domain Name System Security Extensions)** হলো একটি সিকিউরিটি প্রোটোকল যা DNS রেকর্ডগুলোর অথেন্টিসিটি বা অরিজিনালিটি নিশ্চিত করে।

- এটি ক্রিপ্টোগ্রাফিক ডিজিটাল সিগনেচার (Digital Signature) ব্যবহার করে।
- যখন রিসলভার কোনো আইপি উত্তর হিসেবে পায়, তখন সে ওই সিগনেচার চেক করে নিশ্চিত হয় যে উত্তরটি সঠিক অথরিটেটিভ সার্ভার থেকে এসেছে নাকি মাঝপথে কোনো হ্যাকার তা পরিবর্তন করে দিয়েছে। এতে DNS Spoofing থেকে রক্ষা পাওয়া যায়।
- **Records:** **DNSKEY** (zone-এর public key; ZSK ও KSK), **RRSIG** (record set-এর signature), **DS** (parent zone-এ child-এর key-এর hash), **NSEC/NSEC3** (নাম না থাকার signed প্রমাণ)।
- **Chain of trust:** root KSK (trust anchor, resolver-এ built-in) → root-এ `.com`-এর DS → `.com`-এ `example.com`-এর DS → `example.com`-এর DNSKEY → RRSIG → record। Validation সফল হলে resolver **AD** flag দেয়, ব্যর্থ হলে **SERVFAIL**।
- **DNSSEC encryption করে না:** query ও response plain text-ই থাকে। Privacy-র জন্য **DoT** (TCP 853) বা **DoH** (443) লাগে, যা stub ↔ resolver path encrypt করে কিন্তু data-র authenticity প্রমাণ করে না।

**Exam trap:** DNSSEC দেয় **authenticity + integrity**, confidentiality দেয় না; DDoS থেকেও রক্ষা করে না। DS record থাকে **parent** zone-এ।

### What is a DNS amplification attack and how is it mitigated?
এটি এক ধরণের মারাত্মক DDoS (Distributed Denial of Service) আক্রমণ।

- হ্যাকার ইন্টারনেট জুড়ে থাকা ওপেন রিসলভারগুলোর কাছে টার্গেট সার্ভারের (যেমন ভিকটিমের আইপি) নামে একটি ভুয়া বা স্পুফড (Spoofed) রিকোয়েস্ট পাঠায়।
- রিকোয়েস্টটি থাকে মাত্র 60-70 বাইটের, কিন্তু এর উত্তরে রিসলভারগুলো পুরো DNS রেকর্ড (3000-4000 বাইট বা এর চেয়ে বড়) ভিকটিমের কম্পিউটারে পাঠায়।
- এভাবে অল্প ব্যান্ডউইথ ব্যবহার করে হ্যাকার ভিকটিমের ওপর বিশাল পরিমাণের ডেটা অ্যামপ্লিফাই করে বা আছড়ে ফেলে, ফলে সার্ভার বসে যায়।
- **প্রতিকার:** ওপেন রিসলভার বন্ধ করা বা কনফিগারেশন চেঞ্জ করা, রেট লিমিটিং (authoritative server-এ Response Rate Limiting, RRL) এবং অ্যান্টি ডিডস সার্ভিস (যেমন Cloudflare) ব্যবহার করা। ISP-দের **BCP 38 (ingress filtering)** মানা, যাতে spoofed source IP-র packet network থেকে বেরোতে না পারে।

```text
Amplification factor = response size / request size
Example: 3000-byte response / 60-byte request = 50x
Attacker sends 1 Gbps of queries → victim receives ≈ 50 Gbps
```

**Exam trap:** Attacker-এর packet যায় **open resolver (reflector)**-এর কাছে, victim-এর IP থাকে **spoofed source**-এ। এটি সম্ভব কারণ UDP-তে handshake নেই।

---

## 89. How do backend developers configure DNS for load balancing or failover?

```mermaid
flowchart TD
    User[DNS query] --> Policy{Routing policy}
    Policy -->|healthy and nearest| A[Region A]
    Policy -->|weighted rollout| B[Region B]
    Health[Health checks] --> Policy
    A -. unhealthy .-> Fail[Remove endpoint after detection]
    Fail --> B
    Cache[Client and resolver TTL cache] -. delays full failover .-> User
```

ব্যাকএন্ড ডেভেলপার বা ডেভপস ইঞ্জিনিয়াররা ক্লায়েন্টদের রিকোয়েস্টগুলো একাধিক সার্ভারে ভাগ করে দেওয়ার জন্য DNS কনফিগার করেন, যেন কোনো একটি সার্ভারে ওভারলোড না পড়ে।

### What is DNS-based global server load balancing (GSLB)?
**GSLB** হলো বিশ্বব্যাপী ছড়িয়ে থাকা সার্ভারগুলোর মধ্যে ট্রাফিক শেয়ারিং করার অত্যাধুনিক একটি পদ্ধতি।

- যখন বিশ্বের বিভিন্ন প্রান্ত থেকে ইউজাররা রিকোয়েস্ট করে, তখন GSLB ইউজারের লোকেশন, সার্ভারের স্বাস্থ্য, এবং সার্ভারের লোড ক্যালকুলেট করে ঠিক করে যে কোন ইউজারের রিকোয়েস্ট কোন সার্ভারের আইপিতে পাঠানো হবে।
- এর মাধ্যমে ল্যাটেন্সি কমে এবং একটি region down হলে অন্য region-এ failover করা সহজ হয়।

**Exam trap:** GSLB user-এর location অনুমান করে সাধারণত **resolver-এর IP** থেকে (EDNS Client Subnet থাকলে user-এর subnet থেকে); তাই দূরের public resolver ব্যবহার করলে ভুল region আসতে পারে।

### How does round-robin DNS work and what are its limitations?
**Round-Robin DNS** হলো একাধিক সার্ভারের আইপিকে একটি ডোমেইনের জন্য লিস্ট করা।

- যখন ইউজাররা রিকোয়েস্ট করে, DNS পর্যায়ক্রমে লিস্ট থেকে একটি করে আইপি দেয়। প্রথম জনের কাছে IP-1, দ্বিতীয় জনের কাছে IP-2, তৃতীয় জনকে IP-3 এভাবে।
- **সীমাবদ্ধতা:** এটি সার্ভারের হেলথ বা স্বাস্থ্যের খবর রাখতে পারে না। যদি IP-2 এর সার্ভার ক্র্যাশ করে, তবুও সে অনেক ইউজারকে IP-2 দিতে থাকবে এবং সেই ইউজাররা সাইটে ঢুকতে পারবে না। এছাড়াও এটি জানতে পারে না কোন সার্ভারের ওপর লোড বা চাপ বেশি। আর বড় ISP resolver একটি IP cache করলে তার সব user একই সার্ভারে যায় (caching skew)।

**Exam trap:** Round-robin DNS **coarse-grained**: per-request নয়, health ও load জানে না। Fine-grained balancing-এর জন্য load balancer লাগে।

### What is GeoDNS and when would you use it?
**GeoDNS (Geolocation-based DNS)** হলো ইউজারের ভৌগোলিক অবস্থানের ভিত্তিতে সবচেয়ে কাছের বা ভালো সার্ভারের আইপি অ্যাড্রেস প্রদান করা।

- **ব্যবহার:** ধরুন আপনার একটি ওয়েবসাইট আছে যার ইউজার এশিয়া এবং ইউরোপ দুই জায়গাতেই আছে। আপনার দুটি সার্ভার আছে—একটি সিঙ্গাপুরে, অন্যটি জার্মানিতে।
- GeoDNS ব্যবহার করলে, এশিয়া থেকে কেউ রিকোয়েস্ট করলে সে সিঙ্গাপুর সার্ভারের আইপি পাবে, আর ইউরোপ থেকে করলে জার্মানি সার্ভারের আইপি পাবে। এটি পেজ লোডিং স্পিড অনেক বাড়িয়ে দেয় এবং data residency/legal compliance (যেমন EU user-এর data EU-তে রাখা) মানতে ও লেটেন্সি কমাতে ব্যবহৃত হয়।

**Exam trap:** GeoDNS IP-geolocation database ব্যবহার করে, যা 100% নির্ভুল নয়; VPN বা দূরের resolver ব্যবহারে user ভুল region পেতে পারেন।

---

### What happens if a TLD server goes down?

DNS সার্ভারগুলো সব সময় ক্লাস্টার বা একাধিক সার্ভারের সেটআপে কাজ করে। কোনো একটি TLD সার্ভার (যেমন `.com`-এর একটি সার্ভার) ডাউন হয়ে গেলে, অন্যান্য বিকল্প TLD সার্ভারগুলো সেই রিকোয়েস্ট হ্যান্ডেল করে। তাছাড়া বিশ্বব্যাপী এর রেপ্লিকা ও Anycast রাউটিং থাকায় এমনটা বাস্তবে খুব একটা প্রভাব ফেলে না। TLD-এর NS record-এর TTL লম্বা (সাধারণত 2 দিন) হওয়ায় resolver-এর cache-এও থাকে।

**Exam trap:** DNS-এর resilience-এর মূল তিনটি কারণ: **anycast, multiple NS (redundancy) ও caching**। বাস্তবে বেশি ঝুঁকি একটি domain-এর single DNS provider down হওয়া (যেমন 2016-এর Dyn DDoS), root নয়।
