---
sidebar_position: 1
title: 'Network Management & Automation'
---

## 141. What is network management, and what does the FCAPS model cover?

Network management মানে network-এর device, link ও service-কে monitor, configure, troubleshoot ও secure রাখা, যাতে network নির্ধারিত performance ও availability দেয়। ISO/ITU-T (M.3400) এর **FCAPS** model এই কাজগুলোকে পাঁচ ভাগে ভাগ করে।

### What are the five FCAPS areas?

| Area | কাজ | Typical tool/উদাহরণ |
| --- | --- | --- |
| **F**ault | Fault detect, isolate, alarm, fix | SNMP trap, Syslog alert, Nagios |
| **C**onfiguration | Config backup, change tracking, inventory, provisioning | Ansible, Puppet, RANCID/Oxidized |
| **A**ccounting | কে কতটুকু resource ব্যবহার করল, billing, quota | NetFlow/IPFIX, RADIUS accounting |
| **P**erformance | Throughput, latency, jitter, loss, utilization trend | SNMP counter polling, Grafana |
| **S**ecurity | Access control, AAA, audit, key/cert management | TACACS+/RADIUS, firewall, SIEM |

**Exam trap:** FCAPS-এর A = **Accounting**, Availability বা Authentication নয়। Authentication পড়ে **S** (Security)-এর ভেতরে।

### What is the difference between monitoring and management?

- **Monitoring** = read-only observation: status, metric, log, alert সংগ্রহ (SNMP Get, Syslog, NetFlow)।
- **Management** = monitoring + change করা: config push, interface shut, firmware upgrade (SNMP Set, SSH/CLI, NETCONF, Ansible)।
- Monitoring হলো management-এর একটি subset; "you can't manage what you don't measure"।

### What is in-band vs out-of-band management?

| বিষয় | In-band | Out-of-band (OOB) |
| --- | --- | --- |
| Path | Production data network দিয়েই (SSH, HTTPS, SNMP) | আলাদা dedicated path (console port, management network, 4G modem) |
| Network down হলে | Device-এ পৌঁছানো যায় না | তখনও পৌঁছানো যায় |
| খরচ | কম | বেশি (আলাদা cabling/terminal server) |
| উদাহরণ | `ssh admin@10.0.0.1` | Console cable, terminal/console server, server-এর iLO/iDRAC/IPMI (BMC) |

- **Console port:** নতুন (blank config) device-এর প্রথম configuration console দিয়েই হয়, কারণ তখন কোনো IP নেই।
- **Rollover cable** (Cisco console cable): RJ-45 to DB-9/USB, এক প্রান্তের pin 1-8 অন্য প্রান্তে 8-1 (পুরো reversed)। আধুনিক device-এ USB console port-ও থাকে।
- Cisco console-এর default terminal setting: 9600 baud, 8 data bits, no parity, 1 stop bit (8N1), no flow control।
- Telnet (TCP 23) plaintext, তাই in-band management-এ SSH (TCP 22) ব্যবহার করা উচিত।

**Exam trap:** Console-এ **rollover** cable, straight-through বা crossover নয়। আর OOB-এর মূল সুবিধা: production network down থাকলেও device access করা যায়।

---

## 142. How does SNMP work?

**SNMP (Simple Network Management Protocol)** হলো device-এর status/metric পড়া এবং (সীমিতভাবে) পরিবর্তন করার application-layer protocol। এটি সাধারণত **UDP**-র ওপর চলে।

### What are the manager, agent, MIB and OID?

- **Manager (NMS):** কেন্দ্রীয় monitoring software (Zabbix, PRTG, SolarWinds), যা poll করে ও trap গ্রহণ করে।
- **Agent:** Router/switch/server-এ চলা software, যা local data expose করে ও event হলে trap পাঠায়।
- **MIB (Management Information Base):** Agent কোন কোন object expose করে তার structured database/definition (SMI/ASN.1 syntax-এ লেখা)। Standard MIB (MIB-II, IF-MIB) + vendor-এর private MIB।
- **OID (Object Identifier):** প্রতিটি object-এর hierarchical dotted numeric ঠিকানা, একটি tree-তে সাজানো।

```text
iso(1).org(3).dod(6).internet(1)              = 1.3.6.1
  ├─ mgmt(2).mib-2(1)                          = 1.3.6.1.2.1   (standard MIB-II)
  │    └─ system(1).sysDescr(1).0              = 1.3.6.1.2.1.1.1.0
  │    └─ interfaces(2)                        = 1.3.6.1.2.1.2
  └─ private(4).enterprises(1)                 = 1.3.6.1.4.1   (vendor MIB, e.g. Cisco = .9)
```

### What are the SNMP operations?

| Operation | Direction | কাজ | Version |
| --- | --- | --- | --- |
| **Get** | Manager → Agent | নির্দিষ্ট OID-এর value পড়া | v1+ |
| **GetNext** | Manager → Agent | পরের OID পড়া (MIB walk) | v1+ |
| **GetBulk** | Manager → Agent | এক request-এ অনেক OID (বড় table দ্রুত পড়া) | v2c+ |
| **Set** | Manager → Agent | Value পরিবর্তন (config change) | v1+ |
| **Trap** | Agent → Manager | Unsolicited event notification, **acknowledgement নেই** | v1+ |
| **Inform** | Agent → Manager | Trap-এর মতো, কিন্তু manager **acknowledge করে** (reliable) | v2c+ |
| Response | Agent → Manager | Get/Set-এর উত্তর | সব |

