---
sidebar_position: 1
title: 'Application Protocols, Ports & Tools'
---

## 108. What are port numbers, and which well-known ports must you memorize?

Port হলো 16-bit number (0–65535) যা একই host-এর ভেতরে কোন application/process data পাবে তা চিহ্নিত করে। IP address host খুঁজে দেয়, port খুঁজে দেয় process। একটি connection চিহ্নিত হয় **5-tuple** দিয়ে: (protocol, src IP, src port, dst IP, dst port)। TCP ও UDP-র port space আলাদা — TCP 53 আর UDP 53 দুটো ভিন্ন endpoint।

### What are the three port ranges?

| Range | নাম | কে assign করে / ব্যবহার |
| --- | --- | --- |
| 0–1023 | Well-known (system) ports | IANA; standard server service (22, 80, 443)। Unix-এ bind করতে root/`CAP_NET_BIND_SERVICE` লাগে |
| 1024–49151 | Registered (user) ports | IANA-তে registered vendor service (3306, 3389, 5432) |
| 49152–65535 | Dynamic / private / ephemeral | Client-side temporary source port, OS automatic দেয় |

- IANA-recommended ephemeral range 49152–65535; Windows (Vista+) এটাই ব্যবহার করে।
- Linux default ephemeral range **32768–60999** (`/proc/sys/net/ipv4/ip_local_port_range`)।
- Client browser `192.168.1.5:51234 → 93.184.216.34:443` — server port fixed (443), client port ephemeral।

**Exam trap:** Registered range শেষ 49151, dynamic শুরু 49152 — "1024–65535 সব ephemeral" লেখা option ভুল। Port field 16-bit, তাই max 65535 (65536 নয়)।

### Which protocols use which ports?

| Protocol | Port(s) | TCP/UDP | Purpose |
| --- | --- | --- | --- |
| FTP | 20 (data, active), 21 (control) | TCP | File transfer |
| SSH / SFTP / SCP | 22 | TCP | Encrypted remote shell, secure file transfer |
| Telnet | 23 | TCP | Plaintext remote terminal |
| SMTP | 25 (relay), 587 (submission), 465 (SMTPS, implicit TLS) | TCP | Mail send/relay |
| DNS | 53 | UDP (query), TCP (zone transfer, large response) | Name resolution |
| DHCP | 67 (server), 68 (client) | UDP | Automatic IP config |
| TFTP | 69 | UDP | Trivial file transfer, no auth |
| HTTP | 80 | TCP (HTTP/3 → UDP 443) | Web |
| Kerberos | 88 | TCP/UDP | Authentication ticket |
| POP3 / POP3S | 110 / 995 | TCP | Mail retrieve (download) |
| NTP | 123 | UDP | Time sync |
| NetBIOS | 137 (name), 138 (datagram), 139 (session) | 137/138 UDP, 139 TCP | Legacy Windows naming/file share |
| IMAP / IMAPS | 143 / 993 | TCP | Mail retrieve (server sync) |
| SNMP | 161 (agent query), 162 (trap) | UDP | Network device monitoring |
| BGP | 179 | TCP | Inter-AS routing |
| LDAP / LDAPS | 389 / 636 | TCP (LDAP UDP-ও) | Directory service |
| HTTPS | 443 | TCP (HTTP/3 → UDP) | HTTP over TLS |
| SMB | 445 | TCP | Windows file/printer share (direct over TCP) |
| Syslog | 514 | UDP (TLS: 6514 TCP) | Log forwarding |
| RIP | 520 | UDP | Distance-vector routing |
| DoT (DNS over TLS) | 853 | TCP | Encrypted DNS |
| FTPS (implicit) | 989 (data), 990 (control) | TCP | FTP over TLS |
| MS-SQL Server | 1433 | TCP | Database |
| MySQL | 3306 | TCP | Database |
| RDP | 3389 | TCP (UDP-ও) | Windows Remote Desktop |
| PostgreSQL | 5432 | TCP | Database |

আরও কয়েকটি: NFS 2049, SIP 5060 (TLS 5061), VNC 5900, HTTP-alt 8080, LDAP Global Catalog 3268, Redis 6379, MongoDB 27017।

**Memorize tips:** 20-21-22-23-25 পরপর (FTP, FTP, SSH, Telnet, SMTP); "secure version = বড় number": POP3 110→995, IMAP 143→993, LDAP 389→636, HTTP 80→443; DHCP 67/68 আর TFTP 69 পাশাপাশি; SNMP 161 "query", 162 "trap"; DB: 1433 (MS), 3306 (My), 5432 (Postgres)।

**Exam trap:** SFTP = 22 (SSH-এর ভেতরে), FTPS = 990/21 (FTP + TLS) — উল্টো লিখলে ভুল। SNMP trap 162, query 161। POP3 = 110/995, IMAP = 143/993 — 993/995 swap করা option সবচেয়ে common ফাঁদ। DNS শুধু UDP নয়, TCP 53-ও ব্যবহার করে। Kerberos 88, HTTP 80 — গুলিয়ে ফেলবেন না।

---

## 109. How does email work with SMTP?

### What are MUA, MTA and MDA?

| Component | কাজ | উদাহরণ |
| --- | --- | --- |
| MUA (Mail User Agent) | User-এর mail client; লেখা/পড়া | Outlook, Thunderbird, Gmail app |
| MSA (Submission Agent) | MUA থেকে mail গ্রহণ (port 587, auth সহ) | Postfix submission service |
| MTA (Mail Transfer Agent) | Server-to-server relay (port 25) | Postfix, Sendmail, Exim, Exchange |
| MDA (Mail Delivery Agent) | Recipient mailbox-এ জমা রাখা | Dovecot LDA, Procmail |

