# MySQL Percona XtraDB Cluster: Three-Node Architecture Study

## 1. Overview

This project documents my study of a three-node MySQL Percona XtraDB Cluster (PXC) architecture during my Database Administration internship at Istanbul Metropolitan Municipality (IMM). The focus is on how a Galera-based cluster coordinates database nodes, replicates changes, and supports availability. This is a conceptual portfolio document, not a deployment guide or claim of production operation.

## 2. Objectives

- Understand the purpose of a multi-node database cluster.
- Describe Galera-based replication at a high level.
- Relate node membership and consistency to high availability.
- Distinguish cluster concepts from the specific operational details that are not public in this portfolio.

## 3. Technologies and Components

- **MySQL:** relational database platform.
- **Percona XtraDB Cluster:** a MySQL-compatible clustered database distribution that integrates Galera-based synchronous replication.
- **Galera replication concepts:** coordinate writes and consistency across participating nodes.
- **Three database nodes:** the studied logical cluster shape; no hostnames, addresses, sizing, versions, or deployment settings are published.

## 4. Conceptual Architecture

```mermaid
flowchart LR
    A[Application or database client] --> N1[MySQL PXC node 1]
    A --> N2[MySQL PXC node 2]
    A --> N3[MySQL PXC node 3]
    N1 <-->|Cluster communication and replication| N2
    N2 <-->|Cluster communication and replication| N3
    N3 <-->|Cluster communication and replication| N1
```

This diagram communicates the three-node cluster concept only. It does not assert a particular client-routing layer, network topology, quorum configuration, or production setup.

## 5. Workflow and Technical Concepts

A clustered database is more than several independent MySQL servers. Participating nodes exchange cluster state and coordinate changes so that membership and consistency can be managed as nodes join, leave, or experience issues. Galera-based replication is designed to provide synchronous replication semantics, with writes subject to cluster-level coordination and consistency checks. This differs conceptually from treating asynchronous copies as interchangeable without regard to their state.

High availability depends on the state and membership of the cluster, not simply on the number of machines. Node availability, cluster communication, quorum/primary-component behavior, and the ability to accept or apply changes affect whether service can continue safely. These are concepts studied; this portfolio does not document exact failure handling settings or claim that I executed failover tests.

## 6. Practical Exposure

My exposure included studying a three-node MySQL Percona XtraDB Cluster architecture and learning about replication, node membership, consistency, and high availability. This page presents those concepts for portfolio purposes.

## 7. My Contributions

- Studied the cluster architecture and its core components.
- Organized the learning into a public, conceptual technical explanation.
- Kept the documentation separate from institution-specific configuration or operational records.

I do not claim independent design, deployment, production operation, or maintenance of the cluster.

## 8. Key Learnings

- A clustered database relies on communication and coordinated state, not just duplicated database processes.
- Replication and consistency are related but distinct concerns.
- Membership and the health of the cluster influence availability decisions.
- High availability designs must account for safe behavior during partial failures.

## 9. Scope and Limitations

This page is based on study, technical exploration, observation, and practical exposure during an internship. It is not a runbook, implementation record, benchmark, or validation report. No versions, node details, topology specifics, test results, or configuration values are asserted.

## 10. Security and Confidentiality

No credentials, institutional network details, production data, private user information, or internal configurations are included. This educational document is not an official publication of IMM.