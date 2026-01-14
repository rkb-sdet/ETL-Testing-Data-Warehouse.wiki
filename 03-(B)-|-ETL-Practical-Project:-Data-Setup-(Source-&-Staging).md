# 📘 Lecture 10 – ETL Practical Project: Data Setup (Source & Staging)

---

## 🎯 Lecture Goal (Is lecture ka main objective)

Is lecture ka purpose **ETL project ke liye data setup karna** hai, taaki next lecture se hum **actual ETL pipeline** banana start kar saken.

👉 Ye lecture sirf **foundation / preparation step** hai:
- Source Database ready karna
- CSV file ko samajhna
- Staging Database create karna

⚠️ **Important**: Abhi tak hum ETL pipeline run nahi kar rahe, sirf data prepare kar rahe hain.

---

## 🏗️ Overall ETL Architecture (High Level Flow)

```
MySQL Source DB   +   CSV File (Amazon)
        ↓
     Staging Database
        ↓   (ETL Tool – Pentaho)
  Transformations Applied
        ↓
   Data Warehouse (Star Schema)
```

---

## ✅ Action Items (Step-by-Step)

### 1️⃣ Create Source Database (MySQL)

- Ek **MySQL database** create karna
- Uske andar **sales table** banana
- Ye table **raw / uncleaned data** store karegi

📌 Ye data:
- Directly website / app se aata hai
- Isme inconsistencies hoti hain
- Ye hi ETL ka starting point hota hai

---

### 2️⃣ Insert Data into Source Database

- Lecturer ne **ready-made SQL file** diya hai
- Is file ko MySQL Workbench me run karna hai

Example:
```sql
SELECT * FROM source_db.sales;
```

✔️ Is step ke baad:
- Source DB me data aa jaata hai
- Ye data **dirty / raw** hota hai

---

## 📄 Source Table Structure (Sales Table)

Sales table me typical columns:

- order_id
- customer_name
- city
- email
- product_name
- product_category
- unit_price
- quantity
- order_date

📌 Sab kuch ek hi table me hai (dump style)

---

## 3️⃣ Create Staging Database

- Source DB ke alawa **ek naya database** banaya jata hai → *Staging DB*

### 🔹 Why Staging Database?

- Multiple sources ka data yahin consolidate hota hai
- ETL transformations yahin apply hoti hain
- Source data ko directly touch nahi karte

---

### 4️⃣ Create Same Sales Table in Staging

👉 **Important Concept**

- Staging DB me **exact same schema** ka sales table banaya jata hai
- Reason: Source + CSV dono ka data yahin merge hoga

Extra columns added:
- `is_processed`

⚠️ Ye column future me kaam aayega (Slowly Changing Dimension concept)
Abhi ignore karo 👍

---

## 🔁 Why Same Structure in Source & Staging?

- Data copy / transfer easy hota hai
- ETL pipeline simple ho jaata hai
- Mapping issues kam hote hain

---

## 🗂️ CSV File as Second Data Source

### 📌 Amazon CSV File

- Ek CSV file diya gaya hai (Amazon data)
- Ye external data source hai

Typical issues CSV me:
- City short form (NY instead of New York)
- Extra spaces in email
- Duplicate order IDs

👉 Ye CSV abhi **ETL tool ke through staging me aayega**, manually nahi

---

## 🚫 Important Rule (Testing + ETL point of view)

❌ **CSV data ko manually staging me insert nahi karna**

✔️ Sirf ETL pipeline ke through:
- Extract hoga
- Transform hoga
- Load hoga

Ye hi real-world ETL behavior hai

---

## 🔍 Current Status After This Lecture

| Layer | Status |
|------|-------|
| Source DB | ✅ Data Ready |
| CSV File | ✅ Available |
| Staging DB | ✅ Empty |
| ETL Pipeline | ❌ Not Started |
| Data Warehouse | ❌ Not Created |

---

## 🧠 QA / ETL Testing Insight

Ye lecture sirf data setup ka hai, lekin yahin se **future test cases** nikalte hain:

- Source count vs staging count
- Duplicate handling
- Null values handling
- CSV vs DB data reconciliation

📌 Abhi samajh nahi aayega fully – next lectures me clear ho jayega

---

## ▶️ Next Lecture Preview

➡️ **Pentaho ETL Tool Download & Setup**
➡️ Pehla ETL pipeline banana
➡️ Source + CSV → Staging load

---

📘 *Tip*: Ye lecture boring lag sakta hai, lekin **real ETL projects me ye step mandatory hota hai**.

---

**End of Lecture 10 Notes**
