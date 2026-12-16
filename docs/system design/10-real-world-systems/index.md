---
sidebar_position: 1
title: 'Real-world System Design Problems'
---

## 61. How would you design a URL shortener (like bit.ly)?

একটা URL shortener-এর মূল কাজ হলো একটা লম্বা URL নিয়ে সেটার জন্য একটা ছোট, unique code তৈরি করা, এবং পরে সেই code দিয়ে request এলে original URL-এ **redirect** করে দেওয়া। High-level architecture:

```mermaid
graph LR
    Client -->|POST long_url| API[Shortener API]
    API --> DB[(Key-Value Store: shortcode -> long_url)]
    Client2[Client] -->|GET /abc123| LB[Load Balancer]
    LB --> Cache[(Cache: Redis)]
    Cache -->|hit| Redirect[302 Redirect]
    Cache -->|miss| DB2[(Database)]
    DB2 --> Redirect
```

মূল component: **Write path** (short code generate করা এবং mapping store করা) এবং **Read path** (short code দিয়ে redirect করা, যেটা অনেক বেশি frequent)।

### Requirements and back-of-envelope estimation

- **Functional**: long URL থেকে short code তৈরি, short code → original URL-এ redirect, optional custom alias ও expiry, click analytics।
- **Non-functional**: redirect latency খুব কম (< 50ms), high availability (redirect কখনো বন্ধ হওয়া যাবে না), short code অনুমানযোগ্য (guessable) না হওয়া, read-heavy (100:1)।

```text
Writes : 100M new URLs/day / 86,400 s     ≈ 1.16K writes/s   (peak x2 ≈ 2.3K/s)
Reads  : 100:1 read:write                 ≈ 116K redirects/s (peak x2 ≈ 231K/s)
Storage: 100M x 500 B x 365               ≈ 18.25 TB/year
5 years: 100M x 365 x 5                   ≈ 182.5B URLs  -> 62^7 ≈ 3.52T codes, so 7 chars is enough
Read bandwidth: 116K/s x 500 B            ≈ 58 MB/s
```

**Exam trap:** 62^6 ≈ 56.8B — 5 বছরের 182.5B URL-এর জন্য 6 character যথেষ্ট না, 7 character লাগে।

### How do you generate a unique short code?

সাধারণত দুইটা approach ব্যবহার করা হয়:

1. **Base62 encoding of an auto-incrementing ID** — একটা centralized/distributed counter (যেমন database sequence, বা Zookeeper/Redis `INCR`) থেকে একটা unique numeric ID নেওয়া হয়, তারপর সেটাকে Base62 (`a-z, A-Z, 0-9`) এ encode করা হয় যাতে code ছোট হয়। তবে sequential ID সরাসরি encode করলে code অনুমানযোগ্য (guessable) হয় — non-guessable requirement মানতে encode করার আগে ID-কে একটা secret key দিয়ে shuffle/encrypt করা হয় (যেমন format-preserving encryption), অথবা random code ব্যবহার করা হয়।

```javascript
const ALPHABET = 'abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789';

function encodeBase62(num) {
  if (num === 0) return ALPHABET[0];
  let result = '';
  while (num > 0) {
    result = ALPHABET[num % 62] + result;
    num = Math.floor(num / 62);
  }
  return result;
}

// counter থেকে পাওয়া unique ID (যেমন Redis INCR থেকে) ব্যবহার করে code বানানো
const shortCode = encodeBase62(await redisClient.incr('url_id_counter')); // e.g. "b7F3k"
```

2. **Hash-based approach** — long URL-এর উপর MD5/SHA256 hash করে, hash-এর bits-কে Base62-এ encode করে প্রথম 6-7 character নেওয়া (hex-এর প্রথম 7 character নিলে মাত্র 16^7 ≈ 268M code সম্ভব, Base62-এ 62^7 ≈ 3.52 trillion)। সমস্যা হলো এতে **collision** হতে পারে, তাই collision handling দরকার হয়।

Distributed system-এ counter নিয়ে **contention** এড়াতে **range-based ID allocation** ব্যবহার করা হয় — প্রতিটা server-কে একটা নির্দিষ্ট range (যেমন 1-1000, 1001-2000) আগে থেকে বরাদ্দ করে দেওয়া হয়, ফলে প্রতিটা request-এ central counter-এ যেতে হয় না।

### How do you handle collisions in short code generation?

- **Counter-based approach** ব্যবহার করলে collision তাত্ত্বিকভাবে হয় না, কারণ প্রতিটা ID unique।
- **Hash-based approach** ব্যবহার করলে: hash generate করার পর database-এ check করা হয় সেই code আগে থেকে আছে কিনা। থাকলে, একটা **salt/suffix** যোগ করে আবার hash করা হয় (retry loop), অথবা hash-এর length বাড়ানো হয়।

```javascript
async function generateUniqueCode(longUrl, db) {
  let attempt = 0;
  while (attempt < 5) {
    // take 48 bits of the hash, reduce mod 62^7 and Base62-encode (not raw hex);
    // truncating a longer Base62 string would bias the leading character
    const hashHex = md5(longUrl + attempt);
    const code = encodeBase62(parseInt(hashHex.substring(0, 12), 16) % 62 ** 7).padStart(7, ALPHABET[0]);
    // insert with a UNIQUE constraint instead of check-then-insert (avoids race)
    const inserted = await db.insertIfAbsent(code, longUrl);
    if (inserted) return code;
    attempt++;
  }
  throw new Error('Could not generate unique code after retries');
}
```

- আরেকটা কৌশল হলো **Bloom filter** ব্যবহার করে দ্রুত (probabilistically) check করা কোনো code আগে ব্যবহার হয়েছে কিনা, যাতে প্রতিটা check-এ database hit করতে না হয়।

### How do you scale reads since redirects are very frequent?

URL shortener-এ **read-to-write ratio** সাধারণত অনেক বেশি (100:1 বা তার বেশি) — কারণ একটা link একবার তৈরি হয়ে বহুবার click হয়। তাই read path optimize করাটাই মূল চ্যালেঞ্জ:

- **Caching (Redis/Memcached)** — জনপ্রিয় short code গুলোর mapping cache-এ রাখা, যাতে বেশিরভাগ redirect request database পর্যন্ত না গিয়েই serve হয়ে যায়।
- **CDN/Edge caching** — geographically distributed edge location-এ redirect mapping cache করা, যাতে user-এর কাছাকাছি থেকে দ্রুত response দেওয়া যায়।
- **Read replicas** — database-এর একাধিক read replica রেখে read load distribute করা (write শুধু primary-তে যায়)।
- **Database sharding** — short code-এর hash অনুযায়ী data বিভিন্ন shard-এ ভাগ করে দেওয়া, যাতে single database bottleneck না হয়।
- **HTTP 301 vs 302** — 301 (permanent redirect) browser cache করে ফেলে, ফলে পরবর্তীতে server-এ request-ই আসে না; কিন্তু এতে click analytics/tracking নষ্ট হয়ে যেতে পারে, তাই বেশিরভাগ shortener **302** ব্যবহার করে analytics ধরে রাখতে।

### How do you handle custom aliases?

User যদি নিজের পছন্দমতো alias (যেমন `bit.ly/my-brand`) দিতে চায়:

- Auto-generated code-এর বদলে, user-প্রদত্ত string-টাকেই key হিসেবে ব্যবহার করা হয়।
- Database-এ (unique constraint সহ) সেই key already exists কিনা check করা হয় — থাকলে user-কে error দেখানো হয় (409 Conflict) এবং বিকল্প suggest করা হয়।
- **Reserved word/profanity filtering** এবং length limit (যেমন সর্বোচ্চ 20 character) validate করা হয়।
- যেহেতু custom alias গুলো auto-generated code-এর মতো uniformly distributed নয় (মানুষ common word ব্যবহার করে), তাই এগুলোর জন্য আলাদা namespace/collision handling logic রাখা ভালো।

---

## 62. How would you design a rate limiter?

**Rate limiter** একটা component যেটা নির্দিষ্ট সময়ের মধ্যে একজন client/user কতগুলো request পাঠাতে পারবে তা সীমাবদ্ধ করে, যাতে abuse, DDoS, বা resource overload প্রতিরোধ করা যায়।

```mermaid
graph LR
    Client -->|Request| RL[Rate Limiter Middleware]
    RL -->|Check counter in Redis| Store[(Redis)]
    RL -->|Allowed| Backend[Backend Service]
    RL -->|Denied - 429 Too Many Requests| Client
```

### Requirements and back-of-envelope estimation

- **Functional**: user/IP/API key অনুযায়ী rule (যেমন 100 req/min) enforce করা, limit পার হলে 429 + `Retry-After`, একাধিক rule (per second + per day)।
- **Non-functional**: প্রতি request-এ অতিরিক্ত latency খুব কম (< 1–2 ms), সব server জুড়ে consistent limit, rate limiter নিজে down হলে কী হবে (fail-open বনাম fail-closed) আগে থেকে ঠিক করা।

```text
Tracked keys : 100M users x ~100 B (key + counter + TTL overhead)  ≈ 10 GB in Redis
Traffic      : 1M API requests/s at peak -> 1M Redis ops/s
Redis shards : ~100K ops/s per node -> 1M / 100K ≈ 10 shards (+ replicas)
```

**Exam trap:** Rate limiter-কে সাধারণত API gateway/middleware-এ বসানো হয়; Redis down হলে বেশিরভাগ public API **fail-open** করে (request যেতে দেয়), কিন্তু login/OTP-এর মতো security endpoint **fail-closed** রাখা নিরাপদ।

### Which algorithm would you use?

কয়েকটা জনপ্রিয় algorithm:

