# zagnisphere
# Zagnisphere

# Zagni Sphere

> Decode Social Signal. Amplify Brand Impact.

## Project Overview

Zagni Sphere is a web-based Business Intelligence (BI) system designed to integrate and analyze social media data across Facebook, Instagram, TikTok, and Twitter/X.

The system transforms raw social media data into meaningful business insights through interactive dashboards, enabling businesses, marketing teams, and decision-makers to evaluate social media performance, understand audience demographics, and assess advertising efficiency.

## Project Objectives

- Integrate cross-platform social media data into a centralized data warehouse.
- Transform raw datasets into structured and analysis-ready information.
- Monitor social media activity and audience engagement.
- Analyze audience demographics and platform adoption.
- Evaluate advertising performance and budget efficiency.
- Support data-driven marketing and business decisions.

## System Features

### 1. Executive Summary Dashboard

Provides a centralized overview of social media performance through key performance indicators and interactive visualizations.

- Total registered users
- Total platform accounts
- Total published posts
- Total audience engagement
- Historical activity trends
- Cross-platform performance comparison

### 2. Audience Analytics Dashboard

Provides insights into audience characteristics, demographic distribution, and platform adoption.

- Age group distribution
- Gender distribution
- User registration trends
- Platform account distribution
- Cross-platform audience analysis

### 3. Advertising Analytics Dashboard

Evaluates advertising campaign performance and allocated budget efficiency.

- Total allocated advertising budget
- Total advertisement clicks
- Total advertisements
- Allocated budget per click
- Average clicks per advertisement
- Total advertisers
- Campaign performance comparison
- Advertising engagement trends

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Data extraction and transformation |
| Pandas | Data preparation and processing |
| SQLAlchemy | Database connectivity |
| SQL | Data manipulation and validation |
| Microsoft SQL Server | Initial staging database |
| MySQL | Staging database and data warehouse |
| MySQL Workbench | Database development and management |
| Google Data Studio | Interactive dashboard visualization |

## Dataset Overview

Zagni Sphere utilizes synthetic social media datasets to demonstrate cross-platform business intelligence and analytical capabilities.

| Component | Details |
|---|---:|
| Social Media Platforms | 4 |
| Source Files | 34 |
| Raw Records | 407,228 |
| Registered Users | 4,973 |
| Platform Accounts | 19,890 |
| Published Posts | 19,647 |
| Total Post Engagements | 71,512 |
| Advertisements | 417 |
| Advertisement Clicks | 18,237 |
| Warehouse Tables | 26 |
| Dimension Tables | 11 |
| Fact Tables | 15 |
| Warehouse Records | 292,477 |

## Data Architecture

The system follows a structured data processing architecture consisting of the following components:

1. Source Data Collection
2. Staging Database
3. Data Preparation and Transformation
4. Analytical Data Warehouse
5. Business Intelligence and Visualization
6. Web-Based Dashboard Integration

## Data Preparation

The source datasets underwent data profiling, cleansing, standardization, integration, and validation to prepare the records for analytical processing.

The data preparation process included:

- Checking for missing and duplicate records.
- Standardizing column names and data types.
- Validating relationships between datasets.
- Standardizing date and time formats.
- Deriving age groups and date classifications.
- Classifying audience reaction types.
- Preparing numerical measures for KPI calculations.

## Data Warehousing

The system utilizes MySQL as its data warehouse management system.

Two database schemas were implemented:

- `zagnisphere_stg` - Contains 34 staging tables used to store raw source records.
- `zagnisphere_dw` - Contains 26 analytical tables used for business intelligence and reporting.

The data warehouse follows a **Fact Constellation Schema**, also known as a Galaxy Schema, consisting of multiple fact tables connected through shared dimension tables.

### Dimension Tables

| Table Name |
|---|
| dim_date |
| dim_platform |
| dim_user |
| dim_post |
| dim_reaction_type |
| dim_advertisement |
| dim_page |
| dim_group |
| dim_story |
| dim_event |
| dim_media_type |

### Fact Tables