```mermaid
flowchart LR
  A[Sender MUA] -->|SMTP 587| B[Sender MTA]
  B -->|DNS MX lookup| D[(DNS)]
  B -->|SMTP 25| C[Recipient MTA]
  C --> E[MDA → Mailbox]
  E -->|IMAP 993 / POP3 995| F[Recipient MUA]
```

- SMTP একটি **push** protocol — sender mail ঠেলে দেয়। Mail **retrieve** (pull) করে POP3/IMAP।
- Recipient domain-এর mail server খুঁজতে MTA DNS **MX record** query করে (বিস্তারিত: DNS Internals chapter)।
- SMTP text-based, command-response; reply code 3-digit (220 ready, 250 OK, 354 start mail input, 550 mailbox unavailable)।

### What does an SMTP session look like?

```text
S: 220 mail.example.com ESMTP
C: EHLO client.example.org        (HELO = original; EHLO = Extended SMTP, features list পায়)
S: 250-STARTTLS / 250 AUTH LOGIN PLAIN
C: MAIL FROM:<alice@example.org>   (envelope sender)
S: 250 OK
C: RCPT TO:<bob@example.com>       (envelope recipient; একাধিকবার দেওয়া যায়)
S: 250 OK
C: DATA
S: 354 End data with <CR><LF>.<CR><LF>
C: Subject: Hi ... (headers + body)
C: .                               (একা একটি dot = message শেষ)
S: 250 Queued
C: QUIT
```

- Envelope (`MAIL FROM`/`RCPT TO`) আর header-এর `From:`/`To:` আলাদা — এ কারণেই spoofing সম্ভব।
- Port 25 = MTA-to-MTA relay (অনেক ISP outbound 25 block করে); 587 = client submission + STARTTLS; 465 = implicit TLS (RFC 8314 অনুযায়ী আবার submission-এর জন্য বৈধ)।

**Exam trap:** SMTP শুধু **send/relay** করে; mail **receive/read** করতে client POP3/IMAP ব্যবহার করে। "SMTP = pull protocol" ভুল। HELO/EHLO-র পার্থক্য: EHLO extension (STARTTLS, AUTH, SIZE) negotiate করে।

---

## 110. How do POP3 and IMAP differ, and what are MIME, SPF, DKIM and DMARC?

### POP3 vs IMAP

| বিষয় | POP3 | IMAP |
| --- | --- | --- |
| Port (plain / TLS) | 110 / 995 | 143 / 993 |
| Model | Download-and-delete (default) | Server-side sync; mail server-এ থাকে |
| Multiple device | দুর্বল — এক device-এ নামালে অন্যটিতে নেই | ভালো — সব device একই state দেখে |
| Folder / flag (read, starred) | Server-এ নেই | Server-এ sync হয় |
| Partial fetch | পুরো message | শুধু header বা নির্দিষ্ট part আনা যায় |
| Server storage | কম লাগে | বেশি লাগে |
| Offline | ভালো (local copy) | Cache থাকলে চলে |

**Exam trap:** POP3-এ "leave a copy on server" option থাকলেও protocol-এর মূল design download-and-delete; multi-device sync-এর উত্তর সবসময় IMAP। POP3 version 3, IMAP version 4 (IMAP4rev1/rev2)।

### What is MIME?

- মূল SMTP/RFC 5322 message শুধু 7-bit ASCII text বহন করে। **MIME** (Multipurpose Internet Mail Extensions) header যোগ করে non-ASCII text, attachment, image, multipart message সম্ভব করে।
- মূল header: `MIME-Version`, `Content-Type` (যেমন `text/html`, `multipart/mixed`, `image/png`), `Content-Transfer-Encoding` (`base64`, `quoted-printable`)।
- Binary attachment base64-এ encode হয় → size প্রায় 33% বাড়ে।
- HTTP-ও একই MIME type (`Content-Type`) ব্যবহার করে।

### What is webmail?

Browser-ভিত্তিক MUA (Gmail web, Outlook web)। User ↔ webmail server HTTPS; webmail server ↔ অন্য mail server SMTP। অর্থাৎ user-এর browser নিজে SMTP/IMAP চালায় না।

### SPF, DKIM, DMARC in one line each

- **SPF:** Domain-এর DNS TXT record-এ লেখা থাকে কোন IP/server ওই domain থেকে mail পাঠাতে authorized (envelope sender যাচাই)।
- **DKIM:** Sending server message-এ digital signature (`DKIM-Signature` header) যোগ করে; public key DNS-এ থাকে, receiver signature verify করে → content tamper হয়নি ও domain authentic।
- **DMARC:** SPF/DKIM result-কে `From:` domain-এর সাথে align করে policy দেয় (`p=none`/`quarantine`/`reject`) এবং report পাঠানোর ঠিকানা দেয়।

**Exam trap:** তিনটিই DNS TXT record-এ publish হয়, কিন্তু encryption করে না — এরা anti-spoofing/authentication। Mail encryption-এর জন্য TLS (transport) বা S/MIME/PGP (end-to-end)।

---

## 111. How do FTP, TFTP, SFTP, FTPS and SCP transfer files?

### Why does FTP use two connections?

- **Control connection:** TCP 21, পুরো session জুড়ে থাকে; command (`USER`, `PASS`, `LIST`, `RETR`, `STOR`, `PORT`, `PASV`) ও reply যায়। FTP একে **out-of-band control** বলে।
- **Data connection:** প্রতিটি file transfer বা directory listing-এর জন্য নতুন TCP connection খোলে, transfer শেষে বন্ধ।
- Username/password ও data সবই **plaintext** — sniffer দিয়ে পড়া যায়।

### Active vs passive mode

