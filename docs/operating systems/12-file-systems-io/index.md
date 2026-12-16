---
sidebar_position: 12
title: 'File Systems & I/O'
---


## 62. What is a file system, and how does the OS manage open files?

**File system** হলো OS-এর সেই অংশ যা storage device-এর কাঁচা block-গুলোর ওপর **file** ও **directory**-র logical view তৈরি করে — কোথায় কোন data আছে, কার অনুমতি আছে, কতটা জায়গা খালি — সব হিসাব রাখে। User দেখে নাম-ওয়ালা file; disk দেখে শুধু numbered block।

**File-এর attribute (metadata):** নাম, identifier (inode number), type, location (কোন block-এ), size, protection (permission), owner, timestamp (created, modified, accessed)। নাম ছাড়া বাকি সব Unix-এ **inode**-এ থাকে।

**মৌলিক operation:** create, open, read, write, seek (reposition), close, delete, truncate।

### What are the open-file tables, and what is a file descriptor?

প্রতিবার disk-এ file খুঁজে না বেড়াতে OS **open** করার সময় একবার খুঁজে তথ্য memory-তে রাখে:

```text
Process A                    Kernel (system-wide)                    Disk
fd table                     Open-file table           In-memory inode
┌───┬────────┐               ┌────────────────────┐    ┌──────────────┐
│ 0 │ stdin  │               │ offset = 1024      │    │ size, owner, │
│ 1 │ stdout │               │ mode = read        │ ─► │ permission,  │ ─► data blocks
│ 2 │ stderr │               │ ref count = 1      │    │ block ptrs   │
│ 3 │ ───────┼─────────────► └────────────────────┘    └──────────────┘
└───┴────────┘
```

* **File descriptor (fd):** per-process table-এর **index** (ছোট integer)। 0 = stdin, 1 = stdout, 2 = stderr; নতুন `open()` সবচেয়ে ছোট free number পায় (সাধারণত 3)।
* **Open-file table** (system-wide): প্রতিটি open-এর **current offset**, access mode, reference count।
* **In-memory inode**: file-এর metadata — একই file যতবারই open হোক, একটিই copy।
* `fork()`-এর পর parent ও child **একই open-file entry** share করে — তাই offset-ও share হয় (একজন পড়লে অন্যজনের offset সরে যায়)। দুটি আলাদা `open()` করলে offset আলাদা।
* প্রতিটি process-এর open file-এর সংখ্যা সীমিত (`ulimit -n`, প্রায়ই 1024) — server-এ **"Too many open files"** error-এর কারণ; socket-ও একটি fd।

**Access method:** **sequential** (শুরু থেকে ক্রমানুসারে — tape, log file), **direct/random** (যেকোনো block সরাসরি — database), **indexed** (একটি index দিয়ে record খুঁজে তারপর direct access)।

### How do Unix file permissions work?

প্রতিটি file-এর তিন শ্রেণির user — **owner (u), group (g), others (o)** — প্রত্যেকের জন্য তিনটি bit: **read (r = 4), write (w = 2), execute (x = 1)**।

| Octal | Binary | Permission |
|---|---|---|
| 7 | 111 | rwx |
| 6 | 110 | rw- |
| 5 | 101 | r-x |
| 4 | 100 | r-- |

* `chmod 754 script.sh` → owner **rwx** (7), group **r-x** (5), others **r--** (4) → `-rwxr-xr--`
* `chmod 644 file.txt` → `-rw-r--r--` (সাধারণ file); `chmod 755 dir` → `drwxr-xr-x` (সাধারণ directory)
* **Directory-তে** r = নাম list করা, w = file তৈরি/মোছা/নাম বদলানো, x = ভেতরে ঢোকা (`cd`, path পার হওয়া)। তাই file মুছতে লাগে **directory-র w ও x** permission, file-এর নিজের permission নয়।
* **umask** নতুন file থেকে bit বাদ দেয়: নিয়ম bitwise: **mode = default & ~umask** (বিয়োগ নয়)। umask **022** → নতুন file 666 & ~022 = **644**, নতুন directory 777 & ~022 = **755**। বিয়োগ শুধু কাকতালীয়ভাবে মেলে — umask **033** হলে বিয়োগে 633 আসে, কিন্তু আসল উত্তর 666 & ~033 = **644** (file-এর default-এ x bit নেই, তাই সরানোর কিছুই নেই)।
* বিশেষ bit: **setuid** (চালালে owner-এর পরিচয়ে চলে — যেমন `passwd`), **setgid**, **sticky bit** (`/tmp`-এ — এমন directory-তে file মুছতে বা নাম বদলাতে পারে শুধু **file-এর owner, directory-র owner বা root** — অন্যের file নয়)।