1. **Fixed Window Counter** — একটা fixed time window (যেমন প্রতি মিনিট)-এর মধ্যে request count রাখা হয়, limit পার হলে block করা হয়। সহজ কিন্তু window-এর সীমানায় (boundary) burst traffic এর সমস্যা হয় (যেমন window শেষের 1 সেকেন্ড এবং পরের window-এর শুরুর 1 সেকেন্ড মিলিয়ে দ্বিগুণ traffic যেতে পারে)।

2. **Sliding Window Log** — প্রতিটা request-এর timestamp log রাখা হয়, এবং একটা rolling window-এর মধ্যে কতগুলো request আছে সেটা count করা হয়। Accurate, কিন্তু memory খরচ বেশি (প্রতিটা request store করতে হয়)।

3. **Sliding Window Counter** — Fixed window এর সরলতা এবং sliding window-এর accuracy-এর মধ্যে একটা balance — আগের এবং বর্তমান window-এর counter দিয়ে weighted average হিসাব করা হয়।

4. **Token Bucket** — একটা bucket-এ নির্দিষ্ট হারে token যোগ হতে থাকে (যেমন প্রতি সেকেন্ডে 10টা), প্রতিটা request একটা token খরচ করে। Bucket খালি হলে request reject হয়। এটা **burst traffic** কিছুটা allow করে (bucket ভর্তি থাকলে)।

5. **Leaky Bucket** — request গুলো একটা queue-তে জমা হয় এবং fixed constant rate-এ process হয়, queue ভর্তি হলে নতুন request drop হয়। এটা output rate কে perfectly smooth রাখে।

```javascript
// Token Bucket algorithm - সাধারণত সবচেয়ে জনপ্রিয় কারণ burst handle করে এবং implement করা সহজ
class TokenBucket {
  constructor(capacity, refillRatePerSec) {
    this.capacity = capacity;
    this.tokens = capacity;
    this.refillRate = refillRatePerSec;
    this.lastRefill = Date.now();
  }

  allowRequest() {
    this.refill();
    if (this.tokens >= 1) {
      this.tokens -= 1;
      return true;
    }
    return false;
  }

  refill() {
    const now = Date.now();
    const elapsedSec = (now - this.lastRefill) / 1000;
    this.tokens = Math.min(this.capacity, this.tokens + elapsedSec * this.refillRate);
    this.lastRefill = now;
  }
}
```

সাধারণত production system-এ **Token Bucket** বা **Sliding Window Counter** সবচেয়ে বেশি ব্যবহার হয় — কারণ এগুলো accuracy এবং performance-এর মধ্যে ভালো balance দেয়।

### How do you make the rate limiter work across multiple servers?

একাধিক server (horizontally scaled) এ rate limiting করতে গেলে প্রতিটা server-এ আলাদা আলাদা in-memory counter রাখলে ভুল হবে (প্রতিটা server নিজের হিসেবে limit ধরবে, ফলে actual global limit N × server_count হয়ে যাবে)। সমাধান:

- **Centralized shared store (Redis)** — সব server একটা common Redis instance/cluster-এ counter রাখে, ফলে global consistent limit বজায় থাকে।
- **Atomic operations** — Redis-এর `INCR` + `EXPIRE` Lua script-এর ভেতরে দিয়ে atomic ভাবে check-and-increment করা হয়, যাতে race condition না হয়। (আলাদা দুইটা command হিসেবে `INCR` তারপর `EXPIRE` পাঠালে সেটা atomic না — মাঝখানে crash হলে key-এর TTL কখনো সেট হয় না; তাই নিচের Lua version-টাই সঠিক।)
- **Sticky sessions** ব্যবহার করে একই client-কে সবসময় একই server-এ route করা যায় (তখন local counter কাজ করবে), কিন্তু এটা load balancing flexibility কমিয়ে দেয়, তাই সাধারণত centralized store-ই বেশি reliable।

```javascript
// Redis Lua script দিয়ে atomic fixed-window rate limiting
const rateLimitScript = `
  local current = redis.call("INCR", KEYS[1])
  if current == 1 then
    redis.call("EXPIRE", KEYS[1], ARGV[1])
  end
  return current
`;

async function isAllowed(redisClient, userId, limit = 100, windowSec = 60) {
  const key = `rate_limit:${userId}`;
  const count = await redisClient.eval(rateLimitScript, 1, key, windowSec);
  return count <= limit;
}
```

### How do you store rate limit state (Redis, in-memory)?

| Storage | সুবিধা | অসুবিধা | কখন ব্যবহার |
|---|---|---|---|
| **In-memory (local)** | খুবই দ্রুত, network call লাগে না | Multi-server setup-এ consistent না, restart হলে state হারায় | Single instance, বা approximate limiting যথেষ্ট হলে |
| **Redis (centralized)** | সব server জুড়ে consistent, `TTL`/atomic op built-in, খুবই দ্রুত (in-memory DB) | একটা extra network hop, Redis নিজেই bottleneck/SPOF হতে পারে (তাই Redis Cluster/replica দরকার) | বেশিরভাগ production distributed rate limiter |
| **Database (SQL/NoSQL)** | Durable, persistent history রাখা যায় | Latency বেশি, high-throughput rate limiting-এর জন্য উপযুক্ত না | Audit/billing-related long-term tracking |

Best practice হলো **Redis-কে primary store** হিসেবে ব্যবহার করা (in-memory speed + centralized consistency উভয়ই দেয়), সাথে key-তে **TTL** সেট করে পুরনো window data automatically expire করানো, যাতে storage বাড়তে না থাকে।

---

## 63. How would you design a notification system?

Notification system একাধিক channel (push, email, SMS, in-app) দিয়ে user-কে message পাঠায়। এটা সাধারণত **event-driven, asynchronous, এবং queue-based** architecture দিয়ে তৈরি হয়।

```mermaid
graph LR
    Producer[Application Services] -->|Publish event| Queue[(Message Queue - Kafka/SQS)]
    Queue --> Worker[Notification Worker]
    Worker --> Pref[(User Preference Service)]
    Worker -->|Push| FCM[FCM/APNs]
    Worker -->|Email| SES[Email Provider]
    Worker -->|SMS| Twilio[SMS Provider]
    Worker --> Log[(Delivery Log DB)]
```

### Requirements and back-of-envelope estimation

- **Functional**: push/email/SMS/in-app notification, template, scheduling, user preference/opt-out, delivery status tracking।
- **Non-functional**: OTP-এর মতো critical notification সেকেন্ডের মধ্যে, marketing পরে গেলেও চলে; duplicate কম (at-least-once + dedupe); traffic spike সামলানো (campaign)।

```text
Volume : 1B notifications/day / 86,400 s  ≈ 11.6K/s  (peak x3 ≈ 34.7K/s)
Log    : 1B x 200 B x 365                 ≈ 73 TB/year (delivery log; old data -> cold storage)
```

**Exam trap:** Bottleneck সাধারণত নিজের system না, third-party provider-এর rate limit (FCM/APNs/SMS gateway) — তাই worker-এ per-provider rate limiting ও retry with backoff লাগে।

### How do you handle push notifications to millions of users?

- **Message Queue দিয়ে decouple করা** — notification generate করা service সরাসরি push না পাঠিয়ে একটা queue (Kafka, SQS, RabbitMQ)-তে event publish করে, এবং আলাদা **worker/consumer** pool সেগুলো process করে। এতে traffic spike হলেও producer block হয় না।
- **Horizontal scaling of workers** — worker সংখ্যা বাড়িয়ে parallel-ভাবে millions of notification process করা যায়।
- **Batching** — FCM/APNs-এর মতো push provider-এ একসাথে batch করে (যেমন 500টা device token একসাথে) পাঠিয়ে API call কমানো।
- **Topic/Fan-out based broadcasting** — যদি একই notification অনেক user-কে যায় (যেমন "breaking news"), তাহলে FCM-এর **topic subscription** ব্যবহার করে single publish দিয়ে সব subscriber-কে পাঠানো যায়, প্রতি user-এর জন্য আলাদা call না করে।
- **Priority queue** — critical notification (OTP) কে non-critical (marketing) থেকে আলাদা queue-তে রেখে priority দেওয়া।

### How do you ensure notifications are delivered exactly once?

সত্যিকারের **exactly-once delivery** distributed system-এ কার্যত অসম্ভব (Q48-এর two generals problem-এর কারণে), তাই বাস্তবে **at-least-once delivery + idempotency** দিয়ে effective exactly-once behavior তৈরি করা হয়:

- প্রতিটা notification-এর জন্য একটা **unique idempotency key/notification ID** তৈরি করা হয়।
- Worker কোনো notification পাঠানোর আগে একটা **deduplication store** (Redis সেট, TTL সহ) চেক করে দেখে সেই ID আগে process হয়েছে কিনা।
- Message queue-তে consumer-এর **at-least-once processing** হতে পারে (retry এর কারণে), কিন্তু deduplication check করলে user দুইবার একই push পাবে না।

```javascript
async function processNotification(notification, redisClient) {
  const dedupeKey = `notif_sent:${notification.id}`;
  // short-TTL PROCESSING claim: if this worker crashes, the claim expires and a retry can run
  const claimed = await redisClient.set(dedupeKey, 'PROCESSING', 'NX', 'EX', 60);
  if (!claimed) {
    return; // ইতিমধ্যে পাঠানো হয়েছে বা অন্য worker পাঠাচ্ছে, skip করা হচ্ছে
  }
  try {
    await sendPush(notification);
    await redisClient.set(dedupeKey, 'SENT', 'EX', 86400); // mark sent only after success
  } catch (err) {
    await redisClient.del(dedupeKey); // send failed: release claim so the retry is not skipped
    throw err;
  }
}
```

