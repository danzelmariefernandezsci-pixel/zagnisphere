# Zagni Sphere - Deployment Guide

## 1. Overview

This document provides instructions for deploying and
configuring the Zagni Sphere Business Intelligence system,
including its website, data warehouse, ETL process, and
interactive analytical dashboards.

## 2. System Requirements

### Software Requirements

- Git
- GitHub account
- Web browser
- Python 3
- MySQL Server
- MySQL Workbench
- Google account with access to Google Data Studio

### Python Dependencies

Install the required Python libraries:

```bash
pip install pandas numpy sqlalchemy pymysql openpyxl
```

## 3. Repository Setup

Clone the project repository:

```bash
git clone INSERT_REPOSITORY_URL
```

Navigate to the project directory:

```bash
cd Zagni-Sphere
```

## 4. Database Configuration

Open MySQL Workbench and establish a connection to
the MySQL Server.

Create the required database schemas:

```sql
CREATE DATABASE IF NOT EXISTS zagnisphere_stg;

CREATE DATABASE IF NOT EXISTS zagnisphere_dw;
```

The database schemas serve the following purposes:

| Schema | Description |
|---|---|
| zagnisphere_stg | Raw data staging and preparation |
| zagnisphere_dw | Centralized analytical data warehouse |

Import the provided SQL scripts or database dump to
initialize the required database tables.

Configure the database connection credentials locally.

Do not include database passwords or other sensitive
credentials in the public repository.

## 5. ETL Execution

The ETL process prepares and integrates the source
datasets into the analytical data warehouse.

### Extraction

- Locate the provided synthetic source datasets.
- Configure the source directory in the ETL script.
- Import the raw records into the staging database.

### Transformation

- Perform data profiling and cleansing.
- Standardize data types and formats.
- Validate relationships between datasets.
- Generate derived attributes and numerical measures.
- Restructure the data into dimension and fact tables.

### Loading

- Populate the dimension tables.
- Populate the fact tables.
- Execute the warehouse validation scripts.
- Verify record counts and database relationships.

The completed warehouse should contain:

| Component | Expected Count |
|---|---:|
| Staging Tables | 34 |
| Dimension Tables | 11 |
| Fact Tables | 15 |
| Total Warehouse Tables | 26 |
| Warehouse Records | 292,477 |

Avoid rerunning initial loading scripts against an
already populated warehouse unless the scripts
explicitly support repeated execution.

## 6. Dashboard Configuration

The analytical dashboards were developed using
Google Data Studio.

### Data Source Setup

1. Open Google Data Studio.
2. Create or open the analytical report.
3. Upload the required CSV datasets.
4. Configure the data source fields and data types.
5. Configure calculated fields and KPI measures.
6. Verify the accuracy of the visualizations.

### Dashboard Pages

The system consists of three analytical dashboards:

- Executive Summary Dashboard
- Audience Analytics Dashboard
- Advertising Analytics Dashboard

### Report Embedding

1. Open the completed Data Studio report.
2. Configure the report sharing permissions.
3. Enable report embedding.
4. Copy the generated embed URL or iframe code.
5. Insert the embed code into the corresponding
   section of the website.
6. Verify that the embedded report loads correctly.

## 7. Website Deployment

The website uses `index.html` as its main entry point.

### GitHub Pages Deployment

1. Upload the website source files to the GitHub
   repository.
2. Ensure that `index.html` is located in the
   selected publishing directory.
3. Open the repository settings.
4. Navigate to the Pages section.
5. Under Build and Deployment, select
   "Deploy from a branch."
6. Select the main branch.
7. Select the root directory if the website files
   are located in the repository root.
8. Click Save.
9. Wait for GitHub Pages to complete the deployment.
10. Access the generated website URL.

### Website URL

```text
https://USERNAME.github.io/REPOSITORY-NAME/
```

Replace USERNAME and REPOSITORY-NAME with the
actual GitHub account and repository name.

## 8. Deployment Architecture

```text
Synthetic Source Datasets
          |
          v
    Staging Database
          |
          v
  Data Preparation / ETL
          |
          v
  MySQL Data Warehouse

  CSV-Based Reporting Data
          |
          v
   Google Data Studio
          |
          v
   Embedded BI Reports
          |
          v
   Zagni Sphere Website
          |
          v
       End Users
```

The current deployment uses CSV-based reporting data.
The MySQL data warehouse is implemented separately
and is not automatically synchronized with the
published dashboards.

## 9. Deployment Validation

After deployment, verify the following:

- [ ] Website loads successfully.
- [ ] Navigation links function correctly.
- [ ] Website assets load correctly.
- [ ] Executive Summary Dashboard is accessible.
- [ ] Audience Analytics Dashboard is accessible.
- [ ] Advertising Analytics Dashboard is accessible.
- [ ] Dashboard filters function correctly.
- [ ] KPI values match the reporting datasets.
- [ ] Embedded reports load for authorized viewers.
- [ ] No sensitive credentials are publicly exposed.

## 10. System Maintenance

To update the analytical dashboards:

1. Update the source datasets.
2. Execute the required ETL processes.
3. Validate the updated warehouse records.
4. Prepare the updated reporting datasets.
5. Update the corresponding Data Studio data sources.
6. Verify the updated dashboard visualizations.

Website updates can be deployed by committing and
pushing the modified website files to the selected
GitHub Pages publishing branch.

## 11. Troubleshooting

| Issue | Possible Solution |
|---|---|
| Website returns a 404 error | Verify the publishing branch and index.html location. |
| Dashboard does not load | Check the report embed URL and sharing permissions. |
| Dashboard requires login | Review the report access permissions. |
| Images or styles do not load | Verify relative file paths and filename capitalization. |
| Database connection fails | Verify MySQL service, port, and credentials. |
| ETL execution fails | Verify dependencies, source paths, and database configuration. |
| KPI values are incorrect | Validate data types, aggregations, and reporting datasets. |

## 12. Deployment Limitations

- The system utilizes synthetic social media data.
- The published dashboards use CSV-based data sources.
- Automatic real-time database synchronization is
  not implemented.
- GitHub Pages hosts the website's static files but
  does not host the MySQL database or execute Python
  ETL scripts.
- Dashboard accessibility depends on the configured
  Google Data Studio sharing permissions.

## 13. System Access

- Website: https://zagnisphere.space/
- Dashboard: https://zagnisphere.space/#dashboard
- Repository: https://github.com/danzelmariefernandezsci-pixel/zagnisphere

---

Zagni Sphere

Decode Social Signal. Amplify Brand Impact.