---

## 63. What are the common directory structures, and how do mounting and the VFS work?

| Structure | গঠন | সুবিধা | অসুবিধা |
|---|---|---|---|
| **Single-level** | সবার সব file একটি directory-তে | সহজ | নাম সংঘর্ষ, কোনো grouping নেই |
| **Two-level** | প্রতিটি user-এর আলাদা directory (UFD), উপরে master (MFD) | User-দের মধ্যে নাম সংঘর্ষ নেই | User নিজের file group করতে পারে না, share কঠিন |
| **Tree** | যেকোনো গভীরতার subdirectory; **absolute** (`/home/rahim/a.txt`) ও **relative** (`../a.txt`) path | Natural grouping — আধুনিক সব OS | একটি file শুধু এক জায়গায় |
| **Acyclic graph** | একই file/directory একাধিক directory থেকে **link** দিয়ে share | Sharing | একই file-এর একাধিক নাম; delete-এর সময় dangling reference সমস্যা |
| **General graph** | Cycle-ও অনুমোদিত | সবচেয়ে flexible | Search-এ অসীম loop, garbage collection লাগে — তাই সাধারণত directory-র hard link নিষিদ্ধ |

### How are directories implemented?

| পদ্ধতি | কীভাবে | সুবিধা | অসুবিধা |
|---|---|---|---|
| **Linear list** | (নাম, inode/pointer) জোড়ার একটি সাধারণ list | সহজ | File খুঁজতে **O(n)** linear search — বড় directory-তে ধীর; sorted রাখলে binary search কিন্তু insert ধীর |
| **Hash table** | নাম hash করে সরাসরি entry-তে | Lookup প্রায় **O(1)** | Collision সামলাতে হয়; fixed আকারের table ভরে গেলে বড় করা ব্যয়বহুল |

আধুনিক file system বড় directory-র জন্য tree/hash-ভিত্তিক index ব্যবহার করে — ext4 **HTree**, NTFS ও XFS **B+ tree**।

### What is mounting?

একটি file system (disk partition, USB, network share) ব্যবহারের আগে তাকে বিদ্যমান directory tree-র একটি বিন্দুতে — **mount point** — যুক্ত করতে হয়: `mount /dev/sdb1 /mnt/usb`। তারপর `/mnt/usb`-এর ভেতরে USB-র file দেখা যায়; mount point-এর আগের বিষয়বস্তু সাময়িকভাবে ঢাকা পড়ে। Linux-এ পুরো system একটি tree (`/`); Windows-এ প্রতিটি volume আলাদা drive letter (`C:`, `D:`)। স্থায়ী mount-এর তালিকা `/etc/fstab`-এ।

### What is the Virtual File System (VFS)?

**VFS** হলো kernel-এর একটি abstraction layer — সব file system-এর জন্য একই interface (`open`, `read`, `write`, `close`)। Application `read()` call করে, VFS দেখে file-টি কোন file system-এর (ext4, XFS, FAT, NFS, procfs) এবং সেই file system-এর নিজস্ব function চালায়। এটি **polymorphism-এর OS উদাহরণ** — একই call, ভিন্ন implementation। এজন্যই একই `cat` দিয়ে local file, USB, network file, এমনকি `/proc/cpuinfo` (কোনো disk-ই নেই) পড়া যায়।

---

## 64. What are the file allocation methods (contiguous, linked, indexed)?

File-এর data disk-এর কোন কোন block-এ থাকবে — তিনটি মূল পদ্ধতি:

| | **Contiguous** | **Linked** | **Indexed** |
|---|---|---|---|
| গঠন | File-এর সব block **পাশাপাশি**; directory রাখে (start, length) | প্রতিটি block-এর শেষে **পরের block-এর pointer**; directory রাখে প্রথম ও শেষ block | প্রতিটি file-এর একটি **index block** — যেখানে সব data block-এর address-এর list |
| Sequential access | দ্রুততম | ভালো | ভালো |
| Random (direct) access | **দ্রুত** — block i = start + i | **ধীর** — i-তম block-এ যেতে i বার disk read | **দ্রুত** — index থেকে সরাসরি |
| External fragmentation | **আছে** | নেই | নেই |
| File বড় হওয়া | **কঠিন** (পাশের জায়গা খালি না থাকলে সরাতে হয়) | সহজ | সহজ (index ভরলে বাড়াতে হয়) |
| Overhead | নেই | প্রতি block-এ pointer-এর জায়গা; একটি pointer নষ্ট হলে বাকি file হারায় | Index block-এর জায়গা (ছোট file-এও পুরো একটি block) |
| উদাহরণ | CD-ROM, পুরনো system; ext4-এর **extent** (start, length)-এর ধারণা | **FAT** | Unix **inode** |