| বিষয় | Active (PORT) | Passive (PASV / EPSV) |
| --- | --- | --- |
| Data connection কে খোলে | **Server** client-এ connect করে | **Client** server-এ connect করে |
| Server-side port | 20 (source) | Server-এর দেওয়া random high port |
| Client-side port | Client-এর বলা high port (`PORT` command) | Client-এর ephemeral port |
| NAT/firewall | Client-এর firewall/NAT incoming connection block করে → fail | Client-friendly; server-এ port range খোলা রাখতে হয় |
| আজকের default | পুরনো | Browser ও বেশিরভাগ client |

```mermaid
sequenceDiagram
  participant C as Client
  participant S as Server
  Note over C,S: Active mode
  C->>S: control: connect :21, PORT 192.168.1.5,195,80
  S->>C: data: from :20 to client :50000
  Note over C,S: Passive mode
  C->>S: control: PASV
  S-->>C: 227 Entering Passive Mode (ip, port)
  C->>S: data: client connects to server high port
```

- `PORT h1,h2,h3,h4,p1,p2` → port = p1×256 + p2। উদাহরণ: 195,80 → 195×256 + 80 = **50000**।
- **ASCII mode:** text file, line ending (CRLF ↔ LF) convert করে। **Binary (image) mode:** byte-for-byte copy; exe, zip, image-এর জন্য বাধ্যতামূলক — ASCII mode-এ binary পাঠালে file corrupt হয়।

**Exam trap:** Active mode-এ **server** data connection initiate করে (port 20 থেকে) — "client সবসময় connect করে" ভুল। Port 20 শুধু active mode-এ ব্যবহৃত হয়। FTP stateful, এবং control/data আলাদা connection বলে firewall-এ FTP helper (ALG) লাগে।

### What is TFTP?

- **UDP 69**, কোনো authentication, directory listing বা encryption নেই; শুধু read (RRQ) / write (WRQ)।
- Stop-and-wait: 512-byte block, প্রতি block-এর ACK; timeout হলে retransmit (reliability application-এ)।
- ব্যবহার: PXE network boot, router/switch-এ firmware/IOS image ও config backup/restore, VoIP phone provisioning।

**Exam trap:** TFTP UDP-তে, FTP TCP-তে। "Trivial" = কোনো login নেই — তাই internet-এ expose করা নিরাপদ নয়।

### SFTP vs FTPS vs SCP

| বিষয় | SFTP | FTPS | SCP |
| --- | --- | --- | --- |
| পূর্ণ নাম | SSH File Transfer Protocol | FTP over TLS/SSL | Secure Copy |
| ভিত্তি | SSH subsystem (FTP-র সাথে সম্পর্ক নেই) | পুরনো FTP + TLS | SSH (rcp-এর মতো) |
| Port | 22 | Explicit: 21 + `AUTH TLS`; Implicit: 990 (data 989) | 22 |
| Connection | একটিই | Control + data (দুটি) — firewall ঝামেলা থাকে | একটিই |
| Features | Resume, listing, rename, delete, permission | FTP-র সব command | শুধু copy (listing/resume নেই) |
| Auth | Password / SSH key | Password / X.509 certificate | Password / SSH key |

```bash
sftp user@server            # interactive: ls, get, put
scp file.txt user@server:/tmp/
scp -P 2222 user@server:/var/log/app.log .   # scp-তে port = capital -P
```

**Exam trap:** SFTP ≠ "FTP over SSH" tunneling, এটি সম্পূর্ণ আলাদা protocol। FTPS = FTP + TLS। `scp`-এ port flag `-P` (capital), `ssh`-এ `-p` (small)। নতুন OpenSSH (9.0+) `scp` command ভেতরে SFTP protocol ব্যবহার করে।

---

## 112. How do Telnet and SSH differ for remote access, and what are RDP and VNC?

### Telnet vs SSH

| বিষয় | Telnet | SSH |
| --- | --- | --- |
| Port | TCP 23 | TCP 22 |
| Encryption | নেই — password সহ সব plaintext | পুরো session encrypted |
| Authentication | Password (plaintext) | Password, public key, certificate, MFA |
| Server identity | যাচাই নেই | Host key দিয়ে যাচাই (`known_hosts`) |
| Integrity | নেই | MAC দিয়ে tamper detection |
| Extra | — | Port forwarding, SFTP/SCP, X11 forwarding, agent forwarding |
| আজকের ব্যবহার | Legacy device, port-test | Linux/network device administration-এর standard |

- Telnet terminal-কে **NVT (Network Virtual Terminal)** হিসেবে model করে, option negotiation (`IAC` byte) করে।
- SSH-2 তিন layer: Transport (key exchange, encryption, server auth) → User Authentication → Connection (multiple channel multiplex)।

**Exam trap:** Telnet ও SSH দুটোই TCP। Wireshark-এ Telnet capture করলে password পড়া যায় — "Telnet encrypts with SSL" ভুল option। SSH-1 broken; SSH-2 ব্যবহার করতে হয়।

### How does key-based SSH authentication work?

```bash
ssh-keygen -t ed25519              # ~/.ssh/id_ed25519 (private) + .pub (public)
ssh-copy-id user@server            # public key → server-এর ~/.ssh/authorized_keys
ssh user@server                    # এখন password ছাড়া login
ssh -p 2222 -i ~/.ssh/id_ed25519 user@server
```

- Server challenge পাঠায়, client private key দিয়ে sign করে, server `authorized_keys`-এর public key দিয়ে verify করে। Private key কখনো network-এ যায় না।
- **`~/.ssh/known_hosts`** (client-এ): আগে দেখা server-এর host public key। প্রথমবার fingerprint দেখিয়ে accept চায় (TOFU — trust on first use); পরে key বদলালে "REMOTE HOST IDENTIFICATION HAS CHANGED" warning → সম্ভাব্য MITM।
- **`~/.ssh/authorized_keys`** (server-এ): যেসব client public key login করতে পারবে।

