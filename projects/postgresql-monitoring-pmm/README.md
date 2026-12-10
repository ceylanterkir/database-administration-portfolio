# Database Monitoring with Percona Monitoring and Management

## Overview

This project documents my exposure to Percona Monitoring and Management (PMM) during the IMM Database Administration internship. It covers PMM dashboard exploration and database and system monitoring concepts for PostgreSQL and MySQL.

## Evidence Level

- **Reviewed:** PMM dashboards and database/system monitoring concepts;
- **Assisted:** helped a teammate bring a MySQL environment into PMM monitoring;
- **Did not independently own:** PMM platform administration, monitored infrastructure or incident response;
- **No invented evidence:** no dashboard names, metric values, thresholds or performance improvements are claimed.

## Objectives

- Understand the purpose of database monitoring dashboards.
- Relate database metrics to host and system context.
- Explore performance-related information without assuming a metric proves a cause.
- Document limited assistance accurately.

## Technologies and Components

- Percona Monitoring and Management (PMM)
- PostgreSQL
- MySQL
- Database metrics
- System metrics
- PMM dashboards

## Conceptual Monitoring Flow

```mermaid
flowchart LR
    DB[PostgreSQL or MySQL] --> PMM[PMM monitoring information]
    SYS[System resource context] --> PMM
    PMM --> DASH[Dashboard views]
    DASH --> REVIEW[Human review and investigation]
```

This flow is conceptual. It does not define collector placement, credentials, network paths or dashboard configuration.

## Monitoring Concepts

Monitoring combines database activity with system context. A useful review considers what a metric measures, the relevant time period, the system being observed and whether additional evidence is needed.

A dashboard does not establish root cause by itself. Performance investigation should avoid conclusions based on a single graph or an undocumented threshold.

## Practical Exposure

I explored PMM dashboards and monitored PostgreSQL/MySQL concepts. I also assisted a teammate with bringing a MySQL environment into PMM monitoring. This was limited assistance with an onboarding activity, not independent deployment or ongoing operation.

## Key Learnings

- Database and system metrics are most useful when reviewed together.
- Monitoring improves operational awareness but requires interpretation.
- Environment onboarding is separate from alert policy design and incident ownership.
- A documented scope prevents dashboard observations from becoming unsupported performance claims.

## Scope and Security

No production dashboards, screenshots, credentials, network details, metric values or performance benchmarks are published. Monitoring access and exported data must remain limited to authorized users.