- **Ports:** Agent শোনে **UDP 161** (Get/Set), manager trap/inform শোনে **UDP 162**।
- Polling = manager নিয়মিত জিজ্ঞেস করে (pull); Trap = agent নিজে জানায় (push)।

```mermaid
sequenceDiagram
    participant M as Manager (NMS)
    participant A as Agent (Router)
    M->>A: GetRequest ifInOctets (UDP 161)
    A-->>M: Response value
    Note over A: Link down event
    A->>M: Trap linkDown (UDP 162, no ACK)
    A->>M: Inform (UDP 162)
    M-->>A: Inform ACK
```

### How do SNMP v1, v2c and v3 differ?

| Feature | v1 | v2c | v3 |
| --- | --- | --- | --- |
| Authentication | Community string (plaintext) | Community string (plaintext) | **USM**: username + HMAC (MD5/SHA) |
| Encryption | নেই | নেই | হ্যাঁ (DES/AES) |
| GetBulk, Inform | নেই | আছে | আছে |
| Counter | 32-bit | 64-bit counter যোগ | 64-bit |
| Access control | Community-ভিত্তিক | Community-ভিত্তিক | VACM (view-based) |

- **Community string** একধরনের shared password; common default **public** (read-only) ও **private** (read-write)।
- v3 security level: **noAuthNoPriv** (শুধু username), **authNoPriv** (authentication, encryption নেই), **authPriv** (authentication + encryption)।

### Why are SNMP v1/v2c considered insecure?

- Community string **cleartext**-এ যায়, তাই sniff করে সহজে পাওয়া যায়।
- Default "public"/"private" প্রায়ই পরিবর্তন হয় না, ফলে information disclosure বা RW access থাকলে remote config change।
- কোনো message integrity/encryption নেই; UDP হওয়ায় source spoof করা সহজ।
- Mitigation: SNMPv3 authPriv, ACL দিয়ে শুধু NMS IP allow, RW access বন্ধ রাখা।

**Exam trap:** Trap যায় **UDP 162**-তে, agent query শোনে **UDP 161**-এ — উল্টো option দেওয়া থাকে। Encryption **শুধু v3**-তে; v2c-র "c" মানে community, crypto নয়। Trap-এ ACK নেই, Inform-এ আছে।

---

## 143. What is Syslog, and what are its severity levels?

**Syslog** হলো device/OS থেকে event log message একটি কেন্দ্রীয় **syslog server/collector**-এ পাঠানোর standard (protocol RFC 5424)। Default transport **UDP 514** (unreliable, unencrypted); reliable হলে TCP, আর secure হলে **syslog over TLS = TCP 6514** (RFC 5425)।

### What are the syslog severity levels?

| Level | Keyword | অর্থ | Cisco উদাহরণ |
| --- | --- | --- | --- |
| 0 | Emergency | System unusable | — |
| 1 | Alert | তাৎক্ষণিক action দরকার | — |
| 2 | Critical | Critical condition | Hardware failure |
| 3 | Error | Error condition | Interface error |
| 4 | Warning | Warning condition | Config warning |
| 5 | Notice | Normal কিন্তু significant | `%LINK-5-CHANGED`-এর মতো state change |
| 6 | Informational | Informational message | ACL hit log |
| 7 | Debug | Debug-level message | `debug` output |

- Mnemonic: **E**very **A**wesome **C**isco **E**ngineer **W**ill **N**eed **I**ce-cream **D**aily।
- **সংখ্যা যত কম, severity তত বেশি।** কোনো level configure করলে সেই level ও তার চেয়ে কম সংখ্যার (আরো severe) সব message পাঠানো হয়। যেমন Cisco-তে `logging trap warnings` (4) দিলে 0-4 যায়।

### What is the facility, and how is PRI calculated?

- **Facility** = message কোন subsystem থেকে এসেছে (kern=0, user=1, mail=2, auth=4 … local0-local7 = 16-23)। Network device সাধারণত local0-local7 ব্যবহার করে; Cisco-র default **local7**।
- Header-এ **PRI = Facility × 8 + Severity**।

```text
Facility local7 = 23, Severity Warning = 4
PRI = 23 × 8 + 4 = 188   →  message শুরু হয় "<188>" দিয়ে
উল্টো: 188 / 8 = 23 ভাগফল (facility), ভাগশেষ 4 (severity)
```

### Why centralize logs?

- Device-এর local buffer ছোট ও reboot-এ মুছে যায়; central server-এ correlation, search, retention, audit সহজ।
- **ELK stack** (Elasticsearch + Logstash + Kibana) বা **Graylog** — log collect, index ও search/visualize করার জনপ্রিয় platform; security-র জন্য SIEM (Splunk ইত্যাদি) একই log ব্যবহার করে।
- সঠিক correlation-এর জন্য সব device-এ NTP দিয়ে time sync থাকা আবশ্যক।