**Exam trap:** `known_hosts` = server-এর key, client-এ থাকে; `authorized_keys` = client-এর key, server-এ থাকে। দুটো উল্টে দেওয়া common ভুল।

### What are SSH local, remote and dynamic port forwarding?

| Type | Flag | কী করে | ব্যবহার |
| --- | --- | --- | --- |
| Local | `-L` | Local port → SSH server হয়ে → remote destination | Remote private DB localhost থেকে access |
| Remote (reverse) | `-R` | SSH server-এর port → client হয়ে → client-side destination | NAT-এর পেছনের local service বাইরে expose |
| Dynamic | `-D` | Local SOCKS proxy; destination dynamic | Browser traffic SSH tunnel দিয়ে পাঠানো |

```bash
ssh -L 8080:db.internal:5432 user@bastion   # localhost:8080 → db.internal:5432
ssh -R 9000:localhost:3000 user@public-vps  # vps:9000 → আমার localhost:3000
ssh -D 1080 user@server                     # SOCKS5 proxy at localhost:1080
```

**Exam trap:** `-D` = **SOCKS proxy** (dynamic), `-L` = local, `-R` = remote/reverse। Tunnel-এর ভেতরের traffic শুধু client ↔ SSH server পর্যন্ত encrypted; SSH server → final destination অংশটি সাধারণ traffic।

### Why is Telnet still used as a port-test tool?

Telnet client যেকোনো TCP port-এ raw connection খুলতে পারে, তাই "এই port খোলা কি না" দ্রুত দেখা যায় ও text protocol (SMTP, HTTP) হাতে চালানো যায়।

```bash
telnet mail.example.com 25     # "220 ..." banner এলে port open
telnet 10.0.0.5 3306           # "Connected" = open; "Connection refused" = closed; timeout = filtered/firewall
```

- Windows-এ Telnet client default-এ install থাকে না ("Turn Windows features on"); বিকল্প PowerShell `Test-NetConnection host -Port 443`।
- সীমাবদ্ধতা: শুধু TCP, শুধু client (listen করতে পারে না), কোনো scan নেই — এগুলোর জন্য netcat।

**Exam trap:** "Connection refused" = host reachable কিন্তু port closed (RST এসেছে); দীর্ঘ timeout = firewall packet drop করছে।

### What are RDP and VNC?

| বিষয় | RDP | VNC |
| --- | --- | --- |
| Port | TCP/UDP 3389 | TCP 5900 (+ display number: :1 → 5901) |
| Protocol | Microsoft Remote Desktop Protocol | RFB (Remote Framebuffer) |
| Approach | Drawing command/graphics primitive পাঠায়, নতুন session তৈরি করে | Screen pixel (framebuffer) পাঠায়, existing desktop share করে |
| Platform | মূলত Windows (client সব OS-এ) | Cross-platform |
| Security | TLS, NLA (Network Level Authentication) | মূল protocol দুর্বল; SSH tunnel/VPN দিয়ে চালানো উচিত |

**Exam trap:** RDP = 3389, VNC = 5900। SSH CLI remote access দেয়, RDP/VNC GUI remote access দেয়।

---

## 113. Which other application services should you know (DHCP, LDAP, SMB/NFS, NTP, SIP/RTP)?

### DHCP (DORA) in brief

1. **Discover:** client UDP 68 → broadcast 255.255.255.255:67।
2. **Offer:** server IP, mask, gateway, DNS, lease time প্রস্তাব করে; **Request:** client নির্দিষ্ট offer চায়।
3. **Acknowledge:** server confirm করে; lease-এর 50% (T1) সময়ে renew চেষ্টা করে।

(বিস্তারিত: IP Addressing & Subnetting chapter)

**Exam trap:** DHCP server port 67, client port 68, transport UDP — TCP নয়। অন্য subnet-এর server-এর জন্য router-এ DHCP relay (`ip helper-address`) লাগে।

### LDAP and Active Directory

- **LDAP** (389, LDAPS 636): hierarchical directory (user, group, computer) query/modify করার protocol। Entry চেনা যায় **DN** দিয়ে, যেমন `cn=Alice,ou=Staff,dc=corp,dc=com`।
- **Active Directory (AD):** Microsoft-এর directory service; ভেতরে LDAP (directory query), **Kerberos** (88, authentication), **DNS** (domain controller খোঁজা, SRV record) ব্যবহার করে। Server = Domain Controller। Global Catalog port 3268।
- Open-source বিকল্প: OpenLDAP, FreeIPA।

**Exam trap:** AD-এর authentication protocol Kerberos (NTLM legacy fallback); LDAP মূলত directory lookup। LDAP-এর secure version LDAPS 636 অথবা 389-এর ওপর StartTLS।

### SMB vs NFS

| বিষয় | SMB / CIFS | NFS |
| --- | --- | --- |
| মূল ecosystem | Windows (Linux-এ Samba) | Unix/Linux |
| Port | TCP 445 (legacy NetBIOS 139) | TCP/UDP 2049 |
| Authentication | User-based (NTLM/Kerberos) | Traditionally host/UID-based (NFSv4-এ Kerberos) |
| Feature | File + printer share, named pipes | File share (mount) |
| Security note | SMBv1 অনিরাপদ (WannaCry/EternalBlue) | v3 stateless, v4 stateful |

**Exam trap:** SMB direct = 445, NetBIOS-over-TCP = 139 — দুটোই SMB-র সাথে জড়িত। WannaCry SMBv1-এর দুর্বলতা exploit করেছিল।

### NTP, SIP and RTP