**উদাহরণ (contiguous):** file `count` start = 0, length = 2 → block 0, 1; file `mail` start = 19, length = 6 → block 19–24। `mail`-এর 4th block (index 3) = 19 + 3 = **22** — এক ধাপে।

**FAT (File Allocation Table):** linked allocation-এর উন্নত রূপ — pointer-গুলো block-এর ভেতরে না রেখে disk-এর শুরুতে একটি **table**-এ রাখা, যেখানে entry i = block i-এর পরের block (শেষে EOF চিহ্ন)। Table memory-তে cache করলে random access-ও দ্রুত হয়, কারণ chain অনুসরণ RAM-এ হয়। USB/SD card-এ FAT32/exFAT এখনো চলে (FAT32-এ একটি file সর্বোচ্চ 4 GB)।

### How does the Unix inode's multi-level index work, and how large can a file be? (numerical)

ext2/ext3-এর inode-এ **15টি pointer** (classic UNIX V7 ও অনেক textbook প্রশ্নে **13টি — 10 direct + single + double + triple**; numerical-এ প্রশ্নে যতগুলো direct pointer দেওয়া থাকে সেটিই ব্যবহার করুন):

```text
inode
├─ 12টি direct pointer ──────────────────────────► data block
├─ 1টি single indirect ──► index block ──────────► data blocks
├─ 1টি double indirect ──► index ──► index ──────► data blocks
└─ 1টি triple indirect ──► index ──► index ──► index ──► data blocks
```

**উদাহরণ:** block size = 4 KB, block pointer = 4 byte → একটি index block-এ **4096 / 4 = 1024 pointer**

| অংশ | Block সংখ্যা | Data |
|---|---|---|
| 12 direct | 12 | 12 × 4 KB = **48 KB** |
| Single indirect | 1024 | 1024 × 4 KB = **4 MB** |
| Double indirect | 1024² ≈ 10⁶ | 1024² × 4 KB = **4 GB** |
| Triple indirect | 1024³ ≈ 10⁹ | 1024³ × 4 KB = **4 TB** |
| **সর্বোচ্চ file size** | | ≈ 48 KB + 4 MB + 4 GB + 4 TB ≈ **4 TB** (pointer-এর হিসাবে তাত্ত্বিক সীমা; বাস্তবে ext3 4 KB block-এ 2 TB-তে আটকে যায়, আর ext4 এই scheme-এর বদলে extent ব্যবহার করে) |

**কেন এই design:** বেশিরভাগ file ছোট — 48 KB পর্যন্ত file-এ inode থেকেই সরাসরি block পাওয়া যায় (অতিরিক্ত disk read নেই); বড় file-এর জন্য indirect স্তর। **Disk access হিসাব:** inode memory-তে থাকলে, triple-indirect অংশের একটি block পড়তে 3টি index block + 1টি data block = **4 disk read**।

---

## 65. What is an inode, and what is the difference between a hard link and a soft link?

**Inode (index node)** হলো একটি file-এর **সব metadata** রাখার structure: type, permission, owner, size, timestamp, **link count**, এবং data block-এর pointer। প্রতিটি inode-এর একটি নম্বর (`ls -i` দিয়ে দেখা যায়)।

**গুরুত্বপূর্ণ:** inode-এ **file-এর নাম থাকে না।** নাম থাকে **directory**-তে — directory আসলে একটি বিশেষ file, যার ভেতরে (নাম → inode number) জোড়ার তালিকা। এজন্যই একটি file-এর একাধিক নাম থাকতে পারে।

```text
Directory /home/rahim         Inode 5012                Data blocks
┌──────────────┬───────┐      ┌─────────────────┐
│ notes.txt    │ 5012  │ ───► │ link count = 2  │ ───► "hello world..."
│ backup.txt   │ 5012  │ ───► │ size, perm, ... │
│ short.txt    │ 7731  │      └─────────────────┘
└──────────────┴───────┘      Inode 7731 (symlink) → data: "/home/rahim/notes.txt"
```