**Exam trap:** Level 0 = **Emergency** (সবচেয়ে severe), 7 = **Debug** — অনেকে উল্টো ভাবে। Syslog = **UDP 514**, TLS = **6514**; SNMP trap-এর 162-র সঙ্গে গুলিয়ে ফেলবেন না।

---

## 144. Why is NTP important, and how do stratum levels work?

**NTP (Network Time Protocol)** network-এর device-এর clock synchronize করে, Internet-এ সাধারণত কয়েক millisecond accuracy দেয় (LAN-এ আরো ভালো)। এটি **UDP 123** ব্যবহার করে (source ও destination দুটোই সাধারণত 123)। বর্তমান version NTPv4 (RFC 5905)।

### What are stratum levels?

| Stratum | অর্থ |
| --- | --- |
| 0 | Reference clock: atomic clock, GPS receiver (network-এ সরাসরি থাকে না) |
| 1 | Stratum 0-এর সাথে সরাসরি যুক্ত server (primary time server) |
| 2 | Stratum 1 থেকে sync করা server |
| 3–15 | প্রতিটি hop-এ stratum 1 করে বাড়ে |
| 16 | **Unsynchronized** (invalid) |

- Stratum = reference clock থেকে দূরত্ব (hop count), accuracy-র সরাসরি পরিমাপ নয়।
- NTP client একাধিক server থেকে sample নিয়ে round-trip delay ও offset হিসাব করে এবং clock ধীরে ধীরে adjust করে (slew)।

### Why does time synchronization matter?

- **Log correlation:** বিভিন্ন device-এর log-এ timestamp না মিললে incident timeline বানানো যায় না।
- **Kerberos:** ticket-এ timestamp থাকে; clock skew সাধারণত default **5 minutes**-এর বেশি হলে authentication fail।
- **Certificate (TLS):** validity period (notBefore/notAfter) check-এ ভুল time হলে valid cert-কে expired/not-yet-valid দেখায়।
- **TOTP (2FA code):** 30-second time window-ভিত্তিক, তাই clock drift হলে OTP reject হয়।
- Distributed database/transaction ordering, scheduled job, billing record।

### What are SNTP and PTP?

- **SNTP (Simple NTP):** NTP-র simplified subset; একটি server থেকে time নেয়, জটিল filtering/selection algorithm নেই। Client/embedded device-এ ব্যবহার হয়।
- **PTP (Precision Time Protocol, IEEE 1588):** hardware timestamping ব্যবহার করে LAN-এ sub-microsecond accuracy; telecom (5G), financial trading, industrial network-এ।
- NTP-র secure extension হিসেবে **NTS (Network Time Security)** আছে।

**Exam trap:** NTP = **UDP 123** (TCP নয়)। Stratum **16 = unsynchronized**, আর stratum 0 device network-এ নয় — stratum 1 server-ই প্রথম network-accessible time source।

---

## 145. How are network traffic and performance monitored?

### What are NetFlow, sFlow and IPFIX?

SNMP বলে interface-এ **কতটুকু** traffic, কিন্তু **কে, কার সাথে, কোন application** — তা বলে না। Flow monitoring সেটাই দেয়। একটি **flow** = একই key (src/dst IP, src/dst port, protocol, ToS, ingress interface) শেয়ার করা packet-এর সমষ্টি।

| Technology | উৎস | পদ্ধতি | মন্তব্য |
| --- | --- | --- | --- |
| **NetFlow** | Cisco proprietary | Router flow cache বানিয়ে **flow record** export করে collector-এ | v5 fixed format, v9 template-based; collector port commonly UDP 2055 |
| **IPFIX** | IETF standard (RFC 7011) | NetFlow v9-ভিত্তিক template | "NetFlow v10" নামেও পরিচিত, default port 4739 |
| **sFlow** | InMon/multi-vendor | **Packet sampling** (যেমন 1-in-N packet) + interface counter | কম CPU, high-speed switch-এ উপযোগী, UDP 6343 |

- ব্যবহার: top talker খোঁজা, bandwidth capacity planning, accounting/billing, DDoS বা anomaly detection।
- Architecture: **Exporter** (router/switch) → **Collector** → **Analyzer** (dashboard)।

### What are SPAN (port mirroring) and a network TAP?

| বিষয় | SPAN / Port mirroring | Network TAP |
| --- | --- | --- |
| কী | Switch-এর feature: এক বা একাধিক port/VLAN-এর traffic copy করে একটি monitor port-এ পাঠায় | আলাদা passive hardware device, link-এর মাঝে বসানো হয় |
| খরচ | ফ্রি (switch-এ built-in) | অতিরিক্ত hardware |
| Reliability | Switch busy বা oversubscribed হলে packet drop হতে পারে; malformed/error frame প্রায়ই copy হয় না | সব packet (error frame সহ) পূর্ণ copy, lossless |
| ব্যবহার | IDS, Wireshark, ad-hoc troubleshooting | Forensics, lawful intercept, permanent monitoring |

- **SPAN** Cisco-র term; **RSPAN** remote switch-এ VLAN দিয়ে, **ERSPAN** GRE tunnel দিয়ে L3 পেরিয়ে mirror করে।
- Switch unicast frame শুধু destination port-এ পাঠায়, তাই সাধারণ port-এ বসে Wireshark চালালে অন্যের traffic দেখা যায় না; এজন্য SPAN/TAP দরকার।