- **NTP** (UDP 123): stratum hierarchy (stratum 0 = atomic/GPS clock, stratum 1 = সরাসরি সংযুক্ত server) দিয়ে clock sync; Kerberos ও log correlation-এর জন্য জরুরি (বিস্তারিত: Network Management & Automation chapter)।
- **SIP** (5060 UDP/TCP, 5061 TLS): VoIP call setup/teardown-এর signaling; **RTP** (সাধারণত dynamic UDP port) আসল voice/video media বহন করে, RTCP quality report দেয়।

**Exam trap:** SIP call setup করে, voice বহন করে না — media বহন করে RTP। NTP UDP, TCP নয়।

---

## 114. How do ping and traceroute work?

### Diagnostic tools at a glance

| Tool | কাজ | Protocol / নোট |
| --- | --- | --- |
| `ping` | Reachability + RTT | ICMP Echo Request (type 8) / Reply (type 0) |
| `traceroute` (Linux/macOS) | Path-এর প্রতিটি hop | Default UDP (high port 33434+); `-I` ICMP, `-T` TCP |
| `tracert` (Windows) | Path-এর প্রতিটি hop | ICMP Echo |
| `mtr` | ping + traceroute live, প্রতি hop-এ loss % | Linux |
| `pathping` | tracert + প্রতি hop-এ দীর্ঘ সময় ping, loss stats | Windows |
| `nslookup` / `dig` / `host` | DNS query | UDP/TCP 53 |
| `ipconfig` / `ifconfig` / `ip` | Interface IP config | Windows / legacy Linux / modern Linux |
| `netstat` / `ss` | Socket, listening port, connection | `ss` নতুন ও দ্রুত |
| `arp -a` | ARP cache (IP → MAC) | Local LAN |
| `route` / `ip route` | Routing table | — |
| `curl` / `wget` | HTTP/FTP request, download | Application layer |
| `whois` | Domain/IP registration owner | TCP 43 |
| `iperf3` | Throughput/bandwidth measurement | Client-server |

### What does ping tell you?

- Source ICMP **Echo Request** পাঠায়, target **Echo Reply** দেয়; output-এ RTT (time=ms), TTL ও packet loss।
- Reply-এর TTL দেখে hop আন্দাজ করা যায়: default initial TTL সাধারণত Linux 64, Windows 128, অনেক network device 255 — reply-এ TTL=117 মানে সম্ভবত Windows host, 128−117 = 11 hop দূরে।

```bash
ping -c 4 8.8.8.8          # Linux: 4টি packet (default: চলতেই থাকে, Ctrl+C)
ping -t 8.8.8.8            # Windows: continuous (default: 4টি); -n 10 = 10টি
ping -s 1472 -M do 8.8.8.8 # Linux: DF bit set করে path MTU test (1472 + 8 ICMP + 20 IP = 1500)
```

**Exam trap:** Windows-এ `-t` = continuous ping, কিন্তু Linux-এ `-t` = TTL set করা; Linux-এ count `-c`, Windows-এ `-n`। Ping fail মানেই host down নয় — firewall ICMP block করতে পারে। Ping কোনো port ব্যবহার করে না (ICMP-র port নেই)।

### How does traceroute discover the path?

1. TTL=1 দিয়ে probe পাঠায় → প্রথম router TTL 0 করে packet drop করে, ফেরত পাঠায় **ICMP Time Exceeded** (type 11) → hop 1-এর IP ও RTT জানা গেল।
2. TTL=2, 3, … বাড়াতে থাকে; প্রতি hop-এ সাধারণত 3টি probe (তাই 3টি time column)।
3. Destination-এ পৌঁছালে: UDP probe হলে **ICMP Port Unreachable** (type 3, code 3) আসে (কারণ high port-এ কেউ listen করে না); ICMP probe হলে **Echo Reply** — এতেই থামে।

```bash
traceroute google.com        # Linux: UDP probe
traceroute -I google.com     # ICMP Echo probe
traceroute -T -p 443 host    # TCP SYN probe (firewall পার হতে সুবিধা)
tracert google.com           # Windows: ICMP
mtr google.com               # live per-hop loss/latency
pathping google.com          # Windows: hop list + per-hop loss (কয়েক মিনিট লাগে)
```

- `* * *` = ওই hop reply দেয়নি (ICMP rate-limit/block) — মানেই path ভাঙা নয়।
- Default max hop: 30।

**Exam trap:** Linux `traceroute` default **UDP**, Windows `tracert` **ICMP** — "দুটোই ICMP" ভুল। Traceroute কাজ করে **TTL expiry → ICMP Time Exceeded** দিয়ে, record-route option দিয়ে নয়। IPv6-এ TTL-এর নাম Hop Limit।

---

## 115. Which CLI tools check DNS, interfaces, connections and throughput?

### nslookup vs dig vs host

```bash
nslookup example.com              # Windows + Linux; interactive mode-ও আছে
nslookup -type=MX gmail.com
dig example.com A                 # Linux/macOS; বিস্তারিত (HEADER, QUESTION, ANSWER, flags)
dig @1.1.1.1 example.com MX +short
dig +trace example.com            # root → TLD → authoritative পুরো chain
dig -x 8.8.8.8                    # reverse lookup (PTR)
host example.com                  # সবচেয়ে সংক্ষিপ্ত output
```

**Exam trap:** `dig` (BIND utils) Windows-এ default থাকে না; Windows-এর built-in DNS tool `nslookup` (PowerShell-এ `Resolve-DnsName`)। `ping` বা `tracert` দিয়ে DNS record type দেখা যায় না।

### ipconfig vs ifconfig vs ip

