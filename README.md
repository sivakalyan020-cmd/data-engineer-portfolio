<!--
This README serves as the landing page for your data‑engineering portfolio.  
It outlines your professional experience, highlights key projects, and lists the
tools and technologies you use.  

**Why document your work?**  
According to Dataquest, hiring managers only spend a minute or two scanning a
resume but **15+ minutes reviewing a portfolio**【432303008709677†L104-L110】.
They look for problem‑solving ability, technical depth, business impact,
originality, and clear documentation【432303008709677†L112-L120】.  
Building a portfolio that demonstrates real‑world impact and communicates your
thought process helps you stand out from other candidates【708055816478334†L64-L82】.  
This repository captures end‑to‑end projects and showcases your skills in a
coherent, professional format.
-->

# Data Engineering Portfolio

Welcome to my data‑engineering portfolio.  I’m a data engineer specializing in
pipeline architecture, data science enablement, CI/CD and DevOps, and
production‑grade deployments.  My work spans the modern data stack—from
extracting and transforming raw data to serving AI‑ready features—while
maintaining strong security and compliance standards.

## Summary

I architect and implement complex, high‑volume **data pipelines** between
Snowflake and Databricks using **PySpark**, **dbt**, and **Airflow**.  These
pipelines support cross‑channel marketing attribution and targeting use cases.
I also maintain a mature reporting suite and deliver new data products to
analytics and data‑science stakeholders.  Beyond ETL/ELT work, I champion
engineering best practices by managing **CI/CD pipelines** with Git and
Tekton, and I lead the **deployment of containerized data‑science models and
API ingestion pipelines** on **Red Hat OpenShift**.

### Core competencies

| Area | Description |
| --- | --- |
| **Pipeline Architecture** | Design and build high‑throughput pipelines between Snowflake and Databricks using PySpark, dbt and Airflow to solve marketing attribution and targeting challenges. |
| **Reporting & Data Science Enablement** | Manage a mature BI reporting suite and deliver new data products. Provide engineered datasets for data‑science models and help prepare AI‑ready features. |
| **Best Practices & CI/CD** | Champion coding standards and implement robust CI/CD pipelines using Git and Tekton to ensure reliable and repeatable deployments. |
| **Production Deployment** | Containerize data‑science models and API ingestion pipelines on OpenShift/Kubernetes; manage secrets, network routes and orchestration. |
| **SQL & Data Quality** | Write advanced SQL (window functions, CTEs, flatten) for user acceptance testing, anomaly detection and bug fixes. |
| **Security & Compliance** | Integrate automated code‑quality and vulnerability scanning (e.g. SonarQube) into pipelines and collaborate with InfoSec on audits and remediation. |

## Selected Projects

Below are a few representative projects that demonstrate my technical depth,
problem‑solving skills and business impact.  Each project includes a clear
problem statement, outlines the technologies used and describes the outcome, as
recommended by Dataquest【432303008709677†L186-L196】.

### 1. Marketing Attribution Pipeline

- **Problem**: Marketing teams needed to unify online and offline interactions
  across multiple channels (email, SMS, push notifications, ads) to understand
  customer journeys and attribute conversions correctly.
- **Solution**: Architected and implemented a **high‑volume data pipeline**
  connecting Snowflake and Databricks.  Leveraged **PySpark** for batch
  processing, **dbt** for modular transformations, and **Airflow** for
  orchestration.  Implemented slowly changing dimensions and stateful
  aggregations to handle complex customer histories.  Integrated campaign
  metadata from marketing platforms via REST APIs and stored it in
  Snowflake, then performed attribution modeling in Databricks.  Automated
  data quality checks and notifications via Airflow.
- **Impact**: Delivered near‑real‑time attribution reports used by marketing
  analysts to optimize spend across channels.  Improved pipeline run times by
  40% and reduced manual reconciliation efforts.  The project also served as
  a template for other cross‑channel data workflows.

### 2. AI‑Ready Data & Data‑Science Enablement

- **Problem**: Data scientists needed consistent, well‑documented datasets
  to build predictive models for customer lifetime value and churn.  Existing
  data sources were fragmented and lacked version control.