### Which monitoring tools should be recognizable?

| Tool | এক লাইনে পরিচয় |
| --- | --- |
| **Nagios** | Open-source (Nagios Core), plugin-ভিত্তিক host/service up-down check ও alerting-এর পুরনো জনপ্রিয় tool |
| **Zabbix** | Open-source enterprise monitoring; নিজস্ব agent + SNMP + IPMI, built-in dashboard ও alert |
| **PRTG** | Paessler-এর commercial tool (Windows-based), **sensor**-ভিত্তিক licensing, SNMP/NetFlow/WMI |
| **Prometheus** | CNCF open-source time-series metrics system; target থেকে HTTP দিয়ে metric **pull (scrape)** করে, query language **PromQL**, Alertmanager |
| **Grafana** | Visualization/dashboard tool; নিজে data store করে না, Prometheus/InfluxDB/Elasticsearch ইত্যাদিকে data source হিসেবে দেখায় |
| **SolarWinds** | Commercial suite (NPM = Network Performance Monitor); 2020 সালের Orion supply-chain attack (SUNBURST)-এর কারণে আলোচিত |
| **Cacti / MRTG** | SNMP poll করে RRD graph-এ interface traffic দেখানোর পুরনো tool |

### What are baselines, SLAs and availability "nines"?

- **Baseline:** স্বাভাবিক সময়ে network-এর utilization, latency, error rate-এর reference snapshot। Baseline থাকলে anomaly (হঠাৎ spike) ও capacity growth চেনা যায়।
- **SLA (Service Level Agreement):** provider ও customer-এর contract (uptime, latency, response time, penalty)। **SLO** = internal target, **SLI** = আসলে মাপা metric।
- **Availability = MTBF / (MTBF + MTTR)** (MTBF = mean time between failures, MTTR = mean time to repair)।

| Availability | Downtime / year | Downtime / month (30 days) |
| --- | --- | --- |
| 99% ("two nines") | 87.6 hours (≈ 3.65 days) | 7.2 hours |
| 99.9% ("three nines") | **8.76 hours** | 43.2 minutes |
| 99.99% ("four nines") | 52.56 minutes | 4.32 minutes |
| 99.999% ("five nines") | **≈ 5.26 minutes** | ≈ 26 seconds |

```text
99.9% availability → downtime fraction = 0.001
0.001 × 365 × 24 = 8.76 hours/year
MTBF = 999 h, MTTR = 1 h → Availability = 999 / (999 + 1) = 0.999 = 99.9%
```

**Exam trap:** NetFlow **Cisco** proprietary, IPFIX তার **IETF standard** রূপ, sFlow **sampling**-ভিত্তিক। Five nines ≈ **5 minutes/year**, three nines ≈ **8.76 hours/year** — দুটো গুলিয়ে দেওয়া হয়। Grafana metric collect করে না, শুধু visualize করে।

---

## 146. What is network configuration management and automation?

Manual CLI দিয়ে শত শত device configure করা ধীর ও ভুলপ্রবণ। Configuration management tool **desired state** code হিসেবে লিখে রাখে এবং device/server-কে সেই state-এ নিয়ে আসে — একে **Infrastructure as Code (IaC)** বলে।

### Why automate?

- **Configuration drift:** সময়ের সাথে manual change-এ device-গুলোর config আলাদা হয়ে যায়; tool নিয়মিত drift detect ও correct করে।
- **Consistency:** একই template সব device-এ, human typo কমে।
- **Idempotency:** একই operation বারবার চালালেও ফল একই; state আগে থেকেই ঠিক থাকলে tool কিছু পরিবর্তন করে না। তাই নিরাপদে বারবার run করা যায়।
- **Scale ও speed:** হাজার device-এ মিনিটে change; নতুন site দ্রুত provisioning।
- **Audit ও rollback:** Config Git-এ version-controlled থাকে, কে কী বদলেছে দেখা যায়, আগের version-এ ফেরা যায়।

### What is declarative vs imperative?

| বিষয় | Declarative | Imperative (procedural) |
| --- | --- | --- |
| কী লেখেন | **কী** চাই (final state): "nginx installed ও running" | **কীভাবে** করতে হবে (ধাপে ধাপে command) |
| Ordering | Tool নিজে dependency অনুযায়ী ঠিক করে | লেখা ক্রমেই execute |
| Idempotency | স্বাভাবিকভাবে আসে | Script লেখককে নিশ্চিত করতে হয় |
| উদাহরণ | Puppet, Terraform, SaltStack state | Shell script; Chef (Ruby recipe) সাধারণত imperative/procedural ধরা হয় |

- Ansible-কে সাধারণত "declarative module + procedural (top-to-bottom) task order"-এর মিশ্রণ বলা হয়।

### What is agent-based vs agentless, and push vs pull?

| বিষয় | Agent-based | Agentless |
| --- | --- | --- |
| Managed node-এ | স্থায়ী agent/daemon install করতে হয় | কিছু install লাগে না; existing SSH/WinRM/API ব্যবহার |
| উদাহরণ | Puppet, Chef, SaltStack (minion), CFEngine | Ansible, Terraform, salt-ssh |
| সুবিধা | Agent নিজে নিয়মিত check করে, বড় scale-এ ভালো | Setup সহজ; network device-এ (যেখানে agent install অসম্ভব) উপযোগী |