- **Delivery log/status tracking** — প্রতিটা notification-এর status (`QUEUED`, `SENT`, `FAILED`, `DELIVERED`) database-এ track করা হয়, যাতে retry logic জানে কোনটা আবার পাঠাতে হবে।

### How do you handle user preference settings (opt-out, channels)?

- একটা **User Preference Service/table** রাখা হয় যেখানে প্রতিটা user-এর জন্য প্রতিটা notification type (marketing, transactional, security alert) এবং channel (push/email/SMS)-এর জন্য opt-in/opt-out status store থাকে।
- Notification পাঠানোর আগে worker সবসময় এই preference check করে — যদি user সেই category/channel থেকে opt-out করে থাকে, তাহলে সেই notification skip করা হয় (transactional/security notification সাধারণত mandatory থাকে, opt-out করা যায় না)।
- **Do Not Disturb (DND) সময়** এবং **timezone-aware scheduling** মাথায় রাখা হয় — যেমন রাত 10টা থেকে সকাল 8টা পর্যন্ত non-urgent notification না পাঠানো।
- Preference change গুলো **cache** (Redis) করে রাখা হয় যাতে প্রতিটা notification-এর জন্য বারবার database hit করতে না হয়, কিন্তু update হলে cache invalidate করার mechanism থাকতে হয়।

---

## 64. How would you design a social media news feed (like Twitter or Facebook)?

News feed system-এর মূল কাজ হলো একজন user যাদের follow করে তাদের post গুলো collect করে, rank করে, এবং দ্রুত দেখানো। মূল challenge হলো **write (post করা)** এবং **read (feed দেখা)**-এর মধ্যে trade-off ঠিক করা।

### Requirements and back-of-envelope estimation

- **Functional**: post তৈরি, follow/unfollow, followed user-দের post নিয়ে feed দেখা (ranked), pagination।
- **Non-functional**: feed load খুব দ্রুত (< 200ms), high availability, eventual consistency চলবে (নতুন post কয়েক সেকেন্ড পরে দেখালেও সমস্যা নেই)।

```text
Feed reads : 300M DAU x 10 opens/day = 3B/day      ≈ 34.7K/s  (peak x2 ≈ 69K/s)
Posts      : 100M posts/day                         ≈ 1.16K/s
Fan-out    : 100M posts x 200 avg followers = 20B   ≈ 231K feed-cache writes/s
Storage    : 100M x 1 KB (text + metadata) x 365    ≈ 36.5 TB/year (media আলাদা, object storage-এ)
Feed cache : 300M users x 500 post IDs x 8 B        ≈ 1.2 TB (Redis cluster)
```

**Exam trap:** Post write মাত্র ~1.16K/s, কিন্তু fan-out-on-write-এ সেটা ~231K/s cache write হয়ে যায় — এই amplification-ই celebrity problem-এর মূল কারণ।

### What is the fan-out on write vs fan-out on read approach?

**Fan-out on Write (Push model):** কেউ post করলে সাথে সাথে তার সব follower-এর feed (precomputed list, সাধারণত Redis-এ) এ সেই post push করে দেওয়া হয়।

```mermaid
sequenceDiagram
    participant U as User posts
    participant Q as Queue/Worker
    participant F1 as Follower 1 Feed Cache
    participant F2 as Follower 2 Feed Cache
    participant F3 as Follower N Feed Cache
    U->>Q: New Post Event
    Q->>F1: Push post_id
    Q->>F2: Push post_id
    Q->>F3: Push post_id
```

- **সুবিধা:** Feed পড়ার সময় খুবই দ্রুত — শুধু precomputed feed cache থেকে read করলেই হয়।
- **অসুবিধা:** যাদের কোটি কোটি follower আছে (celebrity), তাদের একটা post করলেই কোটি কোটি write operation trigger হয় (**hot key/celebrity problem**)।

**Fan-out on Read (Pull model):** Feed request এলে তখনই সেই user যাদের follow করে তাদের সাম্প্রতিক posts গুলো query করে merge করে দেখানো হয়।

- **সুবিধা:** Post করার সময় কোনো heavy fan-out লাগে না, celebrity-দের জন্য ভালো।
- **অসুবিধা:** Feed পড়ার সময় অনেক follow-করা user-এর data merge করতে হয় বলে read latency বেশি হয়, বিশেষ করে যারা অনেক মানুষকে follow করে।

### How do you handle celebrity users with millions of followers in fan-out?

বাস্তব system (Twitter) সাধারণত **hybrid approach** ব্যবহার করে:

- **সাধারণ user-দের জন্য fan-out on write** — তাদের follower সংখ্যা কম, তাই push করা সস্তা এবং feed read দ্রুত হয়।
- **Celebrity/high-follower user-দের জন্য fan-out on read** — post করার সময় write skip করা হয়; পরিবর্তে, যখন কোনো follower feed load করে, সেই সময় celebrity-দের recent post গুলো আলাদাভাবে fetch করে normal feed-এর সাথে **merge** করা হয়।

```mermaid
graph TD
    Post[New Post] --> Check{Follower count > threshold?}
    Check -->|No| PushModel[Fan-out on Write: push to all follower feeds]
    Check -->|Yes - Celebrity| PullModel[Skip fan-out, store in celebrity post store]
    ReadFeed[User requests feed] --> Merge[Merge: precomputed feed + celebrity posts pulled at read time]
```

এই hybrid approach দিয়ে দুইদিকের সুবিধাই পাওয়া যায় — সাধারণ ব্যবহারকারীদের জন্য দ্রুত read, আর celebrity-দের জন্য write cost এড়ানো।

### How do you rank and filter a user's feed?

শুধু chronological order-এ দেখানোর বদলে modern feed-গুলো **ML-based ranking algorithm** ব্যবহার করে, যেখানে factor গুলো হলো:

- **Engagement prediction** — এই user এই post-এ like/comment/share করার সম্ভাবনা কতটুকু (machine learning model দিয়ে score করা)।
- **Recency** — নতুন post-কে বেশি priority।
- **Relationship strength** — যাদের সাথে user বেশি interact করে (close friend, family), তাদের post উপরে রাখা।
- **Content type diversity** — শুধু এক ধরনের content (সব video বা সব text) না দেখিয়ে diversify করা।
- **Negative signal filtering** — spam, already-seen, hidden/muted content বাদ দেওয়া।

Pipeline সাধারণত এরকম হয়: **Candidate generation** (recent posts থেকে কয়েকশ candidate বাছাই) → **Feature extraction** (user-post pair-এর জন্য feature বানানো) → **ML Ranking model** (score assign করা) → **Re-ranking/business rules** (diversity, ads insertion) → final feed।

---

## 65. How would you design a ride-sharing system (like Uber)?

মূল component গুলো: Rider app, Driver app, **Matching Service**, **Location Service**, **Pricing Service**, **Trip Service**।

```mermaid
graph TD
    Driver[Driver App] -->|Location update every few sec| LocationService[Location Service]
    Rider[Rider App] -->|Request ride| Matching[Matching Service]
    Matching --> LocationService
    LocationService -->|Nearby drivers| Matching
    Matching --> Pricing[Pricing Service - surge calc]
    Matching --> TripService[Trip Service]
    TripService --> Notify[Notify Driver + Rider]
```

### Requirements and back-of-envelope estimation

- **Functional**: rider ride request করে, কাছের driver match, real-time driver location ও ETA, fare/surge calculation, trip tracking, payment।
- **Non-functional**: matching কয়েক সেকেন্ডে, location update-এর বিশাল write load, high availability, একজন driver যেন একসাথে দুইটা ride না পায় (consistency)।

```text
Location writes : 1M active drivers, update every 4 s  = 250K writes/s
Ingest bandwidth: 250K/s x 100 B                       ≈ 25 MB/s
Location history: 250K x 100 B x 86,400                ≈ 2.16 TB/day (raw, cold storage)
Ride requests   : 10M rides/day                        ≈ 116/s (peak x3 ≈ 350/s)
```

**Exam trap:** এখানে bottleneck ride request (মাত্র ~116/s) না, বরং driver location update (~250K/s) — তাই in-memory geo index (Redis) লাগে, শুধু SQL দিয়ে হবে না। একটা Redis node ~100K ops/s সামলায় (Q62-এর হিসাব), তাই geo index-কে city/geohash region অনুযায়ী shard করতে হয় (250K / 100K → অন্তত 3টা shard, headroom সহ আরও বেশি)।

### How do you match drivers with riders efficiently?

- Rider request করলে system তার location-এর কাছাকাছি available driver-দের একটা candidate list বের করে (Geolocation query, নিচে বিস্তারিত)।
- **Matching algorithm** — সাধারণত এটা একটা optimization problem — শুধু nearest driver বেছে নেওয়া নয়, বরং overall system efficiency (যেমন ETA, driver utilization) বিবেচনা করে matching করা হয়। ছোট scale এ **greedy nearest-match** যথেষ্ট, কিন্তু বড় scale এ **batch matching** (একটা ছোট সময় window-এ সব pending request এবং available driver একসাথে নিয়ে optimal assignment করা, অনেকটা bipartite matching-এর মতো) বেশি efficient।
- Match হয়ে গেলে সেটা driver-কে push notification দিয়ে পাঠানো হয়, driver accept/reject করে। Reject/timeout হলে পরবর্তী nearest driver-কে try করা হয়।
- একই driver যেন একসাথে দুইটা ride না পায়, তার জন্য offer পাঠানোর আগে driver-এর state atomic ভাবে বদলানো হয় (compare-and-swap, যেমন `UPDATE drivers SET status='OFFERED', trip_id=? WHERE id=? AND status='AVAILABLE'`, অথবা TTL সহ Redis `SET driver_lock:<id> <trip> NX EX 15`) — শুধু যে request CAS-এ জেতে সে-ই driver পায়।

