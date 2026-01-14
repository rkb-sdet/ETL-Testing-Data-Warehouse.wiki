## ETL Delta Extract Testing – Empty Staging Edge Case

### Context
Now we move into **testing**.

The ETL flow was developed by the developer and handed over for QA validation. Our responsibility is to validate **delta extract behavior** — ensuring **only changed/new data** is loaded, not a full dump.

This lecture focuses on a **real production edge case** where the existing flow fails.

---

### What Type of Testing Is This?

This is called **Delta Extract Testing**.

**Goal:**
- Ensure only incremental (changed/new) data is extracted
- Avoid full reloads on every run

---

### Test Setup (QA Scenario)

1. QA truncates the staging database:
   - `TRUNCATE staging_table;`
2. Staging database is now **completely empty**
3. Delta extraction flow is executed

---

### What Goes Wrong?

#### Step 1: Extract Max Timestamp from Staging

- Query attempts to fetch:
  ```sql
  SELECT MAX(load_timestamp) FROM staging_table;
  ```
- Since staging is empty → result is **NULL**

✅ This behavior is correct

---

#### Step 2: Variable Propagation

- NULL value is stored into variable `MAX_TS_CLEAN`
- This variable is later used in extraction query

---

#### Step 3: Failure in Source Extraction

The extraction query becomes:

```sql
SELECT *
FROM source_table
WHERE load_timestamp > NULL;
```

❌ This fails because:
- `load_timestamp` expects a valid timestamp
- NULL cannot be compared as a timestamp

**Result:** ETL flow fails

---

### Why This Is a Valid QA Bug?

- Works fine when staging has data
- Fails on **first-time load** or **post-cleanup scenarios**
- Common real-world production issue

QA must test:
- Empty staging
- Partial data
- Full data

---

### Fix Strategy (ETL-Side Handling)

We introduce a **Modified JavaScript Value** step to handle NULL timestamps.

---

### JavaScript Logic Used

**Concept:**
- If timestamp is NULL → assign default value
- Else → keep original timestamp

**Default chosen:** `1970-01-01`

Why?
- Safe minimum timestamp
- Ensures all historical data is fetched

---

### Logic Explained (High Level)

- Read first row (`row[0]`)
- Extract `max_load_timestamp`
- Apply condition:

```javascript
if (timestamp == null || timestamp == "") {
  max_ts_clean = "1970-01-01 00:00:00";
} else {
  max_ts_clean = timestamp;
}
```

---

### Variable Overwrite Strategy

- Original variable: `MAX_TS`
- Cleaned variable: `MAX_TS_CLEAN`

We overwrite the global variable using **Set Variables** so downstream transformations always receive a valid timestamp.

---

### Validation Results

#### Case 1: Staging Empty

- Max timestamp → NULL
- JavaScript replaces it with `1970-01-01`
- Extraction query becomes:

```sql
SELECT *
FROM source_table
WHERE load_timestamp > '1970-01-01';
```

✅ All records extracted (expected behavior)

---

#### Case 2: Staging Has Data

- Max timestamp fetched correctly
- JavaScript does NOT modify value
- Only delta data is extracted

✅ Correct incremental load

---

### QA Learning Outcome

As a tester, you must:
- Intentionally break pipelines
- Clear staging tables
- Validate first-time loads
- Validate incremental loads
- Catch NULL-handling defects

This is **real ETL QA work**, not theory.

---

### Summary

- Delta extract logic must handle empty staging
- NULL timestamps are a critical edge case
- JavaScript step is a common enterprise fix
- QA plays a key role in identifying such failures

---

➡️ Next lecture: **More delta extract test scenarios**
