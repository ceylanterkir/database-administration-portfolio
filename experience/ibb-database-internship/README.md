# IMM Database Administration Internship

## Overview

This page is the central guide to my Database Administration internship at the Information Technology Department, Database Administration Division, of Istanbul Metropolitan Municipality (IMM). It documents the level of my involvement accurately: self-study, technical exploration, meetings, observation, practical exposure, and limited hands-on assistance.

I do not claim independent design, deployment, operation, or maintenance of production infrastructure.

## Internship Context

The internship introduced me to database administration concerns including availability and replication, monitoring, data protection, security traceability, operational notifications, Linux-based infrastructure, and technical documentation.

These areas are related: database services depend on infrastructure and networking; monitoring supports operational interpretation; alerting can bring selected information to attention; backup and recovery support data protection; audit logging supports activity traceability; and documentation supports knowledge sharing.

## Technical Projects

| Area | Portfolio documentation | How it relates to database administration |
|---|---|---|
| PostgreSQL high availability | [PostgreSQL High Availability Lab](https://github.com/ceylanterkir/postgresql-high-availability-lab) | Three-node architecture involving PostgreSQL, Patroni, etcd, HAProxy, Keepalived, and Virtual IP concepts. |
| MySQL clustering | [MySQL Percona XtraDB Cluster](../../projects/mysql-percona-xtradb-cluster/README.md) | Three-node cluster, Galera-based replication, membership, consistency, and availability concepts. |
| Monitoring | [Database Monitoring with PMM](../../projects/postgresql-monitoring-pmm/README.md) | PMM dashboard exposure and PostgreSQL/MySQL database and system-metric concepts. |
| Data protection | [Database Backup and Recovery](../../projects/database-backup-recovery/README.md) | Backup and restore workflows, validation, and recovery-planning concepts. |
| Security and traceability | [Database Audit Logging](../../projects/database-audit-logging/README.md) | Database activity tracking, audit records, log management, and database security concepts. |
| Operational awareness | [Database Email Alerting](../../projects/database-email-alerting/README.md) | Email notifications and the relationship between monitoring and alerting. |
| Infrastructure | [Linux and Database Infrastructure Operations](../../projects/linux-database-infrastructure/README.md) | Linux, CentOS / Red Hat concepts, static IP, Virtual IP, and database infrastructure components. |
| Knowledge sharing | [Technical Documentation](../../projects/technical-documentation/README.md) | Technical documentation practices and preparation of documentation and a handbook. |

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

This is a conceptual relationship diagram, not a diagram of IMM production systems.

## Experience and Contributions

My internship experience included:

- **Study and technical exploration:** PostgreSQL high availability, MySQL Percona XtraDB Cluster, replication, monitoring, backup and recovery, auditing, alerting, and infrastructure concepts.
- **Observation and meetings:** learning about database administration topics and workflows.
- **Practical exposure:** exploring PMM dashboards and database and system monitoring information.
- **Limited assistance:** helping a teammate bring a MySQL environment into PMM monitoring.
- **Documentation:** preparing technical documentation and a handbook; the original internal title and contents are not reproduced or inferred.

Assistance with monitoring onboarding is not claimed as independent PMM administration. Study of architectures is not claimed as independent production deployment or failover execution.

## Key Learning Outcomes

- Database administration includes database behavior, operating systems, networking, monitoring, security, and recovery planning.
- Availability depends on coordinated database and infrastructure components.
- Monitoring information requires context and interpretation.
- Recoverability should be supported by authorized planning and validation procedures.
- Audit records and alert messages can contain sensitive information and must be handled responsibly.
- Technical documentation should distinguish known facts, concepts, personal contributions, and limitations.

## Scope and Limitations

This portfolio is an educational account of internship learning, observation, practical exposure, and limited assistance. It is not an official IMM publication or a production implementation record.

No unsupported configurations, deployment procedures, commands, scripts, SQL, benchmark results, test results, database sizes, IP addresses, hostnames, or exact alert conditions are included.

## Security and Confidentiality

No credentials, private user information, real institutional audit records, internal handbook contents, confidential IMM configurations, production data, or sensitive network details are published.