### How do you handle geolocation and proximity queries at scale?

- **Geohashing** — latitude/longitude-কে একটা string code-এ (geohash) রূপান্তর করা হয়, যেখানে কাছাকাছি অবস্থানের geohash-এর prefix একইরকম হয়। এতে "কাছাকাছি ড্রাইভার খোঁজা" একটা string prefix-matching এ পরিণত হয়, যা database index দিয়ে দ্রুত করা যায়। তবে **boundary problem** আছে: cell-এর সীমানার দুই পাশের দুইটা খুব কাছের point-এর geohash prefix সম্পূর্ণ আলাদা হতে পারে — তাই শুধু নিজের cell না, চারপাশের **8টা neighbouring cell** (মোট 9টা) query করতে হয়।
- **Quadtree** — এলাকাকে recursively চারটা ভাগে ভাগ করা হয়, ঘন এলাকায় (শহরের কেন্দ্র) ছোট cell, কম ঘন এলাকায় বড় cell — এতে density অনুযায়ী balanced query performance পাওয়া যায়।
- **Redis Geospatial index (GEOADD/GEOSEARCH)** — driver location সরাসরি Redis-এ রাখা হয়, এবং `GEOSEARCH` command (Redis 6.2+; পুরনো `GEORADIUS` deprecated) দিয়ে সরাসরি "এই point থেকে X কিমি-এর মধ্যে কারা আছে" query করা যায় — এটা খুবই দ্রুত, কারণ পুরোটাই in-memory।
- Driver-দের location প্রতি 2-4 সেকেন্ডে update হয় বলে, এই write load handle করতে হয় হাই-থ্রুপুট, low-latency store (Redis/in-memory geo index) দরকার হয়, প্রথাগত SQL geo-query যথেষ্ট দ্রুত হয় না এই scale-এ। Write load একটা node-এ না রেখে city/geohash region অনুযায়ী একাধিক Redis shard-এ ভাগ করা হয় (প্রতিটা city-র key আলাদা shard-এ)।

### How do you handle surge pricing?

- City-কে geographic zone/grid-এ ভাগ করা হয় (যেমন geohash grid cell)।
- প্রতিটা zone-এ **real-time demand (ride request সংখ্যা)** এবং **supply (available driver সংখ্যা)** track করা হয়।
- Demand/supply ratio একটা threshold পার হলে, সেই zone-এর জন্য একটা **surge multiplier** (যেমন 1.5x, 2x) apply করা হয় — এটা price বাড়িয়ে চাহিদা কিছুটা কমায় এবং একইসাথে বেশি driver-কে সেই এলাকায় আসতে উৎসাহিত করে।
- Surge calculation সাধারণত একটা **streaming pipeline** (Kafka + real-time aggregation, যেমন Flink/Spark Streaming) দিয়ে প্রতি কয়েক সেকেন্ডে recompute করা হয়, যাতে দ্রুত পরিবর্তনশীল চাহিদার সাথে price adapt করতে পারে।
- Ride request করার মুহূর্তে যে price দেখানো হয়, সেটা **lock** করে রাখা হয় (কিছু সময়ের জন্য), যাতে matching সম্পন্ন হওয়ার আগে price আবার না বদলায়।

---

## 66. How would you design a distributed key-value store?

একটা distributed key-value store (DynamoDB, Cassandra-এর মতো) একটা simple `get(key)`/`put(key, value)` interface দেয়, কিন্তু ভেতরে data multiple node জুড়ে partition এবং replicate হয়ে থাকে, যাতে horizontal scalability এবং fault tolerance পাওয়া যায়।

### Requirements and back-of-envelope estimation

- **Functional**: `put(key, value)`, `get(key)`, `delete(key)`; value আকার ছোট (কয়েক KB পর্যন্ত)।
- **Non-functional**: horizontal scalability, high availability (node fail করলেও কাজ চলে), tunable consistency, low latency (p99 < 10ms)।

```text
Data     : 1B keys x 1 KB                       = 1 TB raw
With RF=3: 1 TB x 3                             = 3 TB total on disk
Traffic  : 100K reads/s + 20K writes/s          = 120K client ops/s
Replica  : RF=3, W=2/R=2 -> 20K x 3 + 100K x 2  = 260K replica ops/s (R=1 -> 160K)
Nodes    : ~10K ops/s per node -> 260K / 10K    = 26 nodes (R=1 -> ~16)
Storage  : 3 TB / (1 TB per node x 60% fill)    = 5 nodes
```

**Exam trap:** Node সংখ্যা ঠিক করতে storage আর throughput দুটো আলাদাভাবে হিসাব করে **বড়টা** নিতে হয় — এখানে storage-এ 5টা node (60% fill ধরে) যথেষ্ট, কিন্তু throughput-এর জন্য 26টা লাগে (replication-এ প্রতিটা write 3টা replica-তে যায়, quorum read 2টা replica পড়ে — তাই client ops না, replica ops দিয়ে ভাগ করতে হয়)।

### How does consistent hashing distribute keys across nodes?

সাধারণ hashing (`hash(key) % N`) ব্যবহার করলে node সংখ্যা (N) বদলালে (add/remove) প্রায় সব key নতুন node-এ পুনরায় বিন্যাস (re-distribute) করতে হয় — এটা খুবই ব্যয়বহুল। **Consistent Hashing** এই সমস্যা সমাধান করে:

```mermaid
graph TD
    subgraph "Hash Ring (0 to 2^32-1)"
    N1((Node A))
    N2((Node B))
    N3((Node C))
    K1[Key 1]
    K2[Key 2]
    K3[Key 3]
    end
    K1 -.clockwise nearest.-> N1
    K2 -.clockwise nearest.-> N2
    K3 -.clockwise nearest.-> N3
```

- সব node এবং সব key-কে একটা **hash ring** (0 থেকে 2³²-1 পর্যন্ত একটা circular space)-এ map করা হয়।
- প্রতিটা key তার position থেকে **clockwise দিকে সবচেয়ে কাছের node**-এ assign হয়।
- নতুন node যোগ হলে, শুধু তার **immediate neighbor-এর কিছু key** পুনরায় বিন্যাস হয় — বাকি সব key অপরিবর্তিত থাকে। এতে rebalancing খরচ অনেক কমে যায় (গড়ে K/N key move হয়, K = মোট key, N = node সংখ্যা)।
- **Virtual nodes (vnodes)** — প্রতিটা physical node-কে ring-এ একাধিকবার (যেমন 150টা virtual position) রাখা হয়, যাতে data uniformly distribute হয় এবং কোনো একটা node অতিরিক্ত load না পায় (load imbalance এড়ানো)।

### How do you handle node failures and data recovery?

- **Replication** — প্রতিটা key তার responsible node ছাড়াও পরবর্তী **N-1 টা node**-এ (ring-এ clockwise) replicate করে রাখা হয় (যেমন replication factor 3)।
- **Quorum-based read/write (Q = quorum)** — Dynamo-style system-এ `W` (write quorum) এবং `R` (read quorum) সেট করা যায়, যেখানে `W + R > N` হলে **strong consistency** নিশ্চিত হয়, নাহলে **eventual consistency** পাওয়া যায় (কম latency-এর বিনিময়ে)। Caveat: Dynamo-style **sloppy quorum + hinted handoff** (নিচে) চালু থাকলে write "N-এর বাইরের" node-এ যেতে পারে, ফলে W + R > N হলেও read-write overlap নিশ্চিত না; concurrent write ও LWW clock skew-এও stale read সম্ভব — তাই এটা linearizable নয়।
- **Failure detection** — **Gossip protocol** দিয়ে node-রা একে অপরের health সম্পর্কে জানতে পারে; কোনো node অনুপস্থিত মনে হলে অন্য node তার দায়িত্ব সাময়িকভাবে নেয় (**hinted handoff**) — যখন failed node ফিরে আসে তখন hint data তাকে ফেরত দেওয়া হয়।
- **Anti-entropy / Read repair** — replica-দের মধ্যে data ভিন্ন (diverged) হয়ে গেলে **Merkle tree** ব্যবহার করে দ্রুত পার্থক্য খুঁজে বের করে sync করা হয়, অথবা read করার সময় stale replica update করে দেওয়া হয় (read repair)।
- **Conflict resolution** — একই key-তে concurrent write হলে conflict হতে পারে; এটা resolve করতে **vector clocks** বা **last-write-wins (LWW)** কৌশল ব্যবহার করা হয়।

### How does Amazon DynamoDB or Apache Cassandra implement a key-value store?

উভয়ই মূলত Amazon-এর মূল **Dynamo paper (2007)** থেকে অনুপ্রাণিত। তবে Dynamo paper-এর core principle (consistent hashing, leaderless replication, quorum-based consistency, gossip protocol, hinted handoff) সবচেয়ে কাছাকাছি মানে **Cassandra**; DynamoDB নামে মিল থাকলেও implementation আলাদা (নিচে দেখুন)।

