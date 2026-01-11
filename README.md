# Task Tracker Analytics – DynamoDB to QuickSight

A small **serverless analytics pipeline** that stores task data in Amazon DynamoDB, queries it with Amazon Athena (via a DynamoDB connector and AWS Glue), and visualizes completion status and categories in Amazon QuickSight dashboards.

This project is my take on the *Task Tracker Analytics* tutorial from **Tiny Technical Tutorials (YouTube)**, adapted to my own task data and IAM setup.

---

## Overview

This project was built to:

- Practice an **end‑to‑end analytics pattern** on AWS using a NoSQL source (DynamoDB).
- Keep the core flow simple enough that non‑technical users can understand what’s happening.
- Show how to turn raw task data into a **QuickSight BI dashboard** that updates automatically as new tasks are added.

The app treats DynamoDB as the **system of record** for tasks and uses Athena + QuickSight purely for analytics and reporting.

---

## Architecture

High‑level data flow:

```text
User / Sample Tasks
        │
        ▼
Amazon DynamoDB  (Tasks table)
        │
        │  (DynamoDB–Athena connector via Lambda)
        ▼
AWS Glue Data Catalog  +  Amazon Athena
        │
        ▼
Amazon QuickSight  (Task Analytics Dashboard)
```

Key ideas:

- **DynamoDB** holds the live task data.
- A **Lambda‑powered Athena connector** lets Athena run SQL over DynamoDB.
- **Glue** provides the database / table metadata for Athena.
- **QuickSight** uses Athena as a data source to build visuals.

---

## Data Model (High Level)

The DynamoDB **Tasks** table stores one item per task. Typical attributes include:

- `taskId` – unique ID (partition key).
- `category` – e.g., *Work*, *Home*, *Health*, etc.
- `status` – e.g., *Not Started*, *In Progress*, *Completed*.
- `createdAt` – when the task was created.
- `completedAt` – when the task was completed (if applicable).

You can add extra fields like `owner`, `priority`, or `notes` as needed; the dashboard focuses mainly on **status** and **category**.

---

## Components

### 1. Amazon DynamoDB – Tasks Table

- Stores all task items.
- Serves as the **single source of truth** for task state.
- Items can be created/updated through:
  - The AWS Console,
  - A simple script/seed file,
  - Or a small admin UI (optional).

### 2. DynamoDB ↔ Athena Connector (AWS Lambda)

- Deployed from the **AWS Serverless Application Repository** as the DynamoDB connector for Athena.
- Runs as a **Lambda function** behind the scenes when Athena queries the DynamoDB table.
- Handles:
  - Scanning DynamoDB,
  - Mapping DynamoDB types to Athena types,
  - Pushing pages of data back to Athena.

### 3. AWS Glue Data Catalog

- Defines a **database** and **table** that represent the DynamoDB data to Athena.
- Table points to:
  - The connector Lambda,
  - The DynamoDB table name,
  - And the logical schema (columns like `category`, `status`, etc.).
- Keeps the schema centralized so Athena and QuickSight can reuse it.

### 4. Amazon Athena

- Executes SQL against the DynamoDB data via the connector.
- Example queries used for the dashboard:

```sql
-- Tasks by category
SELECT category, COUNT(*) AS task_count
FROM "taskdb"."tasks"
GROUP BY category
ORDER BY task_count DESC;

-- Completion status breakdown
SELECT status, COUNT(*) AS task_count
FROM "taskdb"."tasks"
GROUP BY status;

-- Completed tasks over time (optional)
SELECT date_trunc('day', completedAt) AS completed_day,
       COUNT(*) AS completed_count
FROM "taskdb"."tasks"
WHERE status = 'Completed'
GROUP BY completed_day
ORDER BY completed_day;
```

- Query results are stored in an S3 bucket configured as Athena’s query result location.

### 5. Amazon QuickSight Dashboard

