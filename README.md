![Awesome Globally Distributed SQL Database](assets/banner.svg)

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://igg.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=iithub" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🌐 Awesome-Globally-Distributed-SQL-Database

## 🚀 Top Globally Distributed SQL Database Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Geo-Distributed NewSQL Engines, Raft/Paxos Consensus Quorum, Row-Level Geo-Partitioning, Active-Active Multi-Region OLTP & Edge-Replicated SQL*  

**Last updated: December 2026**



This repository tracks notable **SaaS platforms / managed cloud database services** and **open-source projects** for **Globally Distributed SQL Databases**. These systems span multiple geographic regions and availability zones while presenting a unified relational SQL interface—using Raft/Paxos distributed consensus, hybrid logical clocks (HLC/TrueTime), row-level geo-partitioning (pinning user data to local jurisdictions for low latency and GDPR/DPDP data residency), and active-active multi-region writes with strict ACID serializability.



**Examples** include Oracle Globally Distributed Database, Google Cloud Spanner, CockroachDB Cloud, YugabyteDB Aeon, TiDB Cloud, Fauna (Serverless Document-Relational), Azure Cosmos DB (for PostgreSQL / Distributed), Amazon Aurora Global Database (and Aurora DSQL), Turso, and Neon (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for Spanner-class geo-distributed NewSQL databases (`YugabyteDB`, `CockroachDB`, `TiDB`, `OceanBase`), horizontal MySQL/PostgreSQL sharding & multi-region routing (`Vitess`, `Citus`, `Apache ShardingSphere`, `pglogical`), edge-replicated & Raft-consensus SQLite engines (`libSQL / Turso OSS`, `rqlite`, `Dqlite`, `LiteFS`), and cloud-native serverless/storage-separated Postgres (`Neon`, `OrioleDB`, `CloudNativePG`) — ideal for distributed systems architects, global SaaS builders, DBAs, and SREs.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## 📊 Sector Overview & Market Dynamics

The globally distributed SQL and NewSQL database market is estimated at **$17B–$18B+ in 2026** (growing at ~15%–22% CAGR), driven by multi-cloud resilience, strict data-residency laws, and low-latency global AI workloads. The sector exhibits a **hybrid structure**: cloud infrastructure and managed-service revenue are **heavily concentrated** among hyperscalers (AWS, Microsoft Azure, Google Cloud, Oracle), while the specialized distributed SQL and open-source engine layer remains **moderately fragmented** with fierce innovation from independent vendors and CNCF/open-source projects.

## ☁️ SaaS/Hosted Platforms

| Product | Description | Starting Price | Free Tier / Trial Limits | Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| **[Azure Cosmos DB (for PostgreSQL & Globally Distributed)](https://microsoft.com)** | Multi-region globally distributed database service offering turnkey multi-master replication, tunable consistency models, and Citus-powered horizontal PostgreSQL sharding. | **$13.94/mo** (~$0.019/hr) for 1 vCore Burstable single-node; **$160.94/mo** for 2 vCore Standard | **No dedicated free tier** for PostgreSQL clusters; new Azure Free Accounts get **$200 credit for 30 days**. | **~$3.1T+ Market Cap** (Microsoft; ~$245B+ annual revenue) |
| **[Amazon Aurora Global Database & Aurora DSQL](https://amazon.com)** | Cloud-native relational database spanning multiple AWS regions with sub-second storage-level replication, <1-minute disaster-recovery promotion, and active-active distributed SQL (DSQL). | **Aurora DSQL:** **$8.00 / 1M DPUs** + **$0.33/GB-mo**; **Aurora Serverless v2:** **$0.12/ACU-hr** (~$50–$70/mo min provisioned) | **Aurora DSQL Always Free:** **100,000 DPUs/mo** + **1 GB storage/mo** permanently free. | **~$2.3T+ Market Cap** (Amazon; ~$600B+ annual revenue) |
| **[Google Cloud Spanner](https://google.com)** | Globally distributed, strongly consistent relational database utilizing TrueTime atomic clocks and Paxos consensus to deliver external consistency, 99.999% availability, and unlimited global horizontal scale. | **$0.030/hr** per 100 processing units (Standard edition, ~$60–$70/mo minimal single-region config) | **90-day Free Trial:** Up to **10 GB storage** free on a Spanner trial instance + **$300 GCP credit**. | **~$2.1T+ Market Cap** (Alphabet/Google; ~$340B+ annual revenue) |
| **[Oracle Globally Distributed Database](https://oracle.com)** | Enterprise sharded and geo-distributed relational database enabling organizations to deploy a single logical database across global data centers with Raft replication, data-sovereignty pinning, and linear scalability. | **$0.3864/ECPU/hr** (License Included) or **$0.0928/ECPU/hr** (BYOL) for Dedicated Autonomous | **No dedicated Always Free** for multi-shard distributed topology; **Autonomous DB Always Free** gives **2 DBs, 1 OCPU, 20 GB each** (30 sessions max, 7-day inactivity pause). | **~$450B+ Market Cap** (Oracle; ~$55B+ annual revenue) |
| **[CockroachDB Cloud](https://cockroachlabs.com)** | Cloud-native distributed SQL database automatically range-sharding tables across global regions with Raft consensus, row-level geo-partitioning, and serializable ACID guarantees. | **Basic:** **$0/mo** (pay-as-you-go); **Standard:** **$0.18/hr** (2 vCPUs); **Advanced:** **$0.60/hr** (4 vCPUs) | **Always Free (Basic):** **50M Request Units/mo** + **10 GiB storage/mo** ($15/mo credit); **30-day trial** with **$400 credit**. | **$5B Valuation** (Cockroach Labs; ~$161M est. revenue) |
| **[TiDB Cloud](https://pingcap.com)** | Serverless and dedicated cloud HTAP database built on TiDB and TiKV providing MySQL compatibility, global multi-region placement rules, and real-time TiFlash columnar analytics. | **Serverless:** **$0/mo**, then **$0.10 / 1M RUs** + **$0.20/GiB-mo** row storage + **$0.05/GiB-mo** columnar | **Always Free (Serverless):** Up to **5 instances**, **250M RUs/mo**, **25 GiB row storage**, **25 GiB columnar storage** (no credit card required). | **$3B Valuation** (PingCAP; ~$70M est. revenue) |
| **[YugabyteDB Aeon](https://yugabyte.com)** | Managed distributed PostgreSQL-compatible database delivering active-active multi-region writes, geo-partitioned data residency, and resilient Raft-replicated tablet sharding. | **Standard:** **$125/vCPU/mo** (~$0.17/hr) + **$0.10/GB-mo** disk; **Professional:** **$167/vCPU/mo** | **Always Free Sandbox:** **1 cluster** (2 vCPUs, 4 GB RAM, **10 GB storage**, 15 connections, pauses after 10 days inactivity); **14-day trial** for Dedicated. | **$1.3B Valuation** (Yugabyte; ~$45M–$112M est. revenue) |
| **[Neon](https://neon.tech)** | Serverless cloud PostgreSQL platform separating compute from multi-AZ cloud storage with instant copy-on-write database branching, read replicas, and scale-to-zero elasticity. | **Launch:** **$0.106/CU-hr** compute + **$0.35/GB-mo** storage (no fixed monthly minimum) | **Always Free:** Up to **100 projects**, **1 GB storage/project** (~20 GB aggregate), **100 CU-hours/mo** (no credit card required). | **~$1B Acquisition Valuation** (acquired by Databricks; ~$25M–$46M est. ARR) |
| **[Turso](https://turso.tech)** | Edge-hosted, globally distributed SQLite-compatible database platform built on open-source `libSQL` replicating embedded read replicas to dozens of edge locations worldwide. | **Developer:** **$4.99/mo** (billed yearly); **Scaler:** **$29/mo** | **Always Free:** Up to **100 databases**, **5 GB total storage**, **500M row reads/mo**, **10M row writes/mo**. | **~$13M Est. Valuation** (acquired by Supabase in Oct 2026; ~$3.4M est. ARR) |



- **[Fauna (Document-Relational Distributed Cloud)](https://fauna.com)**  

  Globally distributed serverless database combining relational ACID transactions with flexible document modeling and Calvin-inspired deterministic consensus across regions.



## 🛠️ Open-Source GitHub Projects

- **[ClickHouse (`ClickHouse/ClickHouse`)](https://github.com/ClickHouse/ClickHouse)** [![GitHub stars](https://img.shields.io/github/stars/ClickHouse/ClickHouse?style=social&color=white)](https://github.com/ClickHouse/ClickHouse/stargazers)  
  Apache-2.0 geo-distributed, replicated MPP columnar SQL OLAP engine querying billions of rows globally in sub-second latency.

- **[TiDB (`pingcap/tidb`)](https://github.com/pingcap/tidb)** [![GitHub stars](https://img.shields.io/github/stars/pingcap/tidb?style=social&color=white)](https://github.com/pingcap/tidb/stargazers)  
  Apache-2.0 CNCF graduated distributed NewSQL HTAP database combining a stateless MySQL-protocol SQL layer (TiDB in Go) with a Raft-replicated transactional key-value store (TiKV in Rust) and Placement Rules in SQL.

- **[CockroachDB (`cockroachdb/cockroach`)](https://github.com/cockroachdb/cockroach)** [![GitHub stars](https://img.shields.io/github/stars/cockroachdb/cockroach?style=social&color=white)](https://github.com/cockroachdb/cockroach/stargazers)  
  BSL-1.1 / open-source cloud-native distributed SQL database written in Go automatically splitting data into 64 MB Raft-replicated ranges with multi-region survival goals and serializable transactions.

- **[Dolt (`dolthub/dolt`)](https://github.com/dolthub/dolt)** [![GitHub stars](https://img.shields.io/github/stars/dolthub/dolt?style=social&color=white)](https://github.com/dolthub/dolt/stargazers)  
  Apache-2.0 Git-for-data SQL database with MySQL compatibility, distributed branch/merge workflows, and multi-region replication.

- **[Neon (`neondatabase/neon`)](https://github.com/neondatabase/neon)** [![GitHub stars](https://img.shields.io/github/stars/neondatabase/neon?style=social&color=white)](https://github.com/neondatabase/neon/stargazers)  
  Apache-2.0 open-source serverless PostgreSQL storage engine separating stateless Postgres compute from a distributed, copy-on-write `Pageserver` and Raft-like `Safekeepers` WAL service.

- **[Vitess (`vitessio/vitess`)](https://github.com/vitessio/vitess)** [![GitHub stars](https://img.shields.io/github/stars/vitessio/vitess?style=social&color=white)](https://github.com/vitessio/vitess/stargazers)  
  CNCF graduated Apache-2.0 horizontal sharding and clustering system for MySQL (powering PlanetScale, Slack, and YouTube) supporting geo-sharded keyspaces, VTGate routing, and VReplication.

- **[Apache ShardingSphere (`apache/shardingsphere`)](https://github.com/apache/shardingsphere)** [![GitHub stars](https://img.shields.io/github/stars/apache/shardingsphere?style=social&color=white)](https://github.com/apache/shardingsphere/stargazers)  
  Apache-2.0 distributed database ecosystem acting as a transparent proxy or JDBC driver to shard, read-write split, and geo-route existing MySQL, PostgreSQL, and SQL Server clusters.

- **[rqlite (`rqlite/rqlite`)](https://github.com/rqlite/rqlite)** [![GitHub stars](https://img.shields.io/github/stars/rqlite/rqlite?style=social&color=white)](https://github.com/rqlite/rqlite/stargazers)  
  MIT-licensed lightweight, user-friendly distributed relational database built on SQLite and HashiCorp Raft consensus for fault-tolerant, globally replicated metadata and edge clusters.

- **[libSQL (`tursodatabase/libsql`)](https://github.com/tursodatabase/libsql)** [![GitHub stars](https://img.shields.io/github/stars/tursodatabase/libsql?style=social&color=white)](https://github.com/tursodatabase/libsql/stargazers)  
  MIT-licensed open-source fork of SQLite created by Turso adding primary-to-edge replication (`sqld`), WebSockets/HTTP wire protocols, WebAssembly UDFs, and embedded read replicas.

- **[TiKV (`tikv/tikv`)](https://github.com/tikv/tikv)** [![GitHub stars](https://img.shields.io/github/stars/tikv/tikv?style=social&color=white)](https://github.com/tikv/tikv/stargazers)  
  CNCF graduated Apache-2.0 distributed transactional key-value database written in Rust using Raft consensus, serving as the storage engine for TiDB and geo-distributed SQL workloads.

- **[FoundationDB (`apple/foundationdb`)](https://github.com/apple/foundationdb)** [![GitHub stars](https://img.shields.io/github/stars/apple/foundationdb?style=social&color=white)](https://github.com/apple/foundationdb/stargazers)  
  Apache-2.0 distributed, ordered transactional key-value store engineered by Apple with strict serializability and deterministic simulation testing—powering SQL layers like Record Layer.

- **[Apache Doris (`apache/doris`)](https://github.com/apache/doris)** [![GitHub stars](https://img.shields.io/github/stars/apache/doris?style=social&color=white)](https://github.com/apache/doris/stargazers)  
  Apache-2.0 modern MPP analytical SQL database for real-time analytics with MySQL protocol compatibility and distributed storage-compute separation.

- **[Citus (`citusdata/citus`)](https://github.com/citusdata/citus)** [![GitHub stars](https://img.shields.io/github/stars/citusdata/citus?style=social&color=white)](https://github.com/citusdata/citus/stargazers)  
  AGPL-3.0 PostgreSQL extension transforming Postgres into a horizontally sharded distributed database via hash-distributed tables, reference tables, and parallel scatter-gather execution.

- **[StarRocks (`StarRocks/starrocks`)](https://github.com/StarRocks/starrocks)** [![GitHub stars](https://img.shields.io/github/stars/StarRocks/starrocks?style=social&color=white)](https://github.com/StarRocks/starrocks/stargazers)  
  Apache-2.0 next-generation sub-second MPP SQL database for real-time, multi-dimensional, and geo-distributed OLAP analytics.

- **[YugabyteDB (`yugabyte/yugabyte-db`)](https://github.com/yugabyte/yugabyte-db)** [![GitHub stars](https://img.shields.io/github/stars/yugabyte/yugabyte-db?style=social&color=white)](https://github.com/yugabyte/yugabyte-db/stargazers)  
  Apache-2.0 open-source distributed PostgreSQL-compatible database built atop a Raft-replicated, auto-sharded DocDB storage engine supporting row-level geo-partitioning and active-active xCluster sync.

- **[OceanBase (`oceanbase/oceanbase`)](https://github.com/oceanbase/oceanbase)** [![GitHub stars](https://img.shields.io/github/stars/oceanbase/oceanbase?style=social&color=white)](https://github.com/oceanbase/oceanbase/stargazers)  
  Apache-2.0 enterprise-grade distributed relational database built in C++ with Paxos consensus, geo-distributed multi-zone deployment ("Three Regions, Five Centers"), and MySQL/Oracle compatibility.

- **[CloudNativePG (`cloudnative-pg/cloudnative-pg`)](https://github.com/cloudnative-pg/cloudnative-pg)** [![GitHub stars](https://img.shields.io/github/stars/cloudnative-pg/cloudnative-pg?style=social&color=white)](https://github.com/cloudnative-pg/cloudnative-pg/stargazers)  
  CNCF sandbox Apache-2.0 Kubernetes operator supporting multi-cluster PostgreSQL disaster recovery, synchronous quorum standbys, and continuous S3/GCS WAL archiving.

- **[Patroni (`patroni/patroni`)](https://github.com/patroni/patroni)** [![GitHub stars](https://img.shields.io/github/stars/patroni/patroni?style=social&color=white)](https://github.com/patroni/patroni/stargazers)  
  MIT-licensed template for PostgreSQL High Availability automating cross-region standby cascading replication and consensus-backed failover across cloud availability zones.

- **[LiteFS (`superfly/litefs`)](https://github.com/superfly/litefs)** [![GitHub stars](https://img.shields.io/github/stars/superfly/litefs?style=social&color=white)](https://github.com/superfly/litefs/stargazers)  
  Apache-2.0 FUSE-based distributed file system transparently intercepting SQLite transactions and replicating WAL frames across globally distributed edge nodes.

- **[CrateDB (`crate/crate`)](https://github.com/crate/crate)** [![GitHub stars](https://img.shields.io/github/stars/crate/crate?style=social&color=white)](https://github.com/crate/crate/stargazers)  
  Apache-2.0 distributed SQL database combining relational SQL querying with Lucene-backed automatic sharding and geo-partitioning for global time-series and IoT workloads.

- **[Dqlite (`canonical/dqlite`)](https://github.com/canonical/dqlite)** [![GitHub stars](https://img.shields.io/github/stars/canonical/dqlite?style=social&color=white)](https://github.com/canonical/dqlite/stargazers)  
  LGPL-3.0 high-availability, Raft-replicated SQLite engine written in C by Canonical featuring automatic leader election, streaming snapshots, and zero external dependencies.

- **[OrioleDB (`orioledb/orioledb`)](https://github.com/orioledb/orioledb)** [![GitHub stars](https://img.shields.io/github/stars/orioledb/orioledb?style=social&color=white)](https://github.com/orioledb/orioledb/stargazers)  
  MIT-licensed cloud-native storage engine for PostgreSQL eliminating transaction ID wraparound and buffer-mapping bottlenecks with undo logs and decoupled S3 object storage.

- **[pglogical (`2ndQuadrant/pglogical`)](https://github.com/2ndQuadrant/pglogical)** [![GitHub stars](https://img.shields.io/github/stars/2ndQuadrant/pglogical?style=social&color=white)](https://github.com/2ndQuadrant/pglogical/stargazers)  
  PostgreSQL-licensed logical streaming replication extension enabling multi-master bidirectional replication, selective table synchronization, and cross-region PostgreSQL topologies.

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Globally-Distributed-SQL-Database&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Globally-Distributed-SQL-Database&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome-Globally-Distributed-SQL-Database**! If you found this curated list helpful, please consider **starring** ⭐, **forking** 🍴, and **sharing** 📢 this repository with your network.

If you'd like to support the ongoing maintenance of this project, you can also [buy me a coffee / sponsor on GitHub](https://github.com/sponsors/ishandutta2007) ☕.
