# IMM Database Administration Internship

## Overview

**Organization:** Istanbul Metropolitan Municipality (IMM)  
**Department:** Information Technology Department, Database Administration Division  
**Duration:** 20 June 2026 – 31 July 2026

This page is the central guide to my database administration internship. It distinguishes the level of my involvement: self-study, technical exploration, meetings, observation, practical exposure, and limited hands-on assistance.

I do not claim independent design, deployment, operation, or maintenance of production infrastructure.

## Internship Scope

The internship provided exposure to database administration concerns including:

- PostgreSQL and MySQL environments;
- high availability and replication concepts;
- database and system monitoring;
- backup, restore and recovery planning;
- audit logging and activity traceability;
- email-based operational notifications;
- Linux and database infrastructure concepts;
- technical documentation and knowledge sharing.

## Evidence by Area

| Area | Portfolio evidence | Participation level |
|---|---|---|
| PostgreSQL high availability | [PostgreSQL High Availability Lab](https://github.com/ceylanterkir/postgresql-high-availability-lab) | Studied architecture; conceptual documentation |
| MySQL clustering | [Percona XtraDB Cluster](../../projects/mysql-percona-xtradb-cluster/README.md) | Studied architecture and replication concepts |
| Monitoring | [Database Monitoring with PMM](../../projects/postgresql-monitoring-pmm/README.md) | Reviewed dashboards; assisted a teammate with MySQL onboarding |
| Data protection | [Backup and Recovery](../../projects/database-backup-recovery/README.md) | Explored workflows and recovery concepts |
| Security and traceability | [Database Audit Logging](../../projects/database-audit-logging/README.md) | Studied audit logging concepts |
| Operational awareness | [Database Email Alerting](../../projects/database-email-alerting/README.md) | Explored an email notification workflow |
| Infrastructure | [Linux and Database Infrastructure](../../projects/linux-database-infrastructure/README.md) | Studied Linux and infrastructure relationships |
| Knowledge sharing | [Technical Documentation](../../projects/technical-documentation/README.md) | Prepared documentation and a handbook |

## How the Areas Fit Together

```mermaid
flowchart TD
    INFRA[Linux and network infrastructure] --> DB[PostgreSQL and MySQL services]
    HA[High availability and replication] --> DB
    DB --> MON[Monitoring and metric review]
    MON --> ALERT[Email operational notifications]
    DB --> BACKUP[Backup and recovery planning]
    DB --> AUDIT[Audit logging and traceability]
    DOCS[Technical documentation] --- INFRA
    DOCS --- DB
    DOCS --- MON
    DOCS --- BACKUP
    DOCS --- AUDIT
```

This is a conceptual relationship diagram, not a representation of IMM production systems.

## Contributions

### Studied and explored

- Three-node PostgreSQL high availability architecture concepts;
- three-node Percona XtraDB Cluster architecture concepts;
- Galera-based replication and cluster membership concepts;
- PMM dashboard and database/system metric concepts;
- backup and restore, validation and recovery-planning concepts;
- database audit logging and email alerting concepts;
- Linux, CentOS / Red Hat, static IP and Virtual IP concepts.

### Practical and limited assistance

- Reviewed PMM dashboard information;
- assisted a teammate with bringing a MySQL environment into PMM monitoring;
- explored database-related email notification behavior;
- prepared technical documentation and a handbook.

These statements describe internship involvement only. Assistance with PMM onboarding is not independent administration, and studying an architecture is not independent production deployment or operation.

## Key Learning Outcomes

- Database availability depends on coordinated database, network and infrastructure components.
- Monitoring should be interpreted in context and is not a substitute for investigation.
- Recovery planning is distinct from backup creation and requires validation and operational considerations.
- Audit records and alert messages require careful access, content and retention controls.
- Technical documentation improves knowledge sharing when it is accurate, organized and confidentially reviewed.

## Scope and Limitations

No production configuration, IP address, hostname, credential, database size, command, script, SQL, benchmark, test result or successful recovery claim is presented. The original internal handbook is not reproduced or assigned an invented title.

## Security and Confidentiality

No real audit records, private user information, internal handbook contents, confidential IMM configurations or sensitive network details are published.