- Creates a **dataset** sourced from Athena.
- Builds visuals such as:
  - **Bar chart** – tasks by category.
  - **Donut/pie** – completion status (Completed vs In Progress vs Not Started).
  - **Table** – task details (category, description, status, createdAt, completedAt).
- Dashboard refreshes when new data is written to DynamoDB and becomes visible via Athena.

---

## How It Works (Step by Step)

1. **Seed data**  
   You create or import a set of tasks into the DynamoDB table (e.g., via CSV → script, or directly in the console).

2. **Configure the connector**  
   Deploy the DynamoDB Athena connector (Lambda) and configure it with:
   - The target DynamoDB table,
   - Appropriate IAM role and permissions,
   - Region and catalog settings.

3. **Register schema in Glue**  
   Create or validate the Glue database/table that points to the connector and maps the DynamoDB attributes to column types.

4. **Query via Athena**  
   Use Athena to:
   - Verify that you can see the data,
   - Build the basic aggregation queries (by status, by category, by date).

5. **Build the QuickSight dashboard**  
   - Connect QuickSight to Athena and import the task dataset.
   - Add visuals for categories, completion status, and a detail table.
   - Configure refresh (e.g., via SPICE or direct‑query).

6. **Iterate**  
   - Add more tasks or update statuses in DynamoDB.
   - Re‑run Athena queries / refresh QuickSight and confirm the charts update automatically.

---

## AWS Services Used

- **Amazon DynamoDB** – NoSQL database for task storage.
- **AWS Lambda** – Runs the DynamoDB–Athena connector.
- **AWS Glue Data Catalog** – Stores the logical schema for the tasks table.
- **Amazon Athena** – SQL query engine over the DynamoDB data.
- **Amazon S3** – Stores Athena query results (and optionally seed files).
- **Amazon QuickSight** – BI dashboard for visualizing task metrics.
- **AWS Identity and Access Management (IAM)** – Secures access for Lambda, Athena, and QuickSight.

---

## Project Goals

- Build a small but realistic **analytics pipeline** on AWS starting from a NoSQL source.
- Practice using **Athena connectors** to query DynamoDB with SQL.
- Learn how to plug Athena into **QuickSight** for dashboards and lightweight reporting.
- Keep everything **low‑cost / free‑tier‑friendly** by:
  - Using tiny datasets,
  - Running Athena queries on demand,
  - Cleaning up resources when done.

---

## Implementation Notes

### IAM & Security

- The Lambda connector runs with an IAM role that can:
  - Read from the specific DynamoDB table,
  - Write Athena query results to a designated S3 bucket,
  - Register/read table metadata in Glue (if needed).
- Athena and QuickSight use roles/permissions scoped to:
  - Read the Glue catalog,
  - Query data through the connector,
  - Access the S3 results bucket.
- The project intentionally keeps permissions as **least‑privilege** as possible.

### Cost & Clean‑Up

- Designed to be **free‑tier friendly** for small datasets and light query usage.
- To avoid surprise charges:
  - Use small sample data,
  - Delete or pause QuickSight SPICE datasets if not needed,
  - Delete the Glue catalog entries, S3 results bucket, and Lambda connector stack when you’re done,
  - Drop the DynamoDB table if this was only for practice.

---

## Possible Extensions

Ideas for future iterations:

- Add a **simple web UI** (Amplify or plain React) to manage tasks instead of seeding them manually.
- Track **owners**, **priorities**, or **due dates** and surface them in QuickSight.
- Add a scheduled Lambda to compute **daily snapshots** or summaries into a separate table for faster analytics.
- Integrate **notifications** (e.g., SNS or email) when certain thresholds are hit (too many overdue tasks, etc.).

---

## Credits

- Core architecture and idea inspired by the **Task Tracker Analytics** series from *Tiny Technical Tutorials* on YouTube.
- Implementation, data model, and IAM configuration customized for my own AWS account and use case.
