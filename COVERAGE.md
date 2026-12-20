# COVERAGE.md — Complete 100% Live Atlas (0 Planned Dead Ends)

**Total live interactive flows:** **101** (**84** visual flow lessons + **17** legacy Blueprint workflows)  
**Planned / dead-end leaf nodes in `MINDMAP`:** **0**  
**Total `MINDMAP` branches:** **10** (every node opens a live lesson or workflow)

## Live Lesson Counts by Branch

| Branch | Live Lessons | Highlights |
|---|---|---|
| **Networks** (`networks`) | **29** | OSI/Encapsulation, Topologies, Delay & BDP, RJ-45 Cabling, Line Coding, CRC (worked), Bit Stuffing (worked), Hamming (7,4), Stop-and-Wait (what-if), GBN vs SR (compare), CSMA/CD & CA, Switch MAC Learning, STP, IPv4 Subnetting (worked), Distance Vector (draggable graph), OSPF Dijkstra, BGP Path Vector, ARP & DHCP, NAT/PAT, TCP Handshake + FSM, TCP Teardown, TCP Congestion, TCP vs QUIC, Socket API, DNS (Route 53), HTTP 1.1→3, SMTP/IMAP, WebRTC ICE |
| **Cloud & AWS** (`cloud-aws`) | **6** | Internet→AWS Full Flow (region failover), S3 Buckets & Presigned URLs (lifecycle cost bars + OAC), AWS VPC & NAT/VPCE, EC2 vs ECS vs Lambda, SQS vs SNS vs Kafka (MSK), IAM/KMS & Secrets |
| **Databases** (`databases`) | **12** | **Which DB Used Where?** interactive selector (Redis, PostgreSQL, MongoDB, DynamoDB, Cassandra, Elasticsearch/OpenSearch, pgvector/Pinecone, ClickHouse/Snowflake, S3), Redis Cache-Aside, Postgres ACID & WAL, MongoDB Docs, DynamoDB & Sharding, OpenSearch & Vector RAG, B+ Tree, LSM Tree & Compaction, WAL & ARIES, 1NF→BCNF, MVCC & 2PL, Sharding |
| **System Design** (`system-design`) | **9** | 7-Step Wheel, Scale Math, LB Algorithms, Cache Patterns, Cache Stampede, URL Shortener, WhatsApp Chat, Uber Geo Dispatch, Ticket Seat Lock |
| **Distributed Systems** (`distributed`) | **7** | CAP & PACELC, Raft Election, 2PC vs Saga, Vector Clocks, Kafka Internals, Consistent Hashing, Bloom Filter |
| **Low-Level Design** (`lld`) | **8** | SOLID Five, UML Reading Kit, Creational (5), Structural (7), Behavioral (10), Parking Lot, Elevator FSM, LRU Cache O(1) |
| **Operating Systems** (`os`) | **7** | CPU Scheduling, Processes/Threads/IPC, Banker's Deadlock Algo, Paging/TLB/Fault, Page Replacement (Belady), epoll & C10K, Containers & Namespaces |
| **Security** (`security`) | **4** | TLS 1.3 Handshake (ACM), OAuth 2.0 + PKCE, Firewalls & DMZ, SYN Flood & DDoS |
| **Data & ML** (`data-ml`) | **3** | RAG Pipeline, LLM Serving & KV Cache, Lakehouse Medallion ETL |
| **Existing Flows** (`existing-flows`) | **17** | All 17 legacy Blueprint workflows live & intact |

> Note: Count across `LESSONS` object keys = **84** unique live lessons (`t-` 60 + `cn.`/`aws.`/`db.` 24 = **84**). Count across `Existing Flows` = **17** legacy `SCENARIOS`. Total interactive flows = **101**.
