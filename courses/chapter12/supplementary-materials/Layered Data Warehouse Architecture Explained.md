# Layered Data Warehouse Architecture Explained: From ODS to ADS

This document provides an in-depth explanation of the design principles, evolutionary logic, and practical applications of the four-layer ODS, DWD, DWS, and ADS data warehouse architecture, helping readers develop a clear understanding of data layering.

## 1. Core Concept: Entropy Reduction in Data Governance

In essence, data layering is an industrial processing pipeline that transforms "raw data" into "data assets". Its primary objective is to reduce entropy in data governance through **decoupling** and **reusability**.

- **Decoupling**: Each layer focuses only on specific processing logic (such as cleansing, standardization, or aggregation). The layers are loosely coupled, and intermediate layers buffer the impact of upstream business changes on downstream systems.
- **Reusability**: Intermediate layers (DWD/DWS) serve as a shared data foundation that multiple downstream applications can reuse, avoiding redundant development and waste of computational resources.

The form of data evolves across the layers as follows:

- **ODS**: Original, disorganized, high-fidelity data (Raw Data)
- **DWD**: Standardized, cleansed, detailed data (Clean Data)
- **DWS**: Summarized, aggregated, subject-oriented data (Aggregated Data)
- **ADS**: Streamlined, result-oriented, business-specific data (Business Data)

## 2. Accessible Analogy: A Standardized Central Kitchen Production Line

To better understand the layered architecture, we can compare it to the "central kitchen" model used in the modern catering industry:

- **ODS Layer (Procurement and Storage)**:

  - **Action**: Potatoes, live fish, and vegetables delivered by suppliers are moved into the warehouse exactly as received, with dirt still on them.
  - **Principle**: **Preserve the original state**. Even defective supplies must be recorded accurately so that any subsequent problem can be traced to its source.

- **DWD Layer (Washing, Cutting, and Preparation)**:

  - **Action**: Wash vegetables, peel them, cut them into strips, and remove fish scales. Regardless of the supplier, raw ingredients are processed into cleaned ingredients of uniform specifications.
  - **Principle**: **Standardization**. Eliminate differences between source systems and establish a unified internal standard.

- **DWS Layer (Semi-Finished Product Processing)**:

  - **Action**: Prepare French fries, stir-fried shredded meat, and fish soup stock (unseasoned).
  - **Principle**: **General-purpose reuse**. Prepared fries can be used for both "American-style French fries" and a "French fry burger". Shared processing steps are completed at this layer.

- **ADS Layer (Refined Plating)**:
  - **Action**: Serve fries topped with ketchup and fish soup garnished with chopped scallions to specific tables (CEO, finance, operations).
  - **Principle**: **On-demand customization**. Provide finished products according to each guest's specific preferences, presenting only the results and concealing the complex preparation process.

## 3. Worked Case Study: The Transformation of a Bank Transfer Record into Higher-Level Information

The following example uses an interbank transfer to illustrate the specific changes in the form of a data record across the four-layer architecture.

### 3.1 ODS Layer (Operational Data Store) - Raw Facts

- **Scenario**: A user initiates a transfer through mobile banking.
- **Data Form**: Unstructured or semi-structured logs and database binlogs, retaining original field names and encodings.
- **Key Characteristic**: **Lossless snapshot**.

```json
// ODS layer data example: raw_transfer_log
// Pain points: obscure field names, poorly readable timestamps, and unclear status codes
{
  "ts": "1639012345",
  "u_id": "A1001",
  "amt": "100.00",
  "st": "1",
  "ch": "MB"
}
```

### 3.2 DWD Layer (Data Warehouse Detail) - Standardized Detailed Data

- **Action**: Perform ETL cleansing, data dictionary mapping, and dimension joins.
- **Data Form**: Structured tables with clear field names and standardized enumerated values.
- **Key Characteristic**: **Consistent definitions**. For example, map "MB", "Mobile", and "App" from all source systems to the standard value "Mobile_Bank".

```sql
-- DWD layer data example: fact_transfer_detail
-- Value: eliminates ambiguity and provides consistent detailed data across the bank
SELECT
    '2023-12-09 10:59:05' AS transfer_time,
    'A1001'               AS user_id,
    100.00                AS amount,
    'Success'             AS status,       -- Status code 1 is mapped to Success
    'Mobile_Bank'         AS channel       -- Channel code MB is mapped to Mobile_Bank
;
```

### 3.3 DWS Layer (Data Warehouse Service) - Light Aggregation/Wide Tables

- **Action**: Aggregate by time (day), entity (person), and dimension (channel).
- **Data Form**: Statistical tables, with substantially lower data volumes than the detailed layer.
- **Key Characteristic**: **Subject orientation**. Answer general business questions such as "What was the total amount transferred through mobile banking yesterday?"

```sql
-- DWS layer data example: agg_daily_channel_stats
-- Value: accelerates queries and establishes shared metrics
SELECT
    '2023-12-09'  AS date,
    'Mobile_Bank' AS channel,
    50000         AS total_count,
    5000000.00    AS total_amount
;
```

### 3.4 ADS Layer (Application Data Service) - Business Results

- **Action**: Filter, sort, calculate ratios, and perform year-over-year and period-over-period analyses.
- **Data Form**: Reporting data that interfaces directly with large BI dashboard displays or reporting systems.
- **Key Characteristic**: **Application orientation**. For example, a bank president's executive dashboard needs to focus only on key business performance indicators.

```sql
-- ADS layer data example: report_ceo_daily
-- Value: directly supports decision-making
SELECT
    'Mobile_Bank_Revenue' AS metric_name,
    5000000.00            AS value,
    '+5.2%'               AS wow_growth  -- Period-over-period growth rate
;
```

## 4. Common Misconceptions and Best Practices

### 4.1 The Boundary Between DWD and DWS

- **Misconception**: DWS is merely a simple summation of DWD data.
- **Correct Understanding**: The core value of the DWS layer (particularly wide tables) lies in **joining related data**. It often combines multiple related DWD tables (such as orders, payments, and logistics) into a single wide table, thereby supporting analysis across business domains.

### 4.2 Why Not Compute ADS Directly from ODS?

- **Answer**: It is technically feasible but unsustainable from an engineering perspective.
- **Reason**: If the logic of a business system changes (for example, the status code for "Success" changes from 1 to 2), developing directly against ODS would require modifications to hundreds of downstream report SQL queries. With a layered architecture, only one mapping rule in the DWD layer needs to be modified, allowing all downstream reports to adapt automatically. This is the **shielding effect of the intermediate layer**.

### 4.3 Distinctive Characteristics of the ADS Layer

- **Best Practice**: The ADS layer generally does not prioritize data model normalization. Instead, it prioritizes **query performance** and **alignment with business needs**. To improve response speed, a moderate degree of data redundancy is permitted in the ADS layer.