| বিষয় | **Hard link** (`ln a b`) | **Soft / symbolic link** (`ln -s a b`) |
|---|---|---|
| কী | একই inode-এর **আরেকটি নাম** (নতুন directory entry) | একটি **আলাদা file** (নিজস্ব inode), যার content হলো target-এর **path** |
| Inode number | Original-এর **সমান** | **ভিন্ন** |
| Original মুছলে | Data **থেকে যায়** — link count 0 না হওয়া পর্যন্ত | Link **ভেঙে যায় (dangling)** — path আর কিছু নির্দেশ করে না |
| ভিন্ন file system / partition | **পারে না** (inode নম্বর শুধু নিজের FS-এ অর্থবহ) | **পারে** |
| Directory-র link | সাধারণত **নিষিদ্ধ** (cycle হতে পারত) | **পারে** |
| Link count বাড়ায়? | হ্যাঁ | না |

**`rm` আসলে কী করে:** directory থেকে নাম-entry মুছে inode-এর **link count 1 কমায়** (system call-এর নামও `unlink()`)। Data block তখনই মুক্ত হয় যখন **link count = 0 এবং কোনো process file-টি খোলা রাখেনি।** তাই কোনো process একটি বড় log file খোলা রাখা অবস্থায় `rm` করলে `df` তে জায়গা খালি দেখায় না — process বন্ধ (বা restart) করলে তবেই খালি হয় (খুঁজতে: `lsof +L1`)।

**Windows NTFS-এর সমতুল্য:** NTFS-এ inode নেই — **MFT (Master File Table)**। প্রতিটি file ও directory-র জন্য MFT-তে একটি record (সাধারণত 1 KB), যেখানে নাম, timestamp, permission ও data-র অবস্থান (**run/extent list**) থাকে; খুব ছোট file-এর data MFT record-এর ভেতরেই থাকে (**resident**)। NTFS-ও journaling file system।

**Interview point:** disk-এ জায়গা খালি থাকলেও **"No space left on device"** আসতে পারে — **inode শেষ** হয়ে গেলে (অনেক ছোট ছোট file)। দেখার command: `df -i`।

---

## 66. How does the OS manage free space, and how do file systems survive crashes (journaling)?

### What are the free-space management methods?

| পদ্ধতি | কীভাবে | সুবিধা / অসুবিধা |
|---|---|---|
| **Bit vector (bitmap)** | প্রতিটি block-এর জন্য 1 bit (1 = free, 0 = used — বা উল্টো, convention অনুযায়ী) | সহজ, পরপর free block খোঁজা দ্রুত; কিন্তু বড় disk-এ bitmap বড় |
| **Linked list** | সব free block একটি chain-এ যুক্ত | অতিরিক্ত জায়গা লাগে না; কিন্তু অনেক free block খুঁজতে ধীর traversal |
| **Grouping** | প্রথম free block-এ পরের n টি free block-এর address, তার শেষটিতে আবার পরের n টি | অনেক free block দ্রুত পাওয়া যায় |
| **Counting** | (প্রথম free block, পরপর কতগুলো) জোড়া রাখা | পরপর free block-এর ক্ষেত্রে খুব compact — ext4/XFS-এর extent-ভিত্তিক ধারণা |

**Bitmap numerical:** 1 TB disk, 4 KB block → block সংখ্যা = 2⁴⁰ / 2¹² = **2²⁸** → bitmap = 2²⁸ bit = 2²⁵ byte = **32 MB**। Block বড় (বা cluster) করলে bitmap ছোট হয়।

### How is a file system laid out on disk?

```text
| Boot block | Superblock | Free-space bitmap | Inode table | Data blocks ...... |
```

* **Boot block:** partition-এর শুরুতে — এই partition থেকে OS boot করার code (না থাকলে খালি)।
* **Superblock:** পুরো file system-এর তথ্য — block size, মোট block ও inode সংখ্যা, free block/inode সংখ্যা, mount count, file system type-এর **magic number**। এটি নষ্ট হলে পুরো file system অচল, তাই ext4 এর **একাধিক backup copy** রাখে। (Windows-এ সমতুল্য: **volume boot record** ও MFT।)
* **Free-space bitmap:** কোন block ও inode খালি (block bitmap ও inode bitmap)।
* **Inode table:** সব inode — file system তৈরির সময়ই inode-এর সংখ্যা নির্দিষ্ট হয় (তাই inode শেষ হতে পারে)।
* **Data blocks:** file ও directory-র আসল content।