| কাজ | Windows | Linux (legacy net-tools) | Linux (modern iproute2) |
| --- | --- | --- | --- |
| IP দেখা | `ipconfig` | `ifconfig` | `ip addr` (`ip a`) |
| বিস্তারিত (MAC, DNS, DHCP lease) | `ipconfig /all` | `ifconfig -a` | `ip addr show`, `resolvectl` |
| DHCP lease ছাড়া / নতুন নেওয়া | `ipconfig /release`, `/renew` | `dhclient -r`, `dhclient` | — |
| DNS cache | `ipconfig /displaydns`, `/flushdns` | `resolvectl flush-caches` | — |
| Routing table | `route print` | `route -n` | `ip route` (`ip r`) |
| ARP/neighbor | `arp -a` | `arp -n` | `ip neigh` |
| Interface up/down | `netsh interface ...` | `ifconfig eth0 down` | `ip link set eth0 down` |

**Exam trap:** `ipconfig` Windows, `ifconfig` Linux/Unix — অক্ষর একটি আলাদা, MCQ-তে প্রায়ই ঘুরিয়ে দেয়। `ifconfig` deprecated, এর replacement `ip`। `/flushdns` client-এর local cache মোছে, DNS server-এর নয়।

### netstat vs ss

```bash
netstat -ano                 # Windows: সব connection + numeric + PID
netstat -tulnp               # Linux: TCP, UDP, listening, numeric, process
netstat -r                   # routing table (= route print)
ss -tulnp                    # Linux: netstat-এর আধুনিক, দ্রুত বিকল্প (kernel netlink)
ss -s                        # socket summary
```

- State দেখা যায়: `LISTEN`, `ESTABLISHED`, `TIME_WAIT`, `CLOSE_WAIT` (বিস্তারিত: TCP Handshakes chapter)।

**Exam trap:** কোন process কোন port-এ listen করছে জানতে `netstat -ano`/`ss -tulnp` — `ping`/`nslookup` নয়। `ss` হলো iproute2-এর, `netstat` net-tools-এর (deprecated)।

### arp, route, curl, wget, whois, iperf

```bash
arp -a                                   # ARP cache: IP ↔ MAC (local subnet only)
route print                              # Windows routing table
curl -I https://example.com              # শুধু response header
curl -v https://example.com              # TLS handshake + header সহ verbose
curl -X POST -d '{"a":1}' -H "Content-Type: application/json" https://api.example.com
wget https://example.com/file.iso        # download (resume: -c, recursive: -r)
whois example.com                        # registrar, owner, name server, expiry
iperf3 -s                                # server side
iperf3 -c 10.0.0.5 -t 10                 # client: 10 s throughput test (TCP; -u UDP)
```

- `curl` বহু protocol সমর্থন করে ও API testing-এ ব্যবহৃত; `wget` মূলত non-interactive/recursive download।

**Exam trap:** Bandwidth/throughput মাপার tool `iperf`, latency মাপার `ping`। Domain-এর মালিক জানতে `whois`, IP জানতে `nslookup`/`dig`।

---

## 116. What is Netcat, and how does it differ from Telnet?

**Netcat (`nc`)** কে বলা হয় **"TCP/IP Swiss Army knife"** — এটি TCP বা UDP-তে raw data read/write করে। Client ও server (listener) দুই রূপেই চলে, তাই port scan, banner grab, file transfer, chat, shell — সবই পারে। Data **encrypt করে না**।

### Common flags

| Flag | অর্থ |
| --- | --- |
| `-l` | Listen mode (server) |
| `-p` | Local port (traditional nc-তে `-l -p 4444`; OpenBSD nc-তে `-l 4444`) |
| `-v` / `-vv` | Verbose |
| `-z` | Zero-I/O mode — data না পাঠিয়ে শুধু port open কিনা দেখে (scan) |
| `-u` | UDP (default TCP) |
| `-n` | DNS resolve করবে না (শুধু numeric IP) |
| `-w` | Timeout (সেকেন্ড) |
| `-e` | Connection-এ program চালানো (শুধু traditional/"GNU" nc; OpenBSD nc-তে নেই) |

General syntax: `nc [options] <host> <port>` (client) এবং `nc -l <port>` (listener)।

### Typical uses

```bash
# 1. Listener / simple chat (দুই terminal-এ যা টাইপ করবেন অন্যপাশে দেখাবে)
nc -l 4444                        # machine A (server)
nc 10.0.0.5 4444                  # machine B (client)

# 2. Port scan (TCP connect) — range বা single port
nc -zv 10.0.0.5 20-25
nc -zvu 10.0.0.5 53               # UDP scan (unreliable)

# 3. Banner grabbing — service ও version জানতে
nc -v 10.0.0.5 22                 # "SSH-2.0-OpenSSH_9.6" এর মতো banner
printf 'HEAD / HTTP/1.0\r\n\r\n' | nc example.com 80

# 4. File transfer (plaintext)
nc -l 9000 > received.tar         # receiver
nc 10.0.0.5 9000 < backup.tar     # sender
```

- **Bind shell (concept):** target-এ nc listen করে এবং connection-এ shell যুক্ত করে; attacker target-এ connect করে। **Reverse shell (concept):** target নিজেই attacker-এর listener-এ outbound connect করে shell দেয় — outbound traffic সাধারণত firewall/NAT পার হয়ে যায় বলে attacker-রা এটি পছন্দ করে। Defender-দের কাছে অচেনা outbound nc/shell connection একটি গুরুত্বপূর্ণ IoC।
- **ncat:** Nmap project-এর আধুনিক netcat; `--ssl` দিয়ে TLS encryption, access control, proxy support।
- **socat:** দুটি যেকোনো "address" (TCP, UDP, file, serial, SSL, UNIX socket) এর মধ্যে bidirectional relay — netcat-এর চেয়ে শক্তিশালী।

### Telnet vs Netcat