- **Solution**: Worked closely with data‑science teams to define **feature
  specifications** and build **dbt models** that produced standardized
  tables for modeling.  Set up **data contracts** and **unit tests** to
  ensure schema stability.  Implemented **data profiling** and **feature
  lineage** visualizations using open‑source tools.  Created sample notebooks
  demonstrating how to consume the engineered features in PySpark and
  pandas.  Deployed new data products into the reporting suite and
  documented them in the data catalog.
- **Impact**: Accelerated model development by providing clean, versioned
  datasets.  Enabled data scientists to experiment with advanced
  feature‑engineering techniques without worrying about data inconsistencies.
  Resulted in more accurate churn predictions and personalized marketing
  campaigns.

### 3. CI/CD & Production Deployment of ML APIs

- **Problem**: Existing model deployments were manual and error‑prone.  The
  company needed a repeatable way to package and deploy machine‑learning
  models and ingestion services to production with security controls.
- **Solution**: Implemented **CI/CD pipelines** using Git and **Tekton** to
  automate building, testing and deploying container images.  Integrated
  **SonarQube** scans into the pipeline to catch code quality and security
  issues.  Containerized data‑science models in Docker and deployed them on
  **Red Hat OpenShift**.  Managed secrets via Kubernetes secrets and
  environment variables.  Configured network routes and horizontal
  autoscaling.  Developed health checks and monitoring dashboards.
- **Impact**: Reduced deployment time from days to hours, improved service
  reliability and ensured compliance with InfoSec standards.  Enabled data
  scientists to iterate on models independently, knowing that any code
  changes would pass through automated tests and vulnerability checks.

### 4. SQL Quality Assurance & Data Migration

- **Problem**: Migrating data from legacy systems into Snowflake introduced
  anomalies and regressions, and there was no systematic way to verify data
  quality during releases.
- **Solution**: Wrote **advanced SQL** queries with window functions,
  common table expressions and the `FLATTEN` function to perform **user
  acceptance testing (UAT)**.  Implemented checks comparing row counts,
  distributions and key metrics between source and target tables.  Built
  anomaly detection scripts that alerted the team when metrics deviated
  beyond thresholds.  Worked with business analysts to reconcile edge cases.
- **Impact**: Detected and fixed several critical migration bugs before
  production deployments.  Increased confidence in data migrations and
  shortened the feedback loop for pipeline bug fixes.

## Tools & Technologies

I work with a broad set of tools in the modern data ecosystem:

| Category | Technologies |
| --- | --- |
| **Cloud & Storage** | Snowflake, Amazon S3 |
| **Processing & Compute** | Databricks, PySpark, Python |
| **Transformation** | dbt, SQL |
| **Orchestration** | Apache Airflow, Astronomer |
| **CI/CD & DevOps** | Git, Tekton, Docker, Kubernetes, Red Hat OpenShift |
| **Data Visualization & BI** | Tableau, PowerBI, (QlikSense) |
| **Data Modeling & Catalog** | ER modeling tools, Data Catalogs |
| **Monitoring & Security** | SonarQube, logging/metrics dashboards |
| **Other** | REST APIs, Bash scripting, Terraform |

## How to use this repository

This repository demonstrates my approach to building data pipelines and
deploying data‑science models.  Each project directory contains:

- A **README** documenting the problem statement, dataset, process and
  results—following the guidelines recommended by hiring managers【432303008709677†L186-L196】.
- Well‑commented code and SQL scripts.  I emphasize readability and
  documentation so that others can follow my thought process【432303008709677†L196-L204】.
- Notes on business context and impact, because data work is meaningful only
  when it drives decisions【432303008709677†L205-L219】.

Feel free to explore the folders, run the notebooks and adapt the patterns to
your own projects.

## Contact

If you’d like to discuss data‑engineering challenges, collaborate on a project
or learn more about my work, please reach out via GitHub Issues or connect
with me on LinkedIn (placeholder: `https://linkedin.com/in/your‑profile`).

---

*Note:* I continuously update this portfolio to reflect new projects and
technologies.  Keeping your portfolio fresh and relevant is essential since
tools evolve quickly【708055816478334†L140-L145】.