ext4 disk-কে কয়েকটি **block group**-এ ভাগ করে, প্রতিটিতে নিজস্ব bitmap ও inode table — একটি file-এর inode ও data কাছাকাছি রাখে, ফলে seek কমে।


### What is journaling, and why is it needed?

একটি file-এ লেখা আসলে কয়েকটি আলাদা disk write — data block, inode (size), bitmap (block used)। মাঝপথে **power চলে গেলে** file system **inconsistent** থাকে (যেমন bitmap বলছে block ব্যবহৃত, কিন্তু কোনো inode তাকে নির্দেশ করছে না — জায়গা হারায়; বা উল্টো — দুটি file একই block পায়)।

* **পুরনো সমাধান — `fsck`:** boot-এর সময় পুরো disk scan করে অসামঞ্জস্য ঠিক করা — বড় disk-এ **ঘণ্টা লাগে**।
* **Journaling (write-ahead logging):**
  1. পরিবর্তনগুলো আগে disk-এর একটি বিশেষ এলাকায় — **journal (log)** — একটি **transaction** হিসেবে লেখা হয়, শেষে **commit** চিহ্ন।
  2. তারপর আসল জায়গায় লেখা হয় (**checkpoint**)।
  3. Crash-এর পর শুধু journal দেখা হয়: commit হওয়া transaction **replay** হয়, commit না হওয়াগুলো বাদ — কয়েক সেকেন্ডে recovery, পুরো disk scan লাগে না।
* **Journaling mode (ext4):** **journal** (data + metadata দুটোই journal-এ — সবচেয়ে নিরাপদ, ধীর), **ordered** (default — শুধু metadata journal-এ, কিন্তু data আগে disk-এ লেখা নিশ্চিত করা হয়), **writeback** (শুধু metadata; দ্রুত, কিন্তু crash-এ file-এ পুরনো আবর্জনা data দেখা যেতে পারে)।
* **Copy-on-write file system (ZFS, Btrfs, APFS):** কখনো পুরনো data overwrite করে না — নতুন জায়গায় লিখে শেষে একটি pointer atomically বদলায়; ফলে সবসময় consistent এবং **snapshot** প্রায় বিনামূল্যে।

Database-এর **WAL (write-ahead log)** ঠিক একই ধারণা — durability ও crash recovery।

### What are the page cache and fsync?

`write()` সাধারণত data disk-এ নয়, **page cache** (RAM)-এ লিখে সাথে সাথে ফেরে; kernel পরে disk-এ flush করে (Linux-এ flusher প্রতি ~5 s জাগে এবং ~30 s-এর বেশি পুরনো dirty data লেখে) — একে **write-back** বলে। এতে write দ্রুত, কিন্তু flush-এর আগে power গেলে data হারায়। **`fsync(fd)`** জোর করে ওই file-এর data disk-এ পৌঁছানো পর্যন্ত অপেক্ষা করে — database প্রতিটি commit-এ এটি করে (তাই commit তুলনামূলক ধীর)। Read-এর ক্ষেত্রেও page cache কাজ করে — একই file দ্বিতীয়বার পড়া অনেক দ্রুত (Linux-এ `free`-এর "buff/cache" অংশ)।

---

## 67. What are the different I/O models (blocking, non-blocking, multiplexing with select/poll/epoll, async)?

Backend interview-এর অন্যতম প্রিয় প্রশ্ন — Node.js, Nginx, Redis কেন এত connection সামলাতে পারে, তার উত্তর এখানে।

| Model | `read()` call-এ কী হয় | উদাহরণ |
|---|---|---|
| **Blocking I/O** | Data না আসা পর্যন্ত thread **ঘুমিয়ে থাকে** | সাধারণ `read()`; thread-per-connection server (পুরনো Apache, সাধারণ Java servlet) |
| **Non-blocking I/O** | Data না থাকলে সাথে সাথে `EAGAIN` দিয়ে ফেরে; thread-কে বারবার চেষ্টা করতে হয় (polling — CPU নষ্ট) | `O_NONBLOCK` flag |
| **I/O multiplexing** | একটি thread **অনেকগুলো fd একসাথে** নজরে রাখে; কোনোটি প্রস্তুত হলে kernel জানায় | `select`, `poll`, `epoll` (Linux), `kqueue` (BSD/macOS) |
| **Signal-driven I/O** | Data প্রস্তুত হলে kernel `SIGIO` পাঠায় | কম ব্যবহৃত |
| **Asynchronous I/O** | Operation শুরু করে সাথে সাথে ফেরে; **পুরো I/O (copy সহ) শেষ হলে** জানানো হয় | Linux `io_uring`, Windows IOCP |