- **Apache Cassandra** — ওপেন সোর্স, **peer-to-peer masterless architecture** (কোনো single leader নেই, সব node সমান), CQL (SQL-এর মতো query language) support করে, wide-column data model, tunable consistency (`ONE`, `QUORUM`, `ALL`) দেয়।
- **Amazon DynamoDB** — fully managed AWS service, Dynamo paper-এর ধারণা থেকে অনুপ্রাণিত কিন্তু leaderless নয়: **partition + sort key** model, automatic scaling, এবং প্রতিটা partition-এর replica-রা (3টা AZ-এ) একটা **replication group**, যেখানে **Multi-Paxos দিয়ে একজন leader** নির্বাচিত হয় — সব write leader-এ যায়, এভাবে strongly consistent read-ও offer করা যায়। DynamoDB gossip, hinted handoff বা vector clock ব্যবহার করে না।
- উভয় system-ই **write-heavy workload**, **horizontal scalability**, এবং **no single point of failure** — এই লক্ষ্য নিয়েই design করা, যেখানে trade-off হিসেবে জটিল multi-row transaction বা join সীমিত রাখা হয়েছে।

---

## 67. How would you design a video streaming platform (like YouTube or Netflix)?

```mermaid
graph LR
    Upload[User Upload] --> RawStorage[(Raw Video Storage - S3)]
    RawStorage --> Transcoder[Transcoding Pipeline]
    Transcoder --> Multi[Multiple resolutions/bitrates + segments]
    Multi --> CDN[(CDN - Edge Servers)]
    Viewer[Viewer] -->|Request stream| CDN
    Viewer -->|Manifest file| Player[Adaptive Player]
```

### Requirements and back-of-envelope estimation

- **Functional**: video upload, transcoding, streaming (multiple quality), search/metadata, view count।
- **Non-functional**: playback দ্রুত শুরু (< 2s), buffering কম, globally low latency (CDN), upload durable — একবার upload হলে হারাবে না।

```text
Uploads   : 1M videos/day x 300 MB raw        ≈ 300 TB/day raw (+ transcoded copies)
Upload QPS: 1M / 86,400                        ≈ 11.6 uploads/s
Watching  : 100M DAU x 30 min x 3 Mbps
            = 100M x 1,800 s x 3 Mbps / 8      ≈ 67.5 PB/day egress
Avg egress: 67.5 PB x 8 / 86,400 s             ≈ 6.25 Tbps (peak x2 ≈ 12.5 Tbps) -> CDN ছাড়া অসম্ভব
```

**Exam trap:** Video system-এ সবচেয়ে বড় খরচ storage না, **egress bandwidth** — তাই CDN (এবং ISP-এর ভেতরে cache, যেমন Netflix Open Connect) design-এর কেন্দ্রে থাকে।

### How do you handle video upload, transcoding, and storage?

- Upload হওয়া raw video প্রথমে একটা **object storage** (S3-এর মতো) এ রাখা হয়, এবং একটা event trigger করে transcoding pipeline শুরু হয় (async processing, যাতে uploader দীর্ঘ সময় অপেক্ষা না করে)।
- **Transcoding** — মূল video থেকে একাধিক resolution (240p, 480p, 720p, 1080p, 4K) এবং bitrate-এ convert করা হয়, এবং সেগুলোকে ছোট ছোট **chunk/segment** (2-10 সেকেন্ড করে) এ ভাগ করা হয় — এই কাজ CPU-intensive বলে সাধারণত একটা distributed worker pool (parallel processing) দিয়ে করা হয়।
- Transcode হওয়া output গুলো আবার object storage-এ রাখা হয়, এবং সেখান থেকে **CDN**-এ push/pull করা হয়।
- **Metadata (title, description, thumbnail, video ID, encoding status)** আলাদা database-এ রাখা হয়, এবং video-র transcoding status track করা হয় (`UPLOADED`, `PROCESSING`, `READY`, `FAILED`)।

### How does adaptive bitrate streaming work?

**Adaptive Bitrate Streaming (ABR)** — যেমন HLS (HTTP Live Streaming) বা DASH (Dynamic Adaptive Streaming over HTTP) — user-এর network condition অনুযায়ী automatically video quality পরিবর্তন করে, buffering কমিয়ে smooth playback দেয়।

- Video-কে একাধিক bitrate/resolution-এ encode করে ছোট segment (chunk) এ ভাগ করা হয়।
- একটা **manifest file** (HLS-এ `.m3u8`, DASH-এ `.mpd`) তৈরি করা হয় যেটাতে প্রতিটা quality level-এর segment গুলোর URL list থাকে। (HLS-এ আসলে দুই স্তর: **master playlist** প্রতিটা quality-র **variant/media playlist**-এর URL ধরে রাখে, আর প্রতিটা variant playlist তার নিজের segment গুলোর list রাখে।)
- Player প্রতিটা segment download করার সময় বর্তমান network bandwidth measure করে, এবং পরবর্তী segment কোন quality থেকে নেওয়া হবে সেটা dynamically সিদ্ধান্ত নেয়।

```text
manifest.m3u8                (master playlist)
├── 240p/playlist.m3u8  -> segment_001.ts, segment_002.ts, ...
├── 480p/playlist.m3u8  -> segment_001.ts, segment_002.ts, ...
├── 720p/playlist.m3u8  -> segment_001.ts, segment_002.ts, ...
└── 1080p/playlist.m3u8 -> segment_001.ts, segment_002.ts, ...
```

এভাবে internet slow হলে player স্বয়ংক্রিয়ভাবে নিচের quality-তে নেমে আসে, buffering না দেখিয়ে playback চালিয়ে যায়, এবং network ভালো হলে আবার উপরের quality-তে উঠে যায়।

### How do you use a CDN to serve video content globally?

- Video content (transcoded segment + manifest) একটা **origin server/storage**-এ থাকে, এবং **CDN (CloudFront, Akamai, Cloudflare)**-এর edge server গুলোতে **cache/replicate** করে রাখা হয়, যেগুলো বিশ্বের বিভিন্ন geographic location-এ ছড়ানো থাকে।
- User যখন video request করে, তার কাছাকাছি edge server থেকে content serve হয় — এতে **latency কমে** এবং **origin server-এর উপর load কমে**।
- জনপ্রিয় (viral) video গুলো বেশি edge location-এ cache থাকে (popularity-based caching), কম জনপ্রিয় video প্রথমবার request এলে origin থেকে fetch করে cache-এ রাখে (**cache miss → pull**)।
- **Pre-warming** — বড় release (নতুন movie/episode) এর আগে থেকে জনপ্রিয় হওয়ার সম্ভাবনা থাকা content edge server-এ push করে রাখা হয়।
- CDN token-based **signed URL/DRM** দিয়ে content-এর unauthorized access প্রতিরোধ করা হয়।

---

## 68. How would you design a chat application (like WhatsApp)?

```mermaid
graph TD
    A[User A - WebSocket connection] -->|Send message| GW1[Chat Gateway Server 1]
    GW1 --> MQ[(Message Queue)]
    MQ --> Persist[(Message Store DB)]
    MQ --> Router[Message Router]
    Router -->|User B connected to GW2| GW2[Chat Gateway Server 2]
    GW2 -->|Push via WebSocket| B[User B]
    Router -->|User B offline| Push[Push Notification Service]
```

### Requirements and back-of-envelope estimation

- **Functional**: 1:1 ও group chat, online/offline delivery, sent/delivered/read receipt, media sharing, chat history sync, presence (last seen)।
- **Non-functional**: real-time delivery (< 100–200ms), message হারাবে না, প্রতিটা conversation-এ message order ঠিক থাকবে, end-to-end encryption।

```text
Messages   : 500M DAU x 40 msgs/day = 20B/day    ≈ 231K msgs/s (peak x2 ≈ 463K/s)
Storage    : 20B x 100 B                          ≈ 2 TB/day ≈ 730 TB/year (media আলাদা)
Connections: 250M concurrent WebSocket (50% DAU online at peak)
Gateways   : 250M / 50K–100K per server           ≈ 2.5K–5K gateway servers
```

**Exam trap:** Chat-এ bottleneck সাধারণত QPS না, **concurrent long-lived connection সংখ্যা** — তাই gateway server-এর memory/file descriptor limit দিয়ে server সংখ্যা হিসাব করা হয়।

### How do you implement real-time message delivery using WebSocket?

- প্রতিটা client একটা **persistent WebSocket connection** রাখে একটা **Chat Gateway/Connection Server**-এর সাথে, যেটা bidirectional, low-latency real-time communication দেয় (HTTP polling-এর তুলনায় অনেক efficient)।
- একজন user অন্য একজনকে message পাঠালে, sender-এর gateway server সেই message নেয়, এবং একটা **connection registry** (Redis-এ maintained: "কোন user কোন gateway server-এ connected") চেক করে দেখে receiver বর্তমানে কোন server-এ আছে।
- যদি receiver একই server-এ থাকে, সরাসরি push করা হয়; ভিন্ন server হলে, একটা internal **message broker (Kafka/Redis Pub-Sub)** দিয়ে সেই server-এ route করা হয়, যেখান থেকে সে WebSocket দিয়ে receiver-কে push করে।
- Receiver অফলাইন থাকলে message queue-তে/database-এ pending রাখা হয় এবং **push notification** পাঠানো হয়; user online হলে undelivered message গুলো sync করা হয়।
- **Multi-device**: একজন user-এর একাধিক device (phone + web) থাকলে registry-তে `userId → একটা server` না রেখে `userId → {deviceId: server}` (যেমন Redis hash) রাখা হয়, আর প্রতিটা device-এ আলাদাভাবে deliver করা হয়।
- **End-to-end encryption**: message sender-এর device-এ encrypt হয়ে receiver-এর device-এ decrypt হয় (WhatsApp Signal Protocol ব্যবহার করে) — server শুধু ciphertext route/store করে, content পড়তে পারে না।

```javascript
// Simplified WebSocket message handling (server side, Node.js + ws)
// delete presence only if it still points to THIS server (user may have reconnected elsewhere)
const delIfOwner = `
  if redis.call("GET", KEYS[1]) == ARGV[1] then return redis.call("DEL", KEYS[1]) end
  return 0