| Table Name |
|---|
| fact_posts |
| fact_post_reactions |
| fact_comments |
| fact_comment_reactions |
| fact_platform_accounts |
| fact_advertisements |
| fact_ad_clicks |
| fact_stories |
| fact_story_views |
| fact_page_followers |
| fact_group_memberships |
| fact_group_posts |
| fact_searches |
| fact_post_attachments |
| fact_event_attendance |

## ETL Process

The Extract, Transform, and Load (ETL) process was implemented using Python, Pandas, and SQL to convert raw social media records into structured analytical data.

### Extract

The source datasets were extracted and imported into the staging database. A total of 34 source tables containing 407,228 records were migrated from Microsoft SQL Server to MySQL.

### Transform

The extracted data underwent cleansing, standardization, integration, and restructuring according to the dimensional model of the data warehouse.

Additional attributes and numerical measures were generated to support business intelligence and KPI calculations.

### Load

The transformed records were loaded into the analytical data warehouse. Dimension tables were populated before fact tables to maintain referential integrity.

### Validation

Post-load validation was conducted to verify:

- Source and destination record counts
- Primary key uniqueness
- Foreign key relationships
- Data completeness and consistency
- Date coverage
- Numerical measures
- Source-to-warehouse reconciliation

## Business Value

Zagni Sphere supports business decision-making through three major analytical areas:

| Dashboard | Business Value |
|---|---|
| Executive Summary | Supports overall social media performance monitoring and strategic planning. |
| Audience Analytics | Supports audience segmentation, market identification, and targeted marketing strategies. |
| Advertising Analytics | Supports campaign evaluation and advertising budget allocation. |

## System Access

- **Website:** [Access Zagni Sphere](INSERT_WEBSITE_URL)
- **Dashboard:** [View Interactive Dashboards](INSERT_DASHBOARD_URL)

## Scope and Limitations

- The system utilizes synthetic social media data for academic and demonstration purposes.
- The current implementation consists of three interactive analytical dashboards.
- Advertising efficiency is measured using allocated budgets rather than actual advertising expenses.
- The system does not directly measure advertising ROI due to the absence of conversion and revenue data.
- The published dashboards utilize CSV-based data sources.
- Automatic real-time synchronization between the data warehouse and the dashboards is not implemented.
- Certain chronological inconsistencies exist within the synthetic source datasets.
- Analytical findings demonstrate the capabilities of the system and do not represent actual social media market conditions.

## Project Team

| Member | Role |
|---|---|
| Member 1 | Insert Role |
| Member 2 | Insert Role |
| Member 3 | Insert Role |
| Member 4 | Insert Role |

## Academic Information

- **Institution:** De La Salle-College of Saint Benilde
- **Program:** Bachelor of Science in Information Systems
- **Course:** Business Intelligence
- **Academic Year:** 2026-2027

## Disclaimer

Zagni Sphere was developed for academic and educational purposes. The system is not officially affiliated with Facebook, Instagram, TikTok, or Twitter/X.

All synthetic datasets are used for educational, analytical, and demonstration purposes.

---

**Zagni Sphere | Decode Social Signal. Amplify Brand Impact.**

A central hub and digital ecosystem built to streamline workflows, organize resources, and power modern web experiences.

## Overview

**Zagnisphere** is designed to provide a clean, responsive, and scalable foundation for managing content and interactive features. Whether used as a personal workspace, portfolio hub, or collaborative web platform, it focuses on speed, simplicity, and maintainability.

## Key Features

- **Clean & Responsive Interface:** Adapts seamlessly across desktop, tablet, and mobile screens.
- **Modular Architecture:** Easy-to-navigate codebase structured for quick updates and scalability.
- **Fast Performance:** Lightweight setup with minimal overhead for quick load times.
- **Developer Friendly:** Clear conventions and straightforward setup for easy local development.

## Tech Stack

- **Frontend:** HTML5
- **Backend:** MySQL Server, Python, PowerBI 
- **Version Control:** Git & GitHub

## Getting Started

### Prerequisites

Ensure you have the following installed on your machine:
- [Git](https://git-scm.com/)
- A modern web browser (Chrome, Firefox, Edge, or Safari)
- A code editor such as [VS Code](https://code.visualstudio.com/)

### Installation & Setup

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/danzelmariefernandezsci-pixel/zagnisphere.git](https://github.com/danzelmariefernandezsci-pixel/zagnisphere.git)
