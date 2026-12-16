# Azure Databricks Lakeflow Jobs

A learning project on **Lakeflow Jobs**, the orchestration layer inside Databricks. It covers declarative pipelines, the difference between jobs and pipelines, scheduling and triggers, task types, job parameters, compute options and notifications.

---

## Table of Contents
1. [What Is Lakeflow](#what-is-lakeflow)
2. [Declarative Pipelines](#declarative-pipelines)
3. [Jobs vs Pipelines](#jobs-vs-pipelines)
4. [Scheduling](#scheduling)
5. [Task Types](#task-types)
6. [Job Parameters](#job-parameters)
7. [Compute](#compute)
8. [Notifications](#notifications)
9. [Interview Quick Revision](#interview-quick-revision)
10. [Suggested Repository Structure](#suggested-repository-structure)

---

## What Is Lakeflow
Lakeflow is the Databricks data engineering framework for building, scheduling, monitoring and managing pipelines in a declarative way. Developers define the desired outcome, and Lakeflow handles execution.

Before Lakeflow, teams often paired Databricks with external orchestrators such as Azure Data Factory or Apache Airflow. Lakeflow brings orchestration into Databricks.

**Benefits:** less coding, automatic orchestration, incremental processing, better scalability, built-in monitoring, easier maintenance and lower operational overhead.

## Declarative Pipelines
A declarative pipeline specifies **what** the final data should look like, not **how** each step runs. Databricks works out execution order, dependencies, optimizations, incremental updates and error recovery.

| Traditional ETL | Declarative ETL |
|---|---|
| Read → Transform → Write → Schedule → Monitor, all managed manually | Define source → define transformation → define target → Lakeflow executes |

**Advantages:** easier development, less maintenance, automatic optimization, better performance and easier debugging.

> **Interview question:** Why are declarative pipelines better than traditional Spark jobs?
> Because developers focus on business logic instead of execution details. Databricks manages dependencies, optimization, retries, scheduling and incremental processing.

## Jobs vs Pipelines

| | Pipeline | Job (workflow) |
|---|---|---|
| Purpose | Processes and transforms data | Orchestrates tasks |
| Example | CSV → Clean → Silver → Gold | Notebook A → Notebook B → Pipeline → Dashboard refresh |
| Responsibility | Data transformation | Coordination and scheduling |

## Scheduling

| Trigger | How it works | Use cases |
|---|---|---|
| **Manual** | Click *Run Now* | Development, testing, debugging |
| **Time-based** | Runs at a set time, such as daily at 2:30 AM, every Monday at 6:00 AM or hourly. Cron expressions allow custom schedules | Daily ETL, weekly reports, monthly billing, hourly refresh |
| **File arrival** | Starts when a new file lands in a configured storage location (similar to Azure Data Factory storage event triggers) | Event-driven ingestion |

File arrival triggers need a connected data lake, storage permissions and event configuration. They are generally used in cloud deployments and are not available in the Databricks Free Edition.

## Task Types

| Task | What it does |
|---|---|
| Notebook | Runs a notebook (PySpark, SQL, Python, Scala) |
| SQL query | Runs SQL statements directly |
| SQL file | Runs SQL scripts stored as files (ETL scripts, DDL, transformations) |
| Python script | Runs standalone Python files |
| SQL alert | Runs alerts when a condition is met (sales below a threshold, revenue target missed, low inventory) |
| ETL pipeline | Runs another ETL or declarative pipeline from a job |
| Dashboard refresh | Refreshes dashboards after successful processing |
| Python wheel, JAR | Runs packaged code |
| Nested jobs | Runs a job from inside a job |
| Clean Rooms | Secure data collaboration between organizations, more relevant to advanced enterprise use |

## Job Parameters
Job parameters are variables defined once at the job level and passed to every task that needs them (for example, a file path used by Tasks A, B and C).

**Advantages:** reusable, centralized configuration, easier maintenance and less duplication.

## Compute

| Option | Characteristics |
|---|---|
| **Serverless compute** | Managed by Databricks, no cluster management, fast startup, recommended for most workloads |
| **Job compute** | Dedicated compute for the job. Starts when the job begins and stops when it finishes |

The Free Edition mainly uses serverless compute. Job compute is generally available in cloud deployments.

## Notifications
Configure alerts for:
- Job success
- Job failure
- Long-running jobs (duration threshold)

You choose the email recipients for each event. For example, a failed pipeline emails the data engineering team. This gives faster issue detection, less monitoring effort and better operational visibility.

## Interview Quick Revision
- Lakeflow is a declarative framework built inside Databricks that reduces dependence on external orchestrators.
- Pipelines transform data. Jobs orchestrate tasks.
- Triggers: manual, time-based (cron) and file arrival.
- Task types include notebook, SQL, Python, alert, pipeline, dashboard refresh and nested job.
- Job parameters are parent-level and reusable.
- Compute: serverless or job compute.
- Notifications cover success, failure and duration.

## Suggested Repository Structure