| বিষয় | Push | Pull |
| --- | --- | --- |
| কে শুরু করে | Central controller config **পাঠায়** | Node নিজে নিয়মিত server থেকে config **আনে** |
| উদাহরণ | Ansible, SaltStack (default), Terraform | Puppet, Chef, CFEngine |
| বৈশিষ্ট্য | তাৎক্ষণিক change, নিয়ন্ত্রণ সহজ | Drift স্বয়ংক্রিয়ভাবে ঠিক হয়; offline node পরে এসে catch up করে |

**Exam trap:** "Agentless + push + YAML + SSH" = **Ansible**। "Agent-based + pull + declarative DSL + manifest" = **Puppet**। Puppet agentless বা push — এই option ভুল (default আচরণ অনুযায়ী)।

---

## 147. How do Puppet, Chef, Ansible, SaltStack and Terraform compare?

### What is the big comparison table?

| Feature | **Puppet** | **Chef** | **Ansible** | **SaltStack (Salt)** | **Terraform** |
| --- | --- | --- | --- | --- | --- |
| Language | **Puppet DSL** (Ruby-ভিত্তিক declarative DSL) | **Ruby** DSL | **YAML** (+ Jinja2 template) | **YAML** (+ Jinja2) state file (SLS); Python-এ লেখা | **HCL** (HashiCorp Configuration Language) |
| Code unit | **Manifest** (`.pp`), **module**, class | **Recipe**, **cookbook**, role | **Playbook**, task, **role**, **inventory**, module | **State** (SLS), formula, pillar, grain | Configuration (`.tf`), **module**, provider |
| Agent? | হ্যাঁ (Puppet agent) | হ্যাঁ (Chef Infra Client) | **না** (agentless) | হ্যাঁ (minion); salt-ssh agentless | **না** (cloud/provider API কল করে) |
| Push/Pull | **Pull** (agent default প্রতি 30 minutes) | **Pull** | **Push** (ansible-pull দিয়ে pull সম্ভব) | **Push** (default), pull-ও সম্ভব | **Push** (CLI চালালে API call) |
| Server/components | **Puppet Server** (আগে Puppet master) + agent; agent facts পাঠায়, server **catalog** compile করে দেয়; **Facter** facts সংগ্রহ করে; TCP 8140 | **Chef Infra Server** + **Workstation** (code লেখা, `knife` CLI) + **chef-client** node; **Ohai** facts | **Control node** → managed node, **SSH** (Linux/network) বা **WinRM** (Windows); Tower/AWX (Automation Platform) GUI | **Salt master** + **minion**; transport **ZeroMQ** (TCP 4505 publish, 4506 return); grains = facts | CLI + **state file** (`terraform.tfstate`); provider plugin (AWS, Azure…) |
| Style | Declarative | Imperative/procedural (commonly) | Declarative module, procedural order | Declarative state + remote execution | Declarative |
| Primary use | Configuration management | Configuration management | Config management + orchestration + network automation | Config management + fast remote execution | **Provisioning** (infrastructure তৈরি) |
| কারা বানায় | Puppet (Puppet Labs); এখন **Perforce**-এর মালিকানায় | Chef Software; এখন **Progress**-এর | **Red Hat** (IBM) | SaltStack Inc.; পরে **VMware** (এখন Broadcom) | **HashiCorp** (এখন IBM) |

- **CFEngine** (Mark Burgess, 1990-এর দশক) হলো আধুনিক configuration management-এর আদি tool: agent-based, pull, declarative, C-তে লেখা। Puppet-এর ধারণা এখান থেকেই প্রভাবিত।
- Puppet-এর flow: agent → facts (Facter) পাঠায় → server manifest থেকে node-specific **catalog** compile করে → agent catalog apply করে → **report** ফেরত পাঠায়।
- Chef-এর flow: workstation-এ cookbook লিখে `knife` দিয়ে Chef server-এ upload → node-এর chef-client server থেকে pull করে converge করে।
- Ansible inventory = managed host-এর তালিকা ও group (INI বা YAML), ad-hoc command `ansible`, playbook চালাতে `ansible-playbook`।

```mermaid
flowchart LR
    subgraph Pull["Puppet (pull, agent-based)"]
        PA[Puppet agent<br/>+ Facter] -->|facts, HTTPS 8140| PS[Puppet Server]
        PS -->|compiled catalog| PA
    end
    subgraph Push["Ansible (push, agentless)"]
        CN[Control node<br/>playbook + inventory] -->|SSH / WinRM| N1[Linux server]
        CN -->|SSH network_cli| N2[Cisco router]
    end
```

### What do a Puppet manifest and an Ansible playbook look like?

Puppet manifest (declarative: package installed এবং service running থাকবে):

```puppet
# site.pp
node 'web01.example.com' {
  package { 'nginx':
    ensure => installed,
  }
  service { 'nginx':
    ensure  => running,
    enable  => true,
    require => Package['nginx'],
  }
}
```

Ansible playbook (Cisco router-এ NTP ও Syslog server configure):