`;

wss.on('connection', async (socket, req) => {
  const userId = authenticate(req);
  connectionRegistry.set(userId, socket); // in-memory local map
  const key = `presence:${userId}`;
  // global registry with TTL: a crashed gateway's entries expire on their own
  await redisClient.set(key, SERVER_ID, 'EX', 60);
  const heartbeat = setInterval(() => redisClient.set(key, SERVER_ID, 'EX', 60), 20000);

  socket.on('message', async (raw) => {
    let msg;
    try { msg = JSON.parse(raw); } catch { return; } // ignore malformed frames
    // partition by conversation_id so one conversation's messages stay in order
    await messageQueue.publish('chat.messages', msg, { key: msg.conversationId }); // persist + route
  });

  socket.on('close', async () => {
    clearInterval(heartbeat);
    if (connectionRegistry.get(userId) === socket) connectionRegistry.delete(userId);
    await redisClient.eval(delIfOwner, 1, key, SERVER_ID); // compare-and-delete, not plain DEL
  });
});
```

### How do you store and retrieve chat history efficiently?

- Message গুলো একটা **wide-column store (Cassandra/HBase)** বা sharded SQL database-এ রাখা হয়, যেখানে **partition key** সাধারণত `conversation_id` এবং **sort key** `timestamp/message_id` (time-ordered; নির্ভুল order-এর জন্য wall-clock timestamp না, server-assigned **per-conversation sequence number** ভালো — একাধিক server-এর clock skew-এ timestamp order ভুল হতে পারে, আর queue-তে `conversation_id` দিয়ে partition করলে একটা conversation-এর message একই partition-এ order বজায় রেখে আসে) — এতে "একটা conversation-এর সাম্প্রতিক N টা message" query করা খুব দ্রুত হয় (sequential range scan)।
- **Pagination** — chat history load করার সময় pagination (cursor-based, message_id/timestamp দিয়ে) ব্যবহার করা হয়, পুরো history একসাথে না এনে।
- **Sharding by conversation_id** — একটা নির্দিষ্ট chat-এর সব message একই shard-এ রাখা হয়, যাতে সেই conversation-এর history পড়তে multiple shard জুড়ে query করতে না হয়।
- **Media (image/video)** আলাদা object storage-এ রাখা হয়, database-এ শুধু তার URL/reference রাখা হয়।

### How do you handle group chats and delivery receipts?

- **Group chat** — একটা `group_id`-এর সাথে member list attach থাকে; message পাঠানো হলে সেটা group-এর প্রতিটা active member-এর কাছে fan-out করা হয় (Q64-এর fan-out on write-এর মতো, তবে scope ছোট)।
- **Delivery receipt (sent → delivered → read)** — প্রতিটা status transition এর জন্য একটা ছোট event message পাঠানো হয় sender-কে (`delivered` — receiver-এর device message পেয়েছে, `read` — receiver open করেছে)। এই status গুলো per-recipient track করতে হয় group chat-এ (কে কে দেখেছে), তাই একটা `message_status` table/structure রাখা হয় `(message_id, user_id, status)` আকারে।
- এই receipt event গুলো নিজেরাই আরেকটা lightweight real-time message, তাই একই WebSocket infrastructure দিয়েই পাঠানো হয়, তবে persist করার প্রয়োজন কম (short TTL/write-optimized store যথেষ্ট)।

---

## 69. How would you design a search autocomplete system?

Autocomplete system একজন user টাইপ করার সাথে সাথে (প্রতি keystroke-এ) সম্ভাব্য query suggestion দেখায়। মূল requirement: **অত্যন্ত কম latency (< 100ms)** এবং জনপ্রিয়তা অনুযায়ী ranking।

### Requirements and back-of-envelope estimation

- **Functional**: prefix টাইপ করলে top 5–10 suggestion, popularity অনুযায়ী ranking, trending query দ্রুত দেখানো।
- **Non-functional**: খুব কম latency (< 100ms end-to-end), high availability, suggestion কিছুটা stale হলেও চলে (eventual)।

```text
Requests : 100M DAU x 10 searches x 5 requests (after debounce) = 5B/day ≈ 57.9K/s (peak x2 ≈ 116K/s)
Data     : top 10M queries x ~30 B                               ≈ 0.3 GB raw strings
Trie     : with nodes + top-K lists, a few GB -> fits in memory on every server (replicate, no sharding needed)
```

**Exam trap:** প্রতি keystroke-এ request গেলে load বহুগুণ বাড়ে — client-side **debounce** (যেমন 100–200ms) আর browser/CDN caching দিয়ে request সংখ্যা কমানো হয়।

### What data structure is used for prefix search (trie)?

**Trie (Prefix Tree)** হলো এই কাজের জন্য classic data structure — প্রতিটা node একটা character represent করে, এবং root থেকে একটা path একটা prefix তৈরি করে। এতে prefix-এর node-এ পৌঁছানো যায় `O(prefix length)` সময়ে (trie traverse করে); কিন্তু সেখান থেকে সব সম্ভাব্য completion বের করতে পুরো subtree ঘুরতে হয় (`O(p + subtree size)`) — তাই প্রতিটা node-এ top-K precompute করে রাখলে তবেই পুরো query `O(p)`-তে হয় (নিচে দেখানো)।

```mermaid
graph TD
    Root((root)) --> C(c)
    C --> CA(a)
    CA --> CAT["t: cat - freq 500"]
    CA --> CAR["r: car - freq 800"]
    C --> CO(o)
    CO --> COD(d)
    COD --> CODE["e: code - freq 1200"]
```

```javascript
class TrieNode {
  constructor() {
    this.children = new Map();
    this.isEndOfWord = false;
    this.frequency = 0;
    this.topSuggestions = []; // optimization: প্রতিটা node-এ top-K suggestion cache করে রাখা
  }
}

class Trie {
  constructor() {
    this.root = new TrieNode();
  }

  // top-K suggestion list eagerly update করা হয়, query time-এ fast lookup-এর জন্য
  // note: a word evicted from a node's top-5 is not re-added if a higher one later drops in frequency,
  // so lists can go stale — that is why production rebuilds the trie periodically (see below)
  updateTop(node, word, frequency) {
    node.topSuggestions = node.topSuggestions.filter((s) => s.word !== word); // avoid duplicates on re-insert
    node.topSuggestions.push({ word, frequency });
    node.topSuggestions.sort((a, b) => b.frequency - a.frequency);
    node.topSuggestions = node.topSuggestions.slice(0, 5);
  }

  insert(word, frequency) {
    let node = this.root;
    this.updateTop(node, word, frequency); // root too, so an empty prefix also returns suggestions
    for (const ch of word) {
      if (!node.children.has(ch)) node.children.set(ch, new TrieNode());
      node = node.children.get(ch);
      this.updateTop(node, word, frequency);
    }
    node.isEndOfWord = true;
    node.frequency = frequency;
  }

  getSuggestions(prefix) {
    let node = this.root;
    for (const ch of prefix) {
      if (!node.children.has(ch)) return [];
      node = node.children.get(ch);
    }
    return node.topSuggestions;
  }
}
```

বড় scale-এ পুরো trie সাধারণত **in-memory** রাখা হয় (কারণ এটা মূলত read-heavy, low-latency দরকার), এবং প্রতিটা node-এ আগে থেকেই top-K frequent suggestion **precompute/cache** করে রাখা হয় (উপরের কোডে দেখানো হয়েছে), যাতে query time-এ পুরো subtree traverse করে sort করতে না হয়।

### How do you rank autocomplete suggestions by popularity?

- প্রতিটা query/phrase-এর জন্য একটা **frequency/popularity score** track করা হয় — কতবার সেই query search হয়েছে, বা কতবার সেই suggestion click হয়ে conversion হয়েছে।
- Trie-এর প্রতিটা terminal node-এ (বা প্রতিটা prefix node-এ, উপরে দেখানো মতো) সেই score অনুযায়ী **top-K precomputed suggestions** রাখা হয়, যাতে query time-এ real-time sorting এড়ানো যায়।
- Ranking-এ শুধু raw frequency না নিয়ে অন্যান্য signal ও যোগ করা হয়: **personalization** (user-এর নিজস্ব search history), **recency** (সাম্প্রতিক trending query-কে বেশি weight), **geo-relevance** (location-based popularity)।

### How do you update suggestions in real time as trends change?

- Search query log গুলো একটা **stream processing pipeline** (Kafka + Spark/Flink Streaming) এ যায়, যেখানে প্রতি কয়েক মিনিটে query frequency aggregate/recompute করা হয়।
- Trie সরাসরি প্রতিটা search-এ update না করে, একটা **offline/batch job** (যেমন প্রতি 5-10 মিনিটে) নতুন frequency data দিয়ে trie পুনর্নির্মাণ (rebuild) করে, এবং নতুন trie **atomically swap** করে পুরোনোটার জায়গায় বসায় (blue-green style update, যাতে read কখনো interrupted না হয়)।
- **Trending/breaking topic** এর ক্ষেত্রে একটা আলাদা fast-path pipeline রাখা হয় যেটা কয়েক সেকেন্ডের মধ্যেই hot query detect করে সাময়িকভাবে boost দেয় (যেমন একটা separate "trending override" layer, পুরো trie rebuild-এর অপেক্ষা না করে)।

---

## 70. How would you design a distributed job scheduler?

একটা distributed job scheduler নির্দিষ্ট সময়ে (cron-like) বা নির্দিষ্ট event-এ job trigger করে, এবং সেটা একাধিক worker node জুড়ে reliably execute নিশ্চিত করে।