| বিষয় | Telnet client | Netcat |
| --- | --- | --- |
| মূল উদ্দেশ্য | Remote terminal login protocol (port 23) | General-purpose raw TCP/UDP read/write tool |
| Listen (server) করতে পারে | না (client only) | হ্যাঁ, `-l` |
| UDP | না | হ্যাঁ, `-u` |
| Port scan | না (একবারে এক port হাতে) | হ্যাঁ, `-z` range |
| File transfer / pipe | না | হ্যাঁ (stdin/stdout redirect) |
| Protocol negotiation | Telnet option (IAC) পাঠায় → raw data-তে বাড়তি byte | Pure raw byte, কিছু যোগ করে না |
| Script-এ ব্যবহার | কঠিন | সহজ (pipe) |
| Encryption | না | না (ncat `--ssl` পারে) |
| Common use | "Port 25 খোলা কি?" দ্রুত test, legacy login | Debug, scan, banner grab, transfer, pentest shell |

**Exam trap:** "Swiss Army knife of TCP/IP" = **Netcat**, Telnet নয়। Listener বানাতে, UDP test করতে বা file পাঠাতে পারে শুধু netcat। Telnet ও netcat কোনোটিই encrypt করে না — encrypted remote access = SSH। Netcat vulnerability scanner নয় (সেটি Nessus/OpenVAS) এবং packet analyzer নয় (সেটি Wireshark)।

---

## 117. How does Nmap scan ports, and how are port states interpreted?

**Nmap** (Network Mapper): host discovery, port scanning, service/version detection, OS fingerprinting এবং NSE script-এর জন্য open-source scanner। GUI version **Zenmap**। Default-এ top 1000 TCP port scan করে।

### Scan types

| Option | নাম | কীভাবে কাজ করে | নোট |
| --- | --- | --- | --- |
| `-sS` | SYN / half-open / stealth scan | SYN পাঠায়; SYN/ACK এলে open → RST পাঠিয়ে handshake অসম্পূর্ণ রাখে | Root/admin লাগে; root হলে default; দ্রুত, application log-এ কম ধরা পড়ে |
| `-sT` | TCP connect scan | OS-এর `connect()` দিয়ে full 3-way handshake | Privilege লাগে না; non-root হলে default; বেশি log হয় |
| `-sU` | UDP scan | UDP probe; ICMP Port Unreachable = closed, reply = open, নীরবতা = `open\|filtered` | ধীর |
| `-sn` | Ping sweep (host discovery, no port scan) | ICMP echo, TCP SYN 443, TCP ACK 80, timestamp; LAN-এ ARP | আগে `-sP` বলা হতো |
| `-sV` | Version detection | Open port-এ probe পাঠিয়ে service/version (যেমন Apache 2.4.58) | — |
| `-O` | OS detection | TCP/IP stack fingerprint (TTL, window size, option) | Root লাগে |
| `-A` | Aggressive | `-O` + `-sV` + default scripts + traceroute | Noisy |
| `-Pn` | No ping | Host up ধরে নিয়ে সরাসরি scan (ICMP block করা host-এর জন্য) | — |
| `-p` | Port select | `-p 22,80`, `-p 1-1000`, `-p-` = সব 65535 | — |
| `-T0`–`-T5` | Timing | T0 paranoid (ধীর, IDS এড়াতে) → T5 insane | Default T3 |

```bash
sudo nmap -sS 192.168.1.10                 # SYN scan
nmap -sT -p 22,80,443 192.168.1.10         # connect scan, নির্দিষ্ট port
sudo nmap -sU -p 53,161 192.168.1.10       # UDP
nmap -sn 192.168.1.0/24                    # subnet-এ কোন host জীবিত
sudo nmap -sV -O 192.168.1.10              # version + OS
nmap -p- --script vuln 192.168.1.10        # সব port + NSE vuln scripts
```

### Port states

| State | অর্থ (SYN scan-এ) |
| --- | --- |
| open | SYN/ACK এসেছে — একটি application listen করছে |
| closed | RST এসেছে — host reachable, কেউ listen করছে না |
| filtered | কোনো reply নেই বা ICMP unreachable (admin prohibited) — firewall packet drop করছে, nmap নিশ্চিত নয় |
| unfiltered | Reachable কিন্তু open/closed বোঝা যায়নি (ACK scan `-sA`-তে) |
| `open\|filtered` | Open নাকি filtered বোঝা যায় না (UDP, FIN, NULL, Xmas scan) |
| `closed\|filtered` | Closed নাকি filtered বোঝা যায় না (IP ID idle scan) |

**Exam trap:** "Half-open" / "stealth" = `-sS`, full handshake = `-sT`। "Closed" মানে host **reachable** (RST দিয়েছে); "filtered" মানে firewall। Ping sweep = `-sn` (পুরনো `-sP`), শুধু host discovery — port scan করে না। Nmap vulnerability scanner নয় (NSE script দিয়ে কিছুটা পারে), প্রধান কাজ port/host discovery। অনুমতি ছাড়া অন্যের network scan করা অনেক দেশে আইনত অপরাধ।

---

## 118. How do Wireshark and tcpdump capture traffic, and which security tool does what?

### Wireshark vs tcpdump

| বিষয় | Wireshark | tcpdump |
| --- | --- | --- |
| Interface | GUI (CLI version: `tshark`) | CLI |
| Platform | Windows, Linux, macOS | মূলত Unix/Linux (Windows-এ WinDump) |
| Decode | হাজারো protocol dissector, follow TCP stream, graph | Basic decode, text output |
| Use case | Deep interactive analysis | Server-এ (GUI নেই) দ্রুত capture, `.pcap` file বানিয়ে পরে Wireshark-এ খোলা |
| Capture library | libpcap / Npcap | libpcap |