```yaml
# ntp_syslog.yml
- name: Configure NTP and Syslog on Cisco IOS routers
  hosts: routers
  gather_facts: no
  connection: ansible.netcommon.network_cli
  vars:
    ansible_network_os: cisco.ios.ios
  tasks:
    - name: Set NTP server and logging host
      cisco.ios.ios_config:
        lines:
          - ntp server 10.0.0.10
          - logging host 10.0.0.20
          - logging trap warnings
```

```bash
ansible-playbook -i inventory.ini ntp_syslog.yml --check   # dry run
ansible-playbook -i inventory.ini ntp_syslog.yml           # apply
```

- Network device-এ Python/agent চালানো যায় না, তাই Ansible network module (cisco.ios, arista.eos, junipernetworks.junos) control node-এ চলে এবং SSH/CLI, NETCONF বা API দিয়ে device-এ কথা বলে।

### What is Terraform, and how is provisioning different from configuration management?

- **Provisioning** = infrastructure তৈরি/ধ্বংস করা (VM, VPC, subnet, load balancer, DNS record)। **Configuration management** = তৈরি হওয়া machine/device-এর ভেতরের software ও setting ঠিক রাখা। সাধারণ pattern: Terraform দিয়ে VM তৈরি, তারপর Ansible/Puppet দিয়ে configure।
- **State file** (`terraform.tfstate`): Terraform কোন real resource manage করছে তার record; desired config আর state তুলনা করে diff বের করে। Team-এ remote backend-এ (যেমন S3 + locking) রাখা হয়, কারণ এতে secret থাকতে পারে।
- Workflow:

```bash
terraform init      # provider plugin download, backend setup
terraform plan      # কী create/change/destroy হবে তার preview (কিছু বদলায় না)
terraform apply     # plan অনুযায়ী real infrastructure পরিবর্তন
terraform destroy   # সব managed resource মুছে ফেলা
```

- 2023-এ Terraform-এর license BSL-এ পরিবর্তনের পর open-source fork **OpenTofu** (Linux Foundation) তৈরি হয়।

### What are Git as source of truth, GitOps, and model-driven APIs?

- **Git as source of truth:** সব config/template/inventory Git-এ; change হয় pull request + review দিয়ে, CI pipeline test (lint, `--check`, `terraform plan`) করে, তারপর deploy।
- **GitOps:** Git repo-ই desired state; একটি agent (যেমন Argo CD, Flux) live system-কে ক্রমাগত Git-এর সাথে reconcile করে (pull-ভিত্তিক)।
- **NETCONF** (RFC 6241, SSH port **830**, XML) ও **RESTCONF** (RFC 8040, HTTPS, JSON/XML) — CLI screen-scraping-এর বদলে **YANG** data model-ভিত্তিক structured API দিয়ে device configure করার standard।

**Exam trap:** Puppet-এর code file = **manifest**, Chef-এর = **recipe/cookbook**, Ansible-এর = **playbook**, Salt-এর = **state** — option-এ এগুলো অদলবদল করে দেওয়া হয়। Puppet-এর language **YAML নয়, Puppet DSL**; Chef = **Ruby**; Salt-এর transport **ZeroMQ**; Terraform **provisioning** tool, config management নয়। Facter = Puppet, Ohai = Chef, grains = Salt।

---

## 148. What are SDN and NFV?

### What are the control plane, data plane and management plane?

| Plane | কাজ | উদাহরণ |
| --- | --- | --- |
| **Data plane** (forwarding plane) | প্রতিটি packet table দেখে forward/drop করা; hardware (ASIC)-এ দ্রুত | MAC table lookup, FIB lookup, ACL match |
| **Control plane** | Forwarding table **তৈরি** করার সিদ্ধান্ত; device-গুলো নিজেদের মধ্যে কথা বলে | OSPF, BGP, STP, ARP |
| **Management plane** | Administrator-এর device manage করা | SSH, SNMP, Syslog, NETCONF |

Traditional network-এ প্রতিটি device-এ control ও data plane একসাথে (distributed)। **SDN**-এ control plane আলাদা করে একটি কেন্দ্রীয় **controller**-এ নেওয়া হয়।

### What is the SDN architecture?

```mermaid
flowchart TB
    APP["Application layer<br/>(routing app, firewall, load balancer, analytics)"]
    CTRL["Control layer: SDN Controller<br/>(OpenDaylight, ONOS) — network-wide view"]
    INFRA["Infrastructure layer<br/>(switches: data plane only)"]
    APP <-->|Northbound API<br/>REST| CTRL
    CTRL <-->|Southbound API<br/>OpenFlow, NETCONF, OVSDB| INFRA
```

- **Northbound API:** Controller ↔ application (সাধারণত REST API); application network-কে program করে।
- **Southbound API:** Controller ↔ switch; সবচেয়ে পরিচিত **OpenFlow** (ONF standard; switch-এ flow table-এ match → action entry বসায়, IANA port TCP 6653)। অন্য southbound: NETCONF, OVSDB।
- সুবিধা: centralized view, programmability, vendor-neutral, দ্রুত policy change। ঝুঁকি: controller single point of failure (তাই cluster), controller-এর security।
- **Controllers:** **OpenDaylight** (Linux Foundation, Java-ভিত্তিক, বহু southbound plugin), **ONOS** (Open Network Operating System, ONF; service provider network-এর জন্য high availability ও scale-এ focus)। Cisco ACI (APIC controller)-ও একটি vendor SDN solution।