```mermaid
graph LR
    Scheduler[Scheduler Service] -->|Poll due jobs| DB[(Job Store DB)]
    Scheduler -->|Acquire lock + Enqueue| Queue[(Task Queue)]
    Queue --> W1[Worker 1]
    Queue --> W2[Worker 2]
    W1 --> Status[(Job Status Store)]
    W2 --> Status
```

### Requirements and back-of-envelope estimation

- **Functional**: one-time ও recurring (cron) job, job dependency (DAG), retry, job status/history দেখা, cancel।
- **Non-functional**: প্রতিটা job সময়মতো (কয়েক সেকেন্ডের drift-এর মধ্যে) চলবে, কোনো job হারাবে না, duplicate execution এড়ানো (idempotency), scheduler নিজে HA।

```text
Executions: 100M job runs/day / 86,400 s  ≈ 1.16K/s (peak x3 ≈ 3.5K/s, e.g. on the hour)
Job record: 100M x 1 KB                   ≈ 100 GB/day ≈ 36.5 TB/year (old history archive/TTL)
```

**Exam trap:** Cron job প্রায়ই ঠিক রাত 12:00 বা প্রতি ঘণ্টার শুরুতে জমা হয় — average QPS দিয়ে না, এই **top-of-the-hour spike** দিয়ে capacity plan করতে হয় (এবং start time-এ jitter দেওয়া হয়)।

### How do you ensure a job runs exactly once?

মনে রাখবেন: worker job-এর side effect করার পর কিন্তু `COMPLETED` লেখার আগে crash করলে lease expire হয়ে job আবার চলবে (নিচে heartbeat/lease দেখুন) — তাই বাস্তবে guarantee হলো **at-least-once execution + idempotent job**, যার মিলিত ফল "effectively exactly-once"। নিচের কৌশলগুলো duplicate কমায় ও idempotency নিশ্চিত করে:

- **Distributed lock** (Q46 দেখুন) ব্যবহার করে নিশ্চিত করা হয় একই সময়ে দুইটা scheduler instance একই job একসাথে trigger না করে — job execute করার আগে সেই job-এর জন্য একটা lock নেওয়া হয়।
- প্রতিটা scheduled execution-এর জন্য একটা **unique execution ID** (job_id + scheduled_time) তৈরি করা হয়, এবং worker execute করার আগে সেই ID একটা "already executed" store-এ (idempotency check) দেখে নেয়।
- Job status একটা database-এ `PENDING → RUNNING → COMPLETED/FAILED` state machine হিসেবে track করা হয়, এবং state transition গুলো **atomic (compare-and-swap)** করা হয় — যেমন `UPDATE jobs SET status='RUNNING' WHERE id=? AND status='PENDING'`, যাতে দুইটা worker একসাথে একই job না ধরে ফেলে।

```sql
-- Atomic claim: শুধু একজন worker-ই সফলভাবে এই row claim করতে পারবে
UPDATE jobs
SET status = 'RUNNING', worker_id = 'worker-7', locked_at = NOW()
WHERE id = 42 AND status = 'PENDING';
-- affected rows = 1 হলেই worker কাজটা শুরু করবে, 0 হলে অন্য worker আগেই নিয়েছে
```

### How do you handle job failures and retries?

- Worker job execute করার সময় fail করলে, status `FAILED` মার্ক করে **retry policy** (max retry count, exponential backoff) অনুযায়ী পরবর্তী attempt schedule করা হয়।
- **Dead Letter Queue (DLQ)** — যদি একটা job নির্দিষ্ট সংখ্যক বার (যেমন 5 বার) retry করার পরেও fail করে, সেটা একটা DLQ-তে সরিয়ে রাখা হয়, যাতে সেটা পুরো pipeline block না করে এবং পরে manual investigation/alert করা যায়।
- **Heartbeat/lease mechanism** — worker running অবস্থায় periodically একটা heartbeat পাঠায়; worker crash করলে (heartbeat বন্ধ হয়ে গেলে), lock/lease automatically expire হয়ে job আবার `PENDING`-এ ফিরে যায়, অন্য worker সেটা তুলে নিতে পারে।

### How do you schedule jobs with dependencies?

- Job গুলোকে একটা **Directed Acyclic Graph (DAG)** হিসেবে model করা হয়, যেখানে প্রতিটা node একটা job এবং edge বোঝায় dependency (B, A-এর পরেই চলবে)। এই approach Airflow/Temporal-এর মতো workflow orchestration tool ব্যবহার করে।

```mermaid
graph LR
    A[Extract Data] --> B[Transform Data]
    A --> C[Validate Schema]
    B --> D[Load to Warehouse]
    C --> D
    D --> E[Send Report Email]
```

- Scheduler প্রতিটা job-এর dependency track করে — একটা job তখনই "runnable" state-এ যায় যখন তার সব **upstream dependency সফলভাবে সম্পন্ন** হয়েছে।
- **Topological sort** ব্যবহার করে execution order নির্ধারণ করা হয়, এবং independent (parallel) branch-গুলো (উপরের ডায়াগ্রামে B এবং C) একসাথে/parallel-এ execute করা হয় সময় বাঁচাতে।
- কোনো upstream job fail করলে, downstream job গুলো (যেগুলো তার উপর নির্ভরশীল) automatically **skip বা block** করা হয় এবং alert পাঠানো হয়, যাতে ভুল/অসম্পূর্ণ data দিয়ে পরবর্তী ধাপ না চলে।

---

## 71. How would you design a payment processing system?

Payment system-এর সবচেয়ে গুরুত্বপূর্ণ বিষয় হলো **correctness, consistency, এবং security** — performance এখানে secondary priority, কারণ ভুল হলে সরাসরি আর্থিক ক্ষতি হয়।

```mermaid
graph LR
    Client -->|Charge request + Idempotency-Key| API[Payment API]
    API --> Ledger[(Ledger DB - double-entry)]
    API --> PSP[Payment Service Provider - Stripe/Adyen]
    PSP --> Network[Card Network - Visa/Mastercard]
    PSP -->|Webhook: success/failure| API
    API --> Ledger
```

### Requirements and back-of-envelope estimation

- **Functional**: charge, refund, payment status, webhook handle করা, ledger, reconciliation।
- **Non-functional**: correctness সবার আগে (duplicate charge কখনো না), strong consistency ledger-এ, auditability, PCI-DSS compliance, high availability।

```text
Transactions: 10M/day / 86,400 s     ≈ 116 TPS (sale/Eid peak x10 ≈ 1.2K TPS)
Ledger      : 10M x 2 entries x 500 B ≈ 10 GB/day ≈ 3.65 TB/year
Availability: 99.99%                 ≈ 52.6 min downtime/year allowed
```

**Exam trap:** Payment system-এ QPS সাধারণত কম — challenge হলো throughput না, **exactly-once effect** (idempotency), consistency আর audit।

### How do you ensure idempotency in payment APIs?

- Client প্রতিটা payment request-এর সাথে একটা **client-generated unique Idempotency-Key** পাঠায় (যেমন একটা UUID)।
- Server প্রথমে সেই key দিয়ে একটা lookup table চেক করে — key আগে থেকে থাকলে, নতুন charge না করে **আগের সংরক্ষিত response** ফেরত দেওয়া হয়।
- এটা critical কারণ network timeout হলে client হয়তো retry করবে, কিন্তু আসলে প্রথম request successfully process হয়ে গিয়েছিল — idempotency key ছাড়া এতে **duplicate charge** হয়ে যাবে।

```javascript
async function chargePayment(req, db) {
  const { idempotencyKey, amount, customerId } = req;
  // fingerprint of the request body: same key + different amount/customer must be rejected
  const fingerprint = sha256(JSON.stringify({ amount, customerId }));

  // atomic insert - unique constraint থাকলে race condition-ও প্রতিরোধ হয়
  // (INSERT ... ON CONFLICT DO NOTHING → returns false if the key already exists)
  const inserted = await db.insertIdempotencyRecordIfAbsent(idempotencyKey, 'PROCESSING', fingerprint);

  if (!inserted) {
    const existing = await db.findByIdempotencyKey(idempotencyKey);
    if (existing.fingerprint !== fingerprint) {
      // key reused for a different request (e.g. another amount): never return the old result
      throw Object.assign(new Error('Idempotency key reused with different parameters'), { statusCode: 422 });
    }
    if (existing.status === 'PROCESSING') {
      // another request with the same key is still running: do not charge again
      throw Object.assign(new Error('Request in progress, retry later'), { statusCode: 409 });
    }
    return existing.response; // আগের result-ই ফেরত দেওয়া হচ্ছে, নতুন charge হচ্ছে না
  }

  try {
    // pass the same key to the PSP, so a retry after a timeout is also deduplicated there
    const result = await paymentGateway.charge(amount, customerId, { idempotencyKey });
    await db.updateIdempotencyRecord(idempotencyKey, 'COMPLETED', result);
    return result;
  } catch (err) {
    // outcome unknown (e.g. timeout): release the claim so the client can retry with the same key;
    // this is safe because the PSP deduplicates the charge by the same idempotency key
    // (only within the PSP's key retention window, e.g. Stripe keeps keys ~24h — retries must come before that)
    await db.deleteIdempotencyRecord(idempotencyKey);
    throw err;
  }
}
```

### How do you handle double charges and refunds?

