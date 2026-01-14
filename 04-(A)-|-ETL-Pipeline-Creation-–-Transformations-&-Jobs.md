## 🔹 ETL Pipeline Creation – Transformations & Jobs (Pentaho PDI)

### 🔸 Two Core Components in Pentaho

#### 1️⃣ Transformation
- A **single task** inside ETL
- Examples:
  - Read data from source DB / CSV
  - Clean or modify data
  - Load data into another table
- In simple words:
  > **One logical step = One Transformation**

#### 2️⃣ Job
- A **collection of transformations** connected together
- Executes tasks **sequentially**
- Example flow:
  - A → B → C → D
  - A = Extract
  - B, C = Transform
  - D = Load

> 🔁 Connecting multiple transformations into one flow = **ETL Job / Pipeline**

---

### 🔸 ETL Strategy Used Here

We follow a **2-step approach**:

#### Step 1️⃣ Extraction + Load to Staging
- Pull data from:
  - MySQL Source DB
  - CSV files (later)
- Dump **raw data** into **Staging Database**

#### Step 2️⃣ Transformation
- Clean
- Deduplicate
- Apply business rules
- Load into **Data Warehouse** (later)

> 📌 First consolidate all source data into **staging**, then clean it.

---

### 🔸 Real-World Challenge: Incremental Data

#### Problem
- Day 1: 100 records → extracted
- Day 2: +5 new records
- If we do `SELECT *` again:
  - Old 100 + New 5 = 105 records
  - ❌ Duplicate processing

#### Key Concept
- ETL must extract **only NEW data**, not already processed data
- Incremental logic will be handled later

> ⚠️ For now, we start with **full extraction** to understand basics

---

### 🔸 Creating First Transformation (Extraction)

#### Step 1️⃣ Table Input (Read from Source)
- Drag **Table Input** step
- Purpose: Read data from source DB

##### Connection Setup (Source DB)
- Database: **MySQL**
- Access: Native (JDBC)
- Host: `localhost`
- Port: `3306`
- Database name: `source_db`
- Username & Password: (same as MySQL setup)
- Test connection ✅

##### Query Example
```sql
SELECT * FROM sales_raw;
```

- Click **Preview** to verify data

---

### 🔸 MySQL JDBC Driver Issue (Common Error)

#### Error
- Database exception / driver not found

#### Fix
1. Download **MySQL JDBC Connector** (Platform Independent)
2. Extract ZIP → locate `.jar` file
3. Paste `.jar` into:
   - `Pentaho/data-integration/lib`
4. Restart **Pentaho Data Integration tool** (not system)

✅ Preview works after restart

---

### 🔸 Table Output (Write to Staging)

#### Purpose
- Dump extracted data into **staging database table**

#### Step 2️⃣ Table Output Configuration
- Drag **Table Output** step
- Connect **Table Input → Table Output**

##### Connection Setup (Staging DB)
- Same MySQL config
- Only difference:
  - Database name = `staging_db`

##### Target Table
- Select staging table (already created via SQL)

---

### 🔸 Field Mapping (Important)

- Enable **Specify database fields**
- Click **Get Fields**

| Staging Table Column | Source Stream Column |
|---------------------|----------------------|
| order_id            | order_id             |
| product_id          | product_id           |
| sales_amount        | sales_amount         |

> ✔ Always verify mapping before execution

---

### 🔸 Running the Transformation

- Save transformation as: **Extraction**
- Click **Run ▶️**
- Green logs = Success

#### Result
- Source data copied into **staging database**
- Verified via SQL query

---

### 🔸 Power of ETL Tools

- No need to write complex insert queries
- Supports multiple databases:
  - MySQL
  - Oracle
  - PostgreSQL
  - MongoDB
  - Redshift
  - SAP HANA
  - SQLite

> ETL tool handles all heavy lifting — just configure connections

---

### 🔜 What’s Next
- Incremental extraction logic
- CSV file → staging load
- Data cleaning & transformation steps
- Job creation (connecting transformations)

📘 **This lecture focused ONLY on extraction basics**