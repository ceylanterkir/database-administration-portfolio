# Linux and Database Infrastructure Operations

## 1. Overview

This project connects Linux and infrastructure concepts encountered in the PostgreSQL and MySQL database environments during my Database Administration internship at Istanbul Metropolitan Municipality (IMM). It explains how platform, networking, cluster coordination, and traffic management components relate to database availability without providing fictitious commands or deployment procedures.

## 2. Objectives

- Record the Linux and infrastructure topics encountered.
- Relate the components to the PostgreSQL high-availability study and MySQL cluster study.
- Understand how network reachability, service health, coordination, and endpoint availability affect database systems.
- Keep architecture context in one place rather than duplicate detailed PostgreSQL HA documentation.

## 3. Technologies and Components

- **Linux:** operating-system environment for database infrastructure.
- **CentOS / Red Hat concepts:** Linux distribution and administration concepts encountered.
- **Static IP concepts:** predictable network addressing as an infrastructure consideration; no addresses are disclosed.
- **PostgreSQL services and Patroni:** database service and PostgreSQL HA management concepts covered in the separate HA lab.
- **etcd:** distributed configuration and cluster-state coordination concept in the PostgreSQL architecture.
- **HAProxy:** connection routing and health-checking concept.
- **Keepalived and Virtual IP (VIP):** endpoint availability and virtual address concepts.
- **MySQL / Percona XtraDB Cluster:** a separate three-node cluster topic documented in the [PXC project](../mysql-percona-xtradb-cluster/README.md).

## 4. Conceptual Relationship of Components

```mermaid
flowchart TB
    CLIENT[Database client] --> VIP[Virtual IP concept]
    VIP --> ROUTER[HAProxy connection routing]
    ROUTER --> PG[PostgreSQL service nodes]
    PATRONI[Patroni HA management] --- PG
    PATRONI --- ETCD[etcd coordination and cluster state]
    KEEP[Keepalived VIP management] --- VIP
    LINUX[Linux and CentOS / Red Hat concepts] --- PG
    LINUX --- ROUTER
```

The diagram summarizes the PostgreSQL HA concepts from my separate lab documentation. It is not a literal deployment map and does not specify node count, IPs, hostnames, routing policy, or configuration. The MySQL PXC architecture is a distinct subject and is not represented by this PostgreSQL component diagram.

## 5. Workflow and Technical Concepts

Database infrastructure is a layered system. Linux provides the operating environment for database and supporting services. Network addressing concepts affect how systems are reached. In the studied PostgreSQL HA design, Patroni relates to PostgreSQL cluster management, etcd to distributed coordination and state, HAProxy to connection routing, and Keepalived to VIP management. Together, these concepts illustrate how database availability can depend on both database processes and supporting infrastructure.

A VIP is a logical service endpoint concept, while static IP configuration concerns predictable addressing of infrastructure interfaces. Routing and health checks influence where clients connect; cluster coordination and service state influence which database role can serve. These relationships are described conceptually, not as instructions to modify a live environment.

## 6. Practical Exposure

I encountered Linux, CentOS / Red Hat environment concepts, static IP concepts, and database infrastructure components as part of studying PostgreSQL and MySQL environments. The specific PostgreSQL architecture is documented in the [separate PostgreSQL High Availability Lab](https://github.com/ceylanterkir/postgresql-high-availability-lab). This page provides cross-topic context rather than copying that project's documentation.

## 7. My Contributions

- Organized infrastructure concepts around their relationship to database services and availability.
- Linked the PostgreSQL HA lab and MySQL PXC documentation to their relevant context.
- Kept this overview conceptual, without inventing operational steps or configuration.

I do not claim independent administration of production Linux hosts, network configuration, or high-availability components.

## 8. Key Learnings

- Database availability depends on more than the database process alone.
- Network endpoints, routing, service health, and cluster coordination have different roles.
- HAProxy, Keepalived, VIP, Patroni, and etcd address complementary concerns in the studied PostgreSQL architecture.
- Linux distribution knowledge provides useful context for database services and their supporting components.

## 9. Scope and Limitations

This is an educational architecture overview, not an operating guide. It contains no commands, configuration files, IP addresses, hostnames, deployment procedures, or production topology. Detailed PostgreSQL HA learning remains in the separate repository.

## 10. Security and Confidentiality

No internal network information, credentials, production configurations, or private infrastructure details are published. Any real infrastructure changes should follow authorized procedures and review.