- **Double-entry ledger system** ব্যবহার করা হয় (accounting principle থেকে অনুপ্রাণিত) — প্রতিটা transaction-এ একটা debit এবং একটা credit entry থাকে, যেটা পরে reconciliation/audit-এ সহজ করে ভুল ধরতে।
- **Unique constraint on transaction reference** — database level-এ (যেমন `order_id` বা `idempotency_key`-এর উপর unique index) হার্ড গ্যারান্টি রাখা হয় যাতে race condition এ কখনো duplicate row insert না হয়।
- **Refund-কে নতুন, আলাদা transaction হিসেবে treat করা হয়** (মূল charge-কে সরাসরি edit/delete না করে) — এভাবে সম্পূর্ণ audit trail বজায় থাকে (মূল charge + refund দুটোই ইতিহাসে থেকে যায়)।
- **Reconciliation job** — নিয়মিত (দৈনিক) internal ledger আর payment provider-এর (Stripe/acquirer — Visa নিজে PSP না, card network) settlement statement মিলিয়ে দেখা হয় কোনো mismatch আছে কিনা, mismatch পেলে alert তৈরি হয়।

### What compliance considerations (PCI-DSS) affect payment system design?

**PCI-DSS (Payment Card Industry Data Security Standard)** হলো card payment handle করা সব system-এর জন্য বাধ্যতামূলক security standard। এর কিছু গুরুত্বপূর্ণ প্রভাব:

- **Never store raw card data** — CVV কখনো store করা যায় না, এবং full card number store করতে হলে কঠোর encryption/tokenization প্রয়োজন। বেশিরভাগ কোম্পানি এড়াতে **tokenization** ব্যবহার করে — actual card data একটা certified payment processor (Stripe, Braintree)-এর কাছে রেখে, নিজেদের system-এ শুধু একটা token রাখা হয়।
- **Network segmentation** — card data handle করা environment (Cardholder Data Environment/CDE) কে বাকি infrastructure থেকে আলাদা network zone-এ রাখা হয়।
- **Encryption in transit and at rest** — সব sensitive data TLS দিয়ে transmit এবং encrypted storage-এ রাখতে হয়।
- **Access control এবং logging** — কে কখন payment data access করেছে তার বিস্তারিত audit log রাখতে হয়, এবং role-based access control (least privilege) মেনে চলতে হয়।
- **Regular security audit/penetration testing** — PCI compliance বজায় রাখতে নিয়মিত third-party security assessment বাধ্যতামূলক।

এই কারণেই বেশিরভাগ কোম্পানি নিজেরা পুরো payment infrastructure না বানিয়ে একটা **PCI-DSS compliant Payment Service Provider (PSP)** ব্যবহার করে, এবং নিজেদের system শুধু orchestration/business logic layer হিসেবে কাজ করে।

---

## 72. How would you design a web crawler?

একটা web crawler internet-এর পাতা গুলো visit করে, তাদের content download করে, এবং নতুন link খুঁজে বের করে আরও crawl চালিয়ে যায় — সাধারণত search engine index তৈরির জন্য ব্যবহৃত হয়।

```mermaid
graph LR
    Seed[Seed URLs] --> Frontier[(URL Frontier - Priority Queue)]
    Frontier --> Fetcher[Fetcher Workers]
    Fetcher -->|robots.txt check| Politeness[Politeness Controller]
    Fetcher --> Parser[HTML Parser]
    Parser -->|Extract links| Dedup{Seen before?}
    Dedup -->|No| Frontier
    Parser --> Storage[(Content Storage/Index)]
```

### Requirements and back-of-envelope estimation

- **Functional**: seed URL থেকে শুরু করে page download, link extract, নতুন URL crawl, content store, periodic re-crawl।
- **Non-functional**: politeness (robots.txt, per-host rate), scalability (billions of pages), duplicate URL/content এড়ানো, malformed/trap page সামলানো (robustness)।

```text
Pages     : 1B pages/month / (30 x 86,400 s)  ≈ 386 pages/s (peak x2 ≈ 772/s)
Bandwidth : 386/s x 500 KB                    ≈ 193 MB/s ≈ 1.54 Gbps
Storage   : 1B x 500 KB                       ≈ 500 TB/month (compress + keep only needed versions)
URL seen  : Bloom filter, 1B URLs, 1% FP -> ~9.6 bits/URL ≈ 1.2 GB, k ≈ 7 hash functions
```

**Exam trap:** Bloom filter-এর false positive মানে কিছু নতুন URL ভুল করে "আগে দেখা" ধরা হয়ে **crawl হবে না** — duplicate crawl হবে না, কিন্তু কিছু page miss হবে।

### How do you avoid crawling the same page twice?

- প্রতিটা visited URL-কে normalize করা হয় (trailing slash, query parameter order, uppercase/lowercase ঠিক করা) যাতে একই page-এর ভিন্ন-দেখতে URL-কে একই হিসেবে চেনা যায়।
- একটা **URL Seen Set** রাখা হয়, যেখানে visited/queued URL চেক করা হয়। বিলিয়ন-স্কেল URL-এর জন্য raw hash set memory-তে রাখা সম্ভব না, তাই **Bloom Filter** ব্যবহার করা হয় — এটা memory-efficient (probabilistic) ভাবে বলে দিতে পারে "এই URL সম্ভবত আগে দেখা হয়েছে" (সামান্য false-positive rate সহ, কিন্তু কখনো false-negative না)।
- Content-level duplicate detect করতে (ভিন্ন URL, কিন্তু একই content) **content hash (checksum/simhash)** ব্যবহার করা হয়।

```javascript
// Simplified Bloom filter based URL deduplication concept
class BloomFilter {
  constructor(size, numHashes) {
    this.bitArray = new Uint8Array(Math.ceil(size / 8)); // real bitset: 1 bit per slot, not 1 byte
    this.size = size;
    this.numHashes = numHashes;
  }
  // Math.floor / % instead of >> so bit indexes above 2^31 (billions of URLs) still work
  setBit(i) { this.bitArray[Math.floor(i / 8)] |= 1 << (i % 8); }
  getBit(i) { return (this.bitArray[Math.floor(i / 8)] >> (i % 8)) & 1; }
  add(url) {
    for (let i = 0; i < this.numHashes; i++) this.setBit(this.hash(url, i));
  }
  mightContain(url) {
    for (let i = 0; i < this.numHashes; i++) {
      if (!this.getBit(this.hash(url, i))) return false; // নিশ্চিতভাবে দেখা হয়নি
    }
    return true; // সম্ভবত আগে দেখা হয়েছে (false positive সম্ভব)
  }
  // double hashing: h_i = h1 + i * h2 (two independent base hashes), instead of k correlated hashes
  hash(url, i) {
    let h1 = 0, h2 = 0;
    for (const ch of url) {
      h1 = (h1 * 31 + ch.charCodeAt(0)) % this.size;
      h2 = (h2 * 131 + ch.charCodeAt(0)) % this.size;
    }
    h2 = h2 || 1; // step must be non-zero
    return (h1 + i * h2) % this.size;
  }
}
```

### How do you handle crawl politeness (robots.txt, rate limiting)?

- Crawler প্রথমে প্রতিটা domain-এর **`robots.txt`** file fetch করে চেক করে কোন কোন path crawl করা অনুমোদিত (`Disallow` rule মেনে চলা), এবং সেটা cache করে রাখা হয় (বারবার fetch না করতে)।
- **Per-domain rate limiting** — একই server-কে অতিরিক্ত request পাঠিয়ে overload না করার জন্য প্রতিটা domain-এর জন্য আলাদা request queue এবং delay maintain করা হয় (যেমন একই domain-এ প্রতি 1-2 সেকেন্ডে একটার বেশি request না)।
- **Crawl-delay directive** (robots.txt-এ উল্লেখ থাকলে) মেনে চলা হয়।
- **User-Agent identification** — crawler নিজের পরিচয় সঠিকভাবে জানায় (যাতে site owner তাকে চিনতে ও প্রয়োজনে block করতে পারে)।

### How do you scale a crawler to billions of pages?

- **Distributed architecture** — crawling কাজ multiple worker node জুড়ে distribute করা হয়, প্রতিটা worker নির্দিষ্ট কিছু domain/URL range-এর জন্য দায়ী থাকে (consistent hashing দিয়ে domain assign করা যায়, Q66 দেখুন), যাতে politeness rule maintain সহজ হয়।
- **URL Frontier as a distributed priority queue** — কোন URL আগে crawl হবে তার priority (page rank, freshness, importance) অনুযায়ী নির্ধারণ করা হয়, এবং এই frontier একটা distributed queue দিয়ে বিভিন্ন worker-এর মধ্যে ভাগ করা হয়। (Kafka নিজে priority queue নয় — শুধু partition-এ FIFO order দেয়; priority চাইলে আলাদা priority-ভিত্তিক topic/queue লাগে।) Classic design হলো **Mercator-style frontier**: **front queues** (priority অনুযায়ী কয়েকটা queue, বেশি priority queue থেকে বেশি বার নেওয়া হয়) → **back queues** (প্রতিটা host-এর জন্য একটা FIFO queue + "next allowed fetch time" heap), যাতে priority আর per-host politeness দুটোই একসাথে বজায় থাকে।
- **Asynchronous, non-blocking I/O** — একই সময়ে হাজার হাজার HTTP request pending রাখতে (network-bound কাজ) event-driven/async architecture ব্যবহার করা হয়, thread-per-request না করে।
- **Storage scaling** — crawled content বিশাল পরিমাণে (petabyte-scale) হয় বলে distributed file system (HDFS/S3-এর মতো) এবং distributed index (Elasticsearch-এর মতো) ব্যবহার করা হয়।
- **Incremental/refresh crawling** — সব page বারবার re-crawl না করে, page-এর পরিবর্তনের frequency অনুমান করে (কিছু page দ্রুত বদলায়, কিছু স্থির থাকে) priority-ভিত্তিক re-crawl schedule করা হয়, যাতে resource সবচেয়ে গুরুত্বপূর্ণ/পরিবর্তনশীল page-এ ব্যয় হয়।
