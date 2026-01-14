# Incremental Data Load in ETL (Avoiding Duplicate Data)

## Problem Recap
In the previous extraction logic, every time the ETL ran:
- All records from **source** were again loaded into **staging**
- This caused **duplicate data** in staging
- Extra overhead for cleaning and loading into Data Warehouse

👉 **This is not acceptable in real ETL systems**.

---

## Goal of This Lecture
Load **only NEW records** into staging when ETL runs again.

We will achieve this using:
- `load_timestamp`
- `MAX(load_timestamp)` logic
- **Variables** in Pentaho

---

## Key Concept: Incremental Load

**Rule:**
> Load only records whose `load_timestamp` is **greater than** the latest timestamp already present in staging.

---

## Step 1: Create a New Transformation (Do NOT touch old extraction)

- Go to **File → New → Transformation**
- This transformation will:
  - Read staging table
  - Find the **maximum load_timestamp**

---

## Step 2: Table Input – Read from Staging Database

- Add **Table Input** step
- Connection: **Staging DB**
- Query:

```sql
SELECT MAX(load_timestamp) AS max_load_timestamp
FROM sales_raw;
```

- Preview → You will see **latest timestamp** (example: `2023-05-21`)

✔ This tells us till which point data is already processed

---

## Step 3: Share Database Connection (Important)

Pentaho does **not auto-share DB connections** across transformations.

### What to do:
- Go to **View → Database Connections**
- Right-click on staging DB
- Click **Share**

✅ Now this connection is available in all future transformations

---

## Step 4: Store Timestamp in a Global Variable

### Why Variable?
- Field values exist only **inside one transformation**
- We want this timestamp available in **other transformations/jobs**

### Add Step: `Set Variables`

- Field name: `max_load_timestamp`
- Variable name: `MAX_TS_CLEAN`
- Scope: **Java Virtual Machine (JVM)**

✔ Now this timestamp is globally available

---

## Step 5: Get Variable in Extraction Transformation

Variables do NOT automatically enter transformations.

### Add Step: `Get Variables`

- Variable name:
```
${MAX_TS_CLEAN}
```
- Type: **Timestamp**
- Give any output field name

⚠ Without this step, variables will NOT work

---

## Step 6: Modify Source Extraction Query

Go to **Table Input** (Source DB) and update query:

```sql
SELECT *
FROM sales_raw
WHERE load_timestamp > ${MAX_TS_CLEAN}
```

### VERY IMPORTANT
✔ Enable checkbox:
> **Replace variables in script at runtime**

Without this, Pentaho will throw **Incorrect timestamp value** error

---

## Step 7: Run the Flow

### Case 1: No New Data
- ETL runs successfully
- No rows extracted
- No duplication

✔ Expected behavior

### Case 2: New Records Added to Source
- Only new records are pulled
- Loaded into staging
- Old data untouched

✔ Perfect incremental load

---

## Final Result

✔ Duplicate data problem solved
✔ Efficient ETL
✔ Industry-standard incremental logic
✔ Scalable for large datasets

---

## Key Takeaways

- Always use **incremental load** in ETL
- `MAX(timestamp)` is a common strategy
- Variables help pass values across transformations
- `Get Variables` + `Set Variables` are mandatory
- Always enable **Replace variables at runtime**

---

➡ Next lecture: More transformation logic & ETL pipeline enhancement