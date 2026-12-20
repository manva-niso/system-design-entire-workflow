# System Design & CS Visual Learning Atlas

**Live Page:** **https://manva-niso.github.io/system-design-entire-workflow/**

A single-file, zero-dependency interactive visual atlas covering **114 interactive flows** (**97** step-by-step visual flow lessons + **17** full Blueprint workflows) across **Computer Networks, Cloud & AWS, Databases, System Design, Distributed Systems, LLD & Patterns, OS Internals, Security, and Data & ML**.

> Everything runs 100% locally in your browser — you can also download `index.html` and open it offline anytime.

---

## How to Approach This (Step-by-Step)

1. **Click `Start Step 1 →` (`Internet → AWS Flow`)**  
   Trace a real request from browser tap → ARP/DHCP → NAT → DNS (Route 53) → TLS 1.3 (ACM) → HTTP/3 → CloudFront + WAF → ALB/API Gateway → EKS/Lambda → Redis/Postgres/Mongo/S3 → SQS/Kafka.
2. **Learn `Which DB Used Where?`**  
   Use the interactive selector to build instant intuition for **Redis, PostgreSQL/Aurora, MongoDB/DocumentDB, DynamoDB, Cassandra, Elasticsearch/OpenSearch, pgvector/Pinecone, ClickHouse/Redshift, and S3**.
3. **Go deep with interactive controls inside every lesson**
   - **`ELI5`** — swaps actors/steps to everyday analogies
   - **`What-if`** — injects failures (lost packet, SYN flood, cache stampede, region down, public S3 leak, OOM worker)
   - **`Grill`** — say your answer out loud to 3-layer-deep follow-ups (`Scale 10×`, `Failure / DR`, `Trade-offs`) before clicking *Reveal Strong Answer*
   - **`Quiz`** — quick visual check that fills your mastery ring (`0/97 → 97/97`, saved in `localStorage`)
   - **`Next Lesson →` / `Next Unstudied →`** — glide straight through without losing your place
4. **Master the `70 Problems → 8 Patterns` map**  
   Instead of memorizing 70 separate diagrams, learn how classic interview prompts (*Netflix, Uber, BookMyShow, RedBus, AirBNB, WhatsApp, Twitter, Google Docs, Dropbox, Job Scheduler, Splitwise, Vending Machine, ATM, Concurrent HashMap*, etc.) combine **8 reusable patterns**.
5. **Use the `Blueprint` button (top right)**  
   Switch anytime to the classic 50-node architecture canvas with the **17 end-to-end workflows**, **Architectural Dictionary (34 terms)**, **Scale & Capacity Math Calculator**, and **Latency Cheatsheet**.

---

## Recommended Study Tracks

| Track | Click in Atlas | Best For |
|---|---|---|
| **Internet → AWS (11 steps)** | `Paths → Internet→AWS` | Understanding how the real web & cloud connect end-to-end |
| **Which DB Path (6 lessons)** | `Paths → Which DB` | Choosing Redis vs Postgres vs Mongo vs Dynamo vs OpenSearch vs S3 |
| **CN Exam Path (6 golden lessons)** | `Paths → CN Exam` | Worked CRC, Stop-and-Wait, GBN vs SR, Subnetting, Distance Vector, TCP Handshake |
| **Interview Path** | `Paths → Interview` | Core HLD + LLD + `70 Problems → 8 Patterns` + `Grill` mode |

---

## What All to Study (All 10 Branches — 114 Flows)

| Branch | Count | Topics Covered |
|---|---|---|
| **Networks** | **28** | OSI/Encapsulation, Topologies, Delay & BDP, Media & RJ-45, Line Coding, CRC (worked), Bit Stuffing (worked), Hamming (7,4), Stop-and-Wait, GBN vs SR (compare), CSMA/CD & CA, Switch MAC Learning, STP, IPv4 Subnetting (worked), Distance Vector (draggable graph), OSPF Dijkstra, BGP Path Vector, ARP & DHCP, NAT/PAT, TCP Handshake + FSM, Teardown, Congestion Control, TCP vs QUIC, Socket API, DNS (Route 53), HTTP 1.1→3, SMTP/IMAP, WebRTC ICE |
| **System Design & Case Studies** | **18** | 7-Step Wheel, Scale Math, LB Algos, Cache Patterns, Cache Stampede, URL Shortener, WhatsApp, Uber Dispatch, Ticket Seat Lock, **70 Problems → 8 Patterns**, **Job Scheduler**, **Google Docs (CRDT/OT)**, **Dropbox / Drive**, **YouTube Like Counter**, **Amazon Cart & Promo API**, **Zomato / Swiggy**, **Rate Limiter**, **Netflix ABR** |
| **Cloud & AWS** | **6** | Internet→AWS Full Flow, S3 Buckets & Presigned URLs (lifecycle tiers & OAC), VPC & NAT/VPCE, EC2 vs ECS vs Lambda, SQS vs SNS vs Kafka (MSK), IAM/KMS & Secrets |
| **Databases** | **12** | **Which DB Used Where?**, Redis Cache-Aside, Postgres ACID & WAL, MongoDB Docs, DynamoDB & Sharding, OpenSearch & Vector RAG, B+ Tree Splits, LSM Tree & Compaction, WAL & ARIES, 1NF→BCNF, MVCC & 2PL, Sharding |
| **LLD & Patterns** | **12** | SOLID Five, UML Kit, Creational (5), Structural (7), Behavioral (10), Parking Lot, Elevator FSM, LRU Cache O(1), **Splitwise**, **Vending Machine (3 Roles)**, **ATM at Scale**, **Concurrent HashMap** |
| **Distributed** | **7** | CAP & PACELC, Raft Consensus, 2PC vs Saga, Vector Clocks, Kafka Partitions, Consistent Hashing, Bloom Filter |
| **OS Internals** | **7** | CPU Scheduling, Processes/Threads/IPC, Banker's Algorithm, Paging/TLB/Page Fault, Page Replacement (Belady), epoll & C10K, Containers & Namespaces |
| **Security** | **4** | TLS 1.3 (ACM), OAuth 2.0 + PKCE, Firewalls & DMZ, SYN Flood & DDoS |
| **Data & ML** | **3** | RAG Pipeline, LLM Serving & KV Cache, Lakehouse Medallion ETL |
| **Core Flows (Legacy Blueprint)** | **17** | All 17 full-stack Blueprint scenarios intact |

### Pair This Atlas With (For Full Interview Loops)
This Atlas builds strong visual mental models for **architecture, networking, AWS, DB selection, and CS fundamentals**. To clear the complete engineering interview loop, pair it with:
1. **DSA / LeetCode** coding practice
2. **Implementing 8–10 LLD problems** in code under a timer (with concurrency)
3. **Blank-page mock system design** sessions defending trade-offs & numbers out loud
4. **Deep dives on your own projects** (real bugs, metrics, schema choices, and failures)

---

## Repository Files

- `index.html` — self-contained interactive Visual Learning Atlas (deployed via GitHub Pages)
- `systems-map.md` — 9-volume written master reference & syllabus
- `COVERAGE.md` — branch-by-branch count of all 114 live flows
- `TESTS.md` — lint, unit test (`3,551 passed, 0 failed`), and visual verification summary
- `AUDIT.md` — architecture audit & reuse notes

## Keyboard Shortcuts

- `←` / `→` — Previous / Next step
- `Space` — Play / Pause flow
- `/` — Fuzzy jump search
- `Esc` — Back to Atlas / close modal
