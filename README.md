# Awesome-Globally-Distributed-SQL-Database

# Top Globally Distributed SQL Database Ecosystem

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

## SaaS/Hosted Platforms

- **[Oracle Globally Distributed Database](https://oracle.com)**  
  Enterprise sharded and geo-distributed relational database enabling organizations to deploy a single logical database across global data centers with Raft replication, data-sovereignty pinning, and linear scalability.

- **[Google Cloud Spanner](https://google.com)**  
  Globally distributed, strongly consistent relational database utilizing TrueTime atomic clocks and Paxos consensus to deliver external consistency, 99.999% availability, and unlimited global horizontal scale.

- **[CockroachDB Cloud](https://cockroachlabs.com)**  
  Cloud-native distributed SQL database automatically range-sharding tables across global regions with Raft consensus, row-level geo-partitioning, and serializable ACID guarantees.

- **[YugabyteDB Aeon](https://yugabyte.com)**  
  Managed distributed PostgreSQL-compatible database delivering active-active multi-region writes, geo-partitioned data residency, and resilient Raft-replicated tablet sharding.

- **[TiDB Cloud](https://pingcap.com)**  
  Serverless and dedicated cloud HTAP database built on TiDB and TiKV providing MySQL compatibility, global multi-region placement rules, and real-time TiFlash columnar analytics.

- **[Azure Cosmos DB (for PostgreSQL & Globally Distributed)](https://microsoft.com)**  
  Multi-region globally distributed database service offering turnkey multi-master replication, tunable consistency models, and Citus-powered horizontal PostgreSQL sharding.

- **[Amazon Aurora Global Database & Aurora DSQL](https://amazon.com)**  
  Cloud-native relational database spanning multiple AWS regions with sub-second storage-level replication, <1-minute disaster-recovery promotion, and active-active distributed SQL (DSQL).

- **[Turso](https://turso.tech)**  
  Edge-hosted, globally distributed SQLite-compatible database platform built on open-source `libSQL` replicating embedded read replicas to dozens of edge locations worldwide.

- **[Neon](https://neon.tech)**  
  Serverless cloud PostgreSQL platform separating compute from multi-AZ cloud storage with instant copy-on-write database branching, read replicas, and scale-to-zero elasticity.

- **[Fauna (Document-Relational Distributed Cloud)](https://fauna.com)**  
  Globally distributed serverless database combining relational ACID transactions with flexible document modeling and Calvin-inspired deterministic consensus across regions.

## Open-Source GitHub Projects

- **[YugabyteDB (`yugabyte/yugabyte-db`)](https://github.com)**  
  Apache-2.0 open-source distributed PostgreSQL-compatible database built atop a Raft-replicated, auto-sharded DocDB storage engine supporting row-level geo-partitioning and active-active xCluster sync.

- **[CockroachDB (`cockroachdb/cockroach`)](https://github.com)**  
  BSL-1.1 / open-source cloud-native distributed SQL database written in Go automatically splitting data into 64 MB Raft-replicated ranges with multi-region survival goals and serializable transactions.

- **[TiDB (`pingcap/tidb`) & TiKV (`tikv/tikv`)](https://github.com)**  
  Apache-2.0 CNCF graduated distributed NewSQL HTAP database combining a stateless MySQL-protocol SQL layer (TiDB in Go) with a Raft-replicated transactional key-value store (TiKV in Rust) and Placement Rules in SQL.

- **[OceanBase (`oceanbase/oceanbase`)](https://github.com)**  
  Apache-2.0 enterprise-grade distributed relational database built in C++ with Paxos consensus, geo-distributed multi-zone deployment ("Three Regions, Five Centers"), and MySQL/Oracle compatibility.

- **[Vitess (`vitessio/vitess`)](https://github.com)**  
  CNCF graduated Apache-2.0 horizontal sharding and clustering system for MySQL (powering PlanetScale, Slack, and YouTube) supporting geo-sharded keyspaces, VTGate routing, and VReplication.

- **[Citus (`citusdata/citus`)](https://github.com)**  
  AGPL-3.0 PostgreSQL extension transforming Postgres into a horizontally sharded distributed database via hash-distributed tables, reference tables, and parallel scatter-gather execution.

- **[libSQL (`tursodatabase/libsql`)](https://github.com)**  
  MIT-licensed open-source fork of SQLite created by Turso adding primary-to-edge replication (`sqld`), WebSockets/HTTP wire protocols, WebAssembly UDFs, and embedded read replicas.

- **[Neon (`neondatabase/neon`)](https://github.com)**  
  Apache-2.0 open-source serverless PostgreSQL storage engine separating stateless Postgres compute from a distributed, copy-on-write `Pageserver` and Raft-like `Safekeepers` WAL service.

- **[Apache ShardingSphere (`apache/shardingsphere`)](https://github.com)**  
  Apache-2.0 distributed database ecosystem acting as a transparent proxy or JDBC driver to shard, read-write split, and geo-route existing MySQL, PostgreSQL, and SQL Server clusters.

- **[rqlite (`rqlite/rqlite`)](https://github.com)**  
  MIT-licensed lightweight, user-friendly distributed relational database built on SQLite and HashiCorp Raft consensus for fault-tolerant, globally replicated metadata and edge clusters.

- **[Dqlite (`canonical/dqlite`)](https://github.com)**  
  LGPL-3.0 high-availability, Raft-replicated SQLite engine written in C by Canonical featuring automatic leader election, streaming snapshots, and zero external dependencies.

- **[LiteFS (`superfly/litefs`)](https://github.com)**  
  Apache-2.0 FUSE-based distributed file system transparently intercepting SQLite transactions and replicating WAL frames across globally distributed edge nodes.

- **[pglogical (`2ndQuadrant/pglogical`)](https://github.com)**  
  PostgreSQL-licensed logical streaming replication extension enabling multi-master bidirectional replication, selective table synchronization, and cross-region PostgreSQL topologies.

- **[CloudNativePG (`cloudnative-pg/cloudnative-pg`)](https://github.com)**  
  CNCF sandbox Apache-2.0 Kubernetes operator supporting multi-cluster PostgreSQL disaster recovery, synchronous quorum standbys, and continuous S3/GCS WAL archiving.

- **[FoundationDB (`apple/foundationdb`)](https://github.com)**  
  Apache-2.0 distributed, ordered transactional key-value store engineered by Apple with strict serializability and deterministic simulation testing—powering SQL layers like Record Layer.

- **[CrateDB (`crate/crate`)](https://github.com)**  
  Apache-2.0 distributed SQL database combining relational SQL querying with Lucene-backed automatic sharding and geo-partitioning for global time-series and IoT workloads.

- **[OrioleDB (`orioledb/orioledb`)](https://github.com)**  
  MIT-licensed cloud-native storage engine for PostgreSQL eliminating transaction ID wraparound and buffer-mapping bottlenecks with undo logs and decoupled S3 object storage.

### Additional Strong Open-Source Options

- **[ClickHouse (`ClickHouse/ClickHouse`)](https://github.com)** and **[StarRocks (`StarRocks/starrocks`)](https://github.com)** for geo-distributed, replicated MPP columnar SQL OLAP engines querying billions of rows globally in sub-second latency.
- **[Patroni (`patroni/patroni`)](https://github.com)** for automating cross-region standby cascading replication and consensus-backed PostgreSQL failover across cloud availability zones.