**Synchronous বনাম asynchronous-এর আসল পার্থক্য:** প্রথম চারটিতেই শেষ ধাপে data kernel থেকে user buffer-এ copy করার সময় thread অপেক্ষা করে — তাই সেগুলো technically synchronous। শুধু async I/O-তে copy-ও kernel করে দেয়।

### Why is epoll better than select and poll?

| | `select` | `poll` | `epoll` |
|---|---|---|---|
| fd সংখ্যার সীমা | fd-এর **মান (value)** 1024-এর কম হতে হবে (`FD_SETSIZE`) — fd 1500 একটিমাত্র হলেও `select` চলবে না | সীমাহীন | সীমাহীন |
| প্রতি call-এ | পুরো fd set user → kernel copy | পুরো array copy | Interest list **একবার** register; শুধু প্রস্তুত fd ফেরত |
| প্রস্তুত fd খুঁজতে | **O(n)** — সবগুলো scan | **O(n)** | **O(প্রস্তুত fd সংখ্যা)** |
| 10,000 connection-এ 10টি active | 10,000 scan | 10,000 scan | শুধু 10টি |

```c
int ep = epoll_create1(0);
struct epoll_event ev = { .events = EPOLLIN, .data.fd = listen_fd };
epoll_ctl(ep, EPOLL_CTL_ADD, listen_fd, &ev);        // একবার register

struct epoll_event ready[64];
while (1) {
    int n = epoll_wait(ep, ready, 64, -1);           // প্রস্তুত না হওয়া পর্যন্ত block
    for (int i = 0; i < n; i++)
        handle(ready[i].data.fd);                     // listen_fd হলে accept() করে নতুন client fd-কেও epoll_ctl(ADD) করতে হয়; client fd হলে data পড়ুন
}
```

**Event loop:** Node.js (libuv), Nginx, Redis — একটি (বা অল্প কয়েকটি) thread epoll-এর ওপর loop চালায়; প্রতিটি connection-এর জন্য thread লাগে না, তাই এক machine-এ হাজার হাজার connection (**C10K problem**-এর সমাধান)। শর্ত: event handler-এ **কখনো blocking কাজ বা ভারী computation নয়** — করলে পুরো loop আটকে যায় (Node.js-এ CPU-heavy কাজ worker thread-এ পাঠাতে হয়)।

**Level-triggered বনাম edge-triggered (epoll):** **level-triggered** (default) — fd-তে data থাকা পর্যন্ত বারবার জানায়; **edge-triggered** (`EPOLLET`) — শুধু অবস্থা বদলালে একবার জানায়, তাই সব data একবারে (`EAGAIN` পর্যন্ত) পড়ে ফেলতে হয়, নাহলে বাকি data আটকে থাকে।

### What are buffering, caching, and spooling?

| Technique | উদ্দেশ্য | উদাহরণ |
|---|---|---|
| **Buffering** | দুই পক্ষের **speed বা transfer size-এর পার্থক্য** সামলানো; data সাময়িকভাবে রাখা | Network packet জমিয়ে একসাথে লেখা; `printf`-এর stdout buffer; **double buffering** — একটি buffer ভরার সময় অন্যটি খালি হয় |
| **Caching** | ধীর storage-এর data-র **একটি copy** দ্রুত memory-তে, বারবার ব্যবহারের জন্য | Page cache, CPU cache — buffer-এ data-র **একমাত্র** copy থাকতে পারে, cache-এ সবসময় মূলটির **copy** |
| **Spooling** | একসাথে একটির বেশি কাজ নিতে পারে না এমন device-এর জন্য কাজ **queue করে রাখা** | Printer queue — একাধিক process "একসাথে" print করে, আসলে job একে একে যায় |

**Zero-copy (`sendfile`):** file থেকে socket-এ পাঠাতে সাধারণ পথ `read()` + `write()` — data kernel → user → kernel, দুটি অপ্রয়োজনীয় copy। `sendfile()` data সরাসরি page cache থেকে socket-এ দেয় — Nginx static file ও Kafka এভাবে দ্রুত।
