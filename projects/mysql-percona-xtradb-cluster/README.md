# MySQL Percona XtraDB Cluster: Three-Node Architecture Study

## Overview

This project documents my study of a three-node MySQL Percona XtraDB Cluster (PXC) architecture during my IMM Database Administration internship. The purpose is to explain clustered database concepts clearly and to distinguish architectural study from independent production ownership.

## Evidence Level

- **Participation:** architecture and replication concept study;
- **Hands-on claim:** none as independent cluster deployment or production operation;
- **Portfolio output:** conceptual architecture, technical explanation and learning notes.

## Objectives

- Understand why a clustered database differs from independent MySQL instances.
- Explain Galera-based synchronous replication at a high level.
- Relate node membership and consistency to high availability.
- Communicate the subject without undocumented topology or configuration details.

## Technologies and Components

- MySQL
- Percona XtraDB Cluster
- Galera-based replication concepts
- Three-node cluster architecture
- Node membership and consistency
- High availability

## Conceptual Architecture

```mermaid
flowchart LR
    CLIENT[Database client] --> N1[MySQL PXC node 1]
    CLIENT --> N2[MySQL XtraDB Cluster node 2]
    CLIENT --> N3[MySQL XtraDB Cluster node 3]
    N1 <-->|Cluster communication and replication| N2
    N2 <-->|Cluster communication and replication| N3
    N3 <-->|Cluster communication and replication| N1
```

The diagram is conceptual and omits routing, network addresses, hostnames, versions and configuration.

## Technical Concepts

A PXC cluster coordinates participating nodes rather than treating every MySQL server as an isolated database copy. Galera-based replication provides synchronous replication concepts and cluster consistency checks. Node membership determines which nodes participate in cluster communication and coordinated writes.

High availability requires more than node count alone. Cluster health, communication, membership state and quorum/primary-component behavior affect whether the cluster can safely continue service. No quorum behavior or failover result is claimed without documentation.

## Practical Exposure

I studied the three-node PXC architecture and discussed or reviewed replication, membership, consistency and availability concepts. I did not independently design, deploy, operate or maintain a production PXC environment.

## Key Learnings

- Replication, consistency and availability are related but distinct concerns.
- Cluster membership provides operational context that is not available from an isolated node.
- Shared state and cluster communication must be interpreted together.
- Architectural diagrams are useful only when their assumptions and scope are stated.

## Scope and Security

This project is not a deployment guide or implementation record. It contains no credentials, scripts, SQL, IP addresses, hostnames, versions, sizes or confidential configuration.