### How does NFV differ from SDN?

| বিষয় | SDN | NFV |
| --- | --- | --- |
| মূল ধারণা | Control plane ও data plane **আলাদা** করা, centralized control | Dedicated hardware appliance-এর function-কে **software (VM/container)** হিসেবে চালানো |
| উদাহরণ | OpenFlow switch + controller | Virtual firewall, virtual router, virtual load balancer (VNF) |
| Standard body | ONF | **ETSI** (NFVI, VNF, MANO framework) |
| লক্ষ্য | Network programmability | Hardware খরচ কমানো, দ্রুত service deploy |

- দুটো একে অপরের পরিপূরক; একটি ছাড়া অন্যটি ব্যবহার করা যায়।

### What is SD-WAN?

- Branch office-কে একাধিক WAN transport (MPLS, broadband Internet, 4G/5G) একসাথে ব্যবহার করে যুক্ত করার SDN-ভিত্তিক approach।
- Central controller/orchestrator থেকে policy; **application-aware routing** (VoIP কম latency-র link-এ, backup traffic সস্তা link-এ); link-এর মধ্যে automatic failover; overlay tunnel সাধারণত IPsec দিয়ে encrypted।
- সুবিধা: শুধু MPLS-এর তুলনায় খরচ কম, zero-touch provisioning।

### What is VXLAN network virtualization?

**VXLAN** (RFC 7348) একটি overlay technology যা Layer 2 Ethernet frame-কে **UDP** (destination port **4789**) packet-এর ভেতরে encapsulate করে Layer 3 network পার করায় (MAC-in-UDP)। Encapsulate/decapsulate করে **VTEP** (VXLAN Tunnel Endpoint)। VLAN-এর 12-bit ID-তে মাত্র 4094টি usable segment, কিন্তু VXLAN-এর **24-bit VNI**-তে 2^24 = **16,777,216** segment, যা multi-tenant data center ও cloud-এ দরকার। Encapsulation-এ প্রায় 50 bytes overhead যোগ হয়, তাই underlay-তে MTU বাড়াতে হয় (যেমন 1550+ বা jumbo frame)। (VLAN-এর বিস্তারিত: Data Link Layer chapter)

**Exam trap:** SDN **control plane**-কে আলাদা করে centralize করে, data plane switch-এই থাকে। OpenFlow = **southbound** API (northbound নয়)। NFV = function virtualization (ETSI), SDN নয়। VXLAN VNI **24-bit**, VLAN ID **12-bit**।

---

## 149. How are networks designed for high availability?

### What is three-tier vs spine-leaf design?

| বিষয় | Three-tier (hierarchical) | Spine-leaf (Clos) |
| --- | --- | --- |
| Layers | **Core** (দ্রুত backbone switching), **Distribution** (routing, policy, ACL, VLAN aggregation), **Access** (end device সংযোগ, port security, PoE) | **Spine** (backbone) + **Leaf** (server/ToR switch) |
| Wiring | Tree; access → distribution → core | **প্রতিটি leaf প্রতিটি spine-এ** যুক্ত; leaf-leaf বা spine-spine link নেই |
| Traffic pattern | North-south (client ↔ server) এর জন্য উপযুক্ত | **East-west** (server ↔ server) traffic-এর জন্য উপযুক্ত |
| Latency | Path-এ hop সংখ্যা ভিন্ন হতে পারে | যেকোনো দুই leaf-এর মাঝে সবসময় leaf → spine → leaf (predictable) |
| Redundancy | STP blocked link থাকে | L3 + **ECMP**, সব link active |
| Scale | Core upgrade কঠিন | নতুন spine/leaf যোগ করে horizontally scale |
| ব্যবহার | Campus/enterprise LAN | Modern data center, cloud |

- ছোট network-এ core ও distribution একত্র করে **collapsed core** (two-tier)।

### What are FHRPs: HSRP vs VRRP vs GLBP?

Host-এর একটি মাত্র default gateway IP থাকে; সেই router নষ্ট হলে host বিচ্ছিন্ন। **FHRP (First Hop Redundancy Protocol)** একাধিক router-কে একটি **virtual IP + virtual MAC** share করায়, ফলে একটি fail করলে অন্যটি দায়িত্ব নেয় — host-এ কোনো পরিবর্তন লাগে না।

| Feature | HSRP | VRRP | GLBP |
| --- | --- | --- | --- |
| Standard | **Cisco proprietary** | **Open standard** (IETF, RFC 5798 = v3) | **Cisco proprietary** |
| Roles | Active / Standby | Master / Backup | AVG (Active Virtual Gateway) + AVF (forwarders) |
| Load balancing | না (per group একটি active; multiple group দিয়ে manual) | না (একইভাবে) | **হ্যাঁ** (একটি virtual IP, একাধিক virtual MAC, সর্বোচ্চ 4 AVF) |
| Multicast/transport | 224.0.0.2 (v1), UDP 1985 | 224.0.0.18, IP protocol 112 | 224.0.0.102, UDP 3222 |
| Virtual MAC (v1/IPv4) | `0000.0c07.acXX` | `0000.5e00.01XX` | `0007.b400.XXYY` |
| Default priority | 100 | 100 (IP owner = 255) | 100 |
| Preemption default | **Disabled** | **Enabled** | AVG preempt disabled |

