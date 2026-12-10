# IMM Database Administration Internship

## Overview

This page is the central guide to my Database Administration internship at the Information Technology Department, Database Administration Division, of Istanbul Metropolitan Municipality (IMM). It connects the database topics I explored and records the level of involvement accurately: self-study, technical exploration, meetings, observation, practical exposure, and limited hands-on assistance. It does not claim that I independently designed, deployed, operated, or maintained production infrastructure.

## Internship Context

The internship introduced me to a range of database administration concerns: availability and replication, monitoring, data protection, security traceability, operational notifications, Linux-based infrastructure, and technical documentation. These areas are related. Database services rely on an underlying platform and network; monitoring helps people interpret service and system information; alerting can bring selected information to attention; backup and recovery support data protection; audit logging supports traceability; and documentation helps preserve and share knowledge.

## Technical Projects

| Area | Portfolio documentation | How it relates to database administration |
|---|---|---|
| PostgreSQL high availability | [PostgreSQL High Availability Lab](https://github.com/ceylanterkir/postgresql-high-availability-lab) | Separate repository documenting the studied three-node architecture and the roles of PostgreSQL, Patroni, etcd, HAProxy, Keepalived, and VIP concepts. Linked rather than duplicated here. |
| MySQL clustering | [MySQL Percona XtraDB Cluster](../../projects/mysql-percona-xtradb-cluster/README.md) | Three-node cluster, Galera-based replication, membership, consistency, and availability concepts. |
| Monitoring | [Database Monitoring with PMM](../../projects/postgresql-monitoring-pmm/README.md) | Dashboard exploration and database/system metrics for PostgreSQL and MySQL; includes my limited assistance with bringing a MySQL environment into PMM monitoring. |
| Data protection | [Database Backup and Recovery](../../projects/database-backup-recovery/README.md) | Backup and restore workflows, backup scripts as a topic encountered, validation concepts, and recovery planning. |
| Security and traceability | [Database Audit Logging](../../projects/database-audit-logging/README.md) | Database activity tracking, audit records, log management, and security concepts. |
| Operational awareness | [Database Email Alerting](../../projects/database-email-alerting/README.md) | High-level email notification workflow; database-related alerts were sent to my Gmail account. |
| Infrastructure | [Linux and Database Infrastructure Operations](../../projects/linux-database-infrastructure/README.md) | Linux, CentOS / Red Hat concepts, static IP and VIP concepts, database services, and the HA components encountered. |
| Knowledge sharing | [Technical Documentation](../../projects/technical-documentation/README.md) | Technical documentation practices and the general experience of preparing documentation and a handbook, without disclosing internal contents. |

## How the Areas Fit Together

```mermaid
flowchart TD
    INFRA[Linux and network infrastructure] --> DB[PostgreSQL and MySQL database services]
    HA[High availability and replication concepts] --> DB
    DB --> MON[Monitoring and metric interpretation]
    MON --> ALERT[Email-based operational notifications]
    DB --> PROTECT[Backup and recovery planning]
    DB --> AUDIT[Audit logging and activity traceability]
    DOCS[Technical documentation and knowledge sharing] --- INFRA
    DOCS --- DB
    DOCS --- MON
    DOCS --- PROTECT
    DOCS --- AUDIT
```

This is a conceptual relationship diagram, not a diagram of IMM production systems. It shows complementary administration concerns: infrastructure supports database services; HA and replication address availability; monitoring and alerting support awareness; backup/recovery address data protection; audit logging supports traceability; and documentation supports shared understanding.

## Experience and Contributions

My internship experience included a mix of:

- **Study and technical exploration:** PostgreSQL high availability, MySQL Percona XtraDB Cluster, replication, monitoring, backup and recovery, auditing, alerting, and infrastructure concepts.
- **Observation and discussion:** learning from database administration contexts, meetings, and observed workflows.
- **Practical exposure:** exploring PMM dashboards and database/system monitoring information.
- **Assistance:** helping a teammate bring a MySQL environment into PMM monitoring.
- **Documentation:** preparing technical documentation and a handbook; internal title and contents are intentionally not published.

These categories describe the level of involvement supported by my experience. In particular, assistance with monitoring onboarding is not a claim of independent PMM administration, and study of HA architectures is not a claim of production deployment or failover execution.

## Key Learning Outcomes

- Database administration spans database behavior, operating systems, networking, monitoring, security, and recovery planning.
- Availability relies on multiple coordinated components; the PostgreSQL HA lab explains those component relationships in more detail.
- Monitoring information requires interpretation and context rather than assumptions based on dashboard appearance alone.
- Recoverability should be considered and validated through authorized procedures; no specific recovery test is claimed here.
- Audit records and alert messages can contain sensitive information and must be handled responsibly.
- Clear documentation should distinguish known facts, concepts, personal contributions, and limitations.

## Scope and Limitations

This portfolio is an educational account of internship learning, observation, practical exposure, and limited assistance. It is not an official IMM publication or a production implementation record. No unsupported configurations, deployment procedures, commands, scripts, SQL, benchmark results, test results, database sizes, IP addresses, hostnames, or exact alert conditions are added. Each linked project states its own scope and limitations.

## Security and Confidentiality

No credentials, private user information, real institutional audit records, internal handbook contents, confidential IMM configurations, production data, or sensitive network details are published. Any public description is intentionally generalized and should not be interpreted as disclosure of internal systems.