```bash
sudo tcpdump -i eth0                           # interface-এর সব packet
sudo tcpdump -i eth0 -n port 53                # numeric, শুধু DNS
sudo tcpdump -i eth0 host 10.0.0.5 and tcp port 443 -w cap.pcap   # file-এ save
tcpdump -r cap.pcap                            # file পড়া
```

### Capture filter vs display filter

| বিষয় | Capture filter | Display filter |
| --- | --- | --- |
| কখন | Capture-এর **আগে** — না মেলা packet save-ই হয় না | Capture-এর **পরে** — শুধু দেখানো লুকায়, data থাকে |
| Syntax | **BPF** (Berkeley Packet Filter) — tcpdump-এর মতো | Wireshark-এর নিজস্ব field syntax |
| উদাহরণ | `tcp port 80`, `host 10.0.0.5`, `net 192.168.1.0/24` | `tcp.port == 80`, `ip.addr == 10.0.0.5`, `http`, `dns`, `tcp.flags.syn == 1` |

### What are promiscuous mode and monitor mode?

- **Promiscuous mode:** NIC নিজের MAC-এ addressed না হলেও সব frame CPU-তে পাঠায়। কিন্তু switched network-এ switch শুধু আপনার port-এর traffic (+ broadcast/unknown unicast) পাঠায় — অন্যের traffic দেখতে switch-এ **port mirroring (SPAN)** বা network TAP লাগে।
- **Monitor mode (Wi-Fi):** কোনো AP-তে associate না হয়ে আকাশের সব 802.11 frame capture (Aircrack-ng suite-এ ব্যবহৃত)।

**Exam trap:** `tcp.port == 80` হলো display filter, `tcp port 80` হলো capture (BPF) filter — MCQ-তে syntax দেখে চিনতে হয়। Wireshark packet **analyze** করে, packet **inject/attack** বা port scan করে না। HTTPS traffic capture করলে payload encrypted দেখা যায় (key ছাড়া decrypt সম্ভব নয়)।

### Other security tools to recognize

- **Metasploit:** Exploitation framework — known vulnerability-র exploit module, payload (Meterpreter) ও post-exploitation; penetration testing-এ ব্যবহৃত।
- **Nessus / OpenVAS (Greenbone):** Vulnerability scanner — host scan করে CVE, missing patch, misconfiguration report দেয় (Nessus commercial, OpenVAS open-source)।
- **John the Ripper / Hashcat:** Offline password hash cracker (dictionary, brute-force); Hashcat GPU-ভিত্তিক।
- **Hydra (THC-Hydra):** Online login brute-force tool (SSH, FTP, HTTP form ইত্যাদি service-এ সরাসরি login চেষ্টা)।
- **Aircrack-ng:** Wi-Fi security auditing suite — monitor mode capture (airodump-ng), WEP/WPA-PSK key crack।
- **Burp Suite:** Web application security testing — intercepting HTTP(S) proxy, repeater, scanner (OWASP ZAP এর open-source বিকল্প)।
- **Snort / Suricata:** Signature-based network **IDS/IPS** — rule মিলিয়ে alert বা block করে (Zeek = network security monitoring/log)।

**Exam trap:** John = **offline** hash crack, Hydra = **online** login guessing। Nessus = vulnerability **scanner**, Metasploit = **exploit** framework। Snort = IDS (detect), firewall নয়।

### Which tool for which task?

| কাজ / MCQ প্রশ্ন | সঠিক tool |
| --- | --- |
| Host reachable কিনা, RTT | `ping` |
| Packet কোন router দিয়ে যায় (Windows) | `tracert` |
| Packet কোন router দিয়ে যায় (Linux) | `traceroute` |
| Per-hop loss ও latency একসাথে | `mtr` (Linux) / `pathping` (Windows) |
| Domain-এর IP বা MX record | `nslookup` / `dig` / `host` |
| Windows-এ IP, MAC, DNS server, DHCP lease দেখা | `ipconfig /all` |
| Windows-এ DNS cache মোছা | `ipconfig /flushdns` |
| Linux-এ IP/route দেখা (আধুনিক) | `ip addr` / `ip route` |
| কোন port-এ কোন process listen করছে | `netstat -ano` / `ss -tulnp` |
| IP ↔ MAC mapping দেখা | `arp -a` |
| Domain registration owner | `whois` |
| Bandwidth/throughput মাপা | `iperf3` |
| Command line থেকে HTTP request/API test | `curl` |
| Remote TCP port খোলা কিনা দ্রুত দেখা | `telnet host port` / `nc -zv` / `Test-NetConnection` |
| TCP/UDP listener, raw connection, file pipe ("Swiss Army knife") | **Netcat (`nc`)** |
| Service banner/version grab | `nc -v host port` / `nmap -sV` |
| Network-এ live host ও open port খোঁজা | **Nmap** |
| GUI-তে packet capture ও protocol decode | **Wireshark** |
| CLI-তে packet capture (server-এ) | **tcpdump** |
| Known CVE/missing patch খোঁজা | Nessus / OpenVAS |
| Vulnerability exploit (pentest) | Metasploit |
| Password hash crack | John the Ripper / Hashcat |
| Online login brute-force | Hydra |
| Wi-Fi WPA key audit | Aircrack-ng |
| Web app request intercept/modify | Burp Suite / OWASP ZAP |
| Network intrusion detection | Snort / Suricata |
| Encrypted remote shell | SSH (PuTTY Windows client) |
| Secure file copy | `scp` / `sftp` |

**Exam trap:** "Telnet" উত্তর হয় শুধু plaintext remote login বা দ্রুত TCP port test-এ; listen, UDP, scan, transfer — এগুলোর উত্তর Netcat। "Port scanner" = Nmap, "packet sniffer/protocol analyzer" = Wireshark/tcpdump, "vulnerability scanner" = Nessus — এই তিনটি আলাদা category।