### What are link aggregation and load balancing?

- **Link aggregation:** একাধিক physical link একত্র করে একটি logical link (Cisco: EtherChannel/port-channel) — bandwidth যোগ হয় এবং একটি link fail করলেও চলে। STP পুরো bundle-কে একটি link হিসেবে দেখে, তাই কোনো link block হয় না।
- **LACP** = IEEE **802.3ad** (এখন 802.1AX) open standard; modes **active**/**passive** (দুই পাশ passive হলে bundle হয় না)। **PAgP** = Cisco proprietary (desirable/auto)। সাধারণত সর্বোচ্চ 8 active link।
- Traffic bundle-এ **per-flow hash** (src/dst MAC/IP/port) দিয়ে ভাগ হয়, তাই একটি single flow একটি link-এর বেশি speed পায় না।
- **Load balancer** server farm-এ traffic ভাগ করে ও health check করে (বিস্তারিত: Client-Server Architecture chapter)।

### Why do documentation and change management matter?

- **Network diagram:** Physical (rack, cable, port) ও logical (VLAN, subnet, routing domain) — দুটোই হালনাগাদ রাখা।
- **IPAM (IP Address Management):** কোন subnet/IP কোথায় assigned, conflict এড়ানো; DHCP ও DNS-এর সাথে integrated হলে **DDI**। Open-source **NetBox** IPAM + DCIM source of truth হিসেবে জনপ্রিয়।
- Asset inventory, config backup, standard operating procedure (SOP), cable labeling।
- **Change management** (ITIL): Request for Change (RFC) → impact/risk assessment → **CAB** (Change Advisory Board) approval → **maintenance window**-এ implement → **rollback plan** প্রস্তুত → post-change verification ও documentation। অপরিকল্পিত change outage-এর অন্যতম প্রধান কারণ।

**Exam trap:** **HSRP = Cisco, VRRP = open standard**, আর **load balancing শুধু GLBP-তে**। VRRP-তে preemption default **enabled**, HSRP-তে **disabled**। LACP = **802.3ad** (802.1Q = VLAN tagging, 802.1D = STP)। Spine-leaf-এ leaf-leaf link থাকে না।

---

## 150. What are the basics of cloud networking?

Cloud provider-এর ভেতরে নিজের isolated virtual network তৈরি করা যায়; AWS ও GCP-তে একে **VPC (Virtual Private Cloud)**, Azure-এ **VNet** বলে।

### What are the core cloud networking components?

| Component | কাজ | মূল তথ্য |
| --- | --- | --- |
| **VPC / VNet** | Logically isolated private network, নিজস্ব CIDR block (যেমন 10.0.0.0/16) | Region-স্তরে; overlap এড়িয়ে CIDR plan করা জরুরি |
| **Public subnet** | Route table-এ **Internet Gateway (IGW)**-এর route আছে | Web server, load balancer, bastion host |
| **Private subnet** | IGW route নেই; Internet থেকে সরাসরি পৌঁছানো যায় না | Database, application server |
| **Security Group** | **Instance/ENI-level** virtual firewall | **Stateful** (return traffic auto-allow), **শুধু allow rule**, সব rule একসাথে evaluate |
| **Network ACL (NACL)** | **Subnet-level** firewall | **Stateless** (return traffic-এর জন্য আলাদা rule, ephemeral port), **allow + deny**, rule number ক্রমে প্রথম match |
| **NAT Gateway** | Private subnet-এর instance-কে **outbound** Internet access (update, API call) দেয় | Inbound connection শুরু করতে দেয় না; public subnet-এ বসে |
| **Site-to-site VPN** | On-premises ↔ VPC, **IPsec** tunnel over Internet | দ্রুত setup, সস্তা, Internet-নির্ভর latency |
| **Direct Connect** (AWS) / ExpressRoute (Azure) / Cloud Interconnect (GCP) | Dedicated **private physical** connection | Consistent latency, বেশি bandwidth, Internet বাইপাস; বেশি খরচ ও setup সময় |
| **VPC Peering / Transit Gateway** | VPC-VPC সংযোগ | Peering **non-transitive**; অনেক VPC হলে hub-and-spoke Transit Gateway |

- AWS প্রতিটি subnet-এ **5টি IP reserve** করে (প্রথম 4টি ও শেষেরটি), তাই /24 subnet-এ usable 256 − 5 = 251।
- Security group ও NACL দুটো স্তরেই filtering করা defense in depth (firewall-এর বিস্তারিত: Network Security chapter)।

**Exam trap:** **Security Group = stateful, instance-level, allow-only**; **NACL = stateless, subnet-level, allow + deny** — option-এ এগুলো অদলবদল থাকে। NAT gateway **outbound-only**; private subnet-কে Internet থেকে inbound access দেয় না। Direct Connect Internet-এর ওপর দিয়ে যায় না, VPN যায়।
