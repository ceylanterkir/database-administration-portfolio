# Database Monitoring with Percona Monitoring and Management (PMM)

## 1. Overview

This project records my exposure to Percona Monitoring and Management (PMM) during my Database Administration internship at Istanbul Metropolitan Municipality (IMM). I explored PMM dashboards and monitoring concepts for PostgreSQL and MySQL, including database and system metrics and performance-related information.

## 2. Objectives

- Understand how a database monitoring platform presents operational information.
- Explore the relationship between database-level and system-level observations.
- Learn how monitoring can support investigation and operational awareness without treating a dashboard as a diagnosis by itself.
- Document my limited practical involvement accurately.

## 3. Technologies and Components

- **Percona Monitoring and Management (PMM):** monitoring platform and dashboards.
- **PostgreSQL and MySQL:** database platforms represented in the monitoring topics I explored.
- **Database and system metrics:** measures that help describe database activity and host/resource behavior.
- **Performance-related metrics:** information that can prompt further investigation; no specific values or conclusions are asserted here.

## 4. Conceptual Monitoring Flow

```mermaid
flowchart LR
    DB[PostgreSQL or MySQL environment] -->|Monitoring information| PMM[PMM monitoring views]
    SYS[System context] -->|System metrics| PMM
    PMM --> DASH[Dashboards and visualizations]
    DASH --> REVIEW[Human review and investigation]
```

The diagram is conceptual. It intentionally omits collector deployment, credentials, network paths, dashboard names, and configuration specifics.

## 5. Workflow and Technical Concepts

Monitoring makes observations easier to review over time and in context. Database signals can be considered alongside system metrics, because a database workload runs on infrastructure with finite resources. Dashboards help surface patterns or areas for investigation; they do not, on their own, establish a root cause or prove that a performance change is needed.

A useful review asks what a metric represents, which time period and system it describes, whether the information is complete, and what additional evidence is needed. This portfolio does not identify a particular dashboard, metric value, alert threshold, bottleneck, or performance improvement.

## 6. Practical Exposure

I explored PMM dashboards and database monitoring concepts for PostgreSQL and MySQL. I also assisted a teammate with bringing a MySQL environment into PMM monitoring. This was assistance with a monitoring onboarding activity; it is not a claim that I independently administered the monitoring platform or owned the monitored database environment.

## 7. My Contributions

- Reviewed PMM dashboard information and monitoring concepts.
- Explored database and system metrics, including performance-related information.
- Assisted a teammate with bringing a MySQL environment into PMM monitoring.
- Documented the learning without publishing actual metric values, screenshots, configuration, or performance claims.

## 8. Key Learnings

- Monitoring combines observations from databases and their supporting systems.
- Metrics need context and interpretation; visualizations are not a substitute for investigation.
- A monitoring platform can improve operational awareness when information is appropriately reviewed.
- Bringing an environment into monitoring is distinct from defining alerting policy or managing the monitored service.

## 9. Scope and Limitations

The page describes study, dashboard exploration, and one limited assistance activity. It does not claim independent deployment, ongoing operation, incident response, benchmark analysis, or measurable performance improvement. No metric values, dashboard names, configurations, alert thresholds, or environment details are invented or disclosed.

## 10. Security and Confidentiality

No credentials, production monitoring data, institution-specific dashboards, private information, or internal configurations are published. Monitoring access and exported information should be protected according to the environment's authorization and data-handling requirements.