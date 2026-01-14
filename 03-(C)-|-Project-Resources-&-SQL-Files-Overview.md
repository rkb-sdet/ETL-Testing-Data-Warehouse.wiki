## Lecture 11 – Project Resources & SQL Files Overview (Quick Update)

### 🎯 Lecture Objective
Is lecture ka main goal hai aapko **project ke resources (SQL files)** se familiar karana, taaki aap next sections me ETL pipeline ko **parallelly practice** kar sako bina confusion ke.

---

## 📂 Files Provided in This Lecture

Total **3 important SQL files** + **1 CSV file** aapko milenge, jo poore project ke foundation hain.

---

### 1️⃣ Source_StagingSetup.sql (MOST IMPORTANT)

👉 Ye **main setup file** hai.

Is file me kya-kya hai:
- ✔ Source Database creation
- ✔ Staging Database creation
- ✔ Data Warehouse Database creation
- ✔ Source tables schema
- ✔ Staging tables schema
- ✔ Dimension tables (Customer, Product, Date)
- ✔ Fact table (Sales)
- ✔ Insert queries for source data

📌 **Usage:**
- Is file ko MySQL Workbench me paste karo
- Run karo
- Poora environment ready ho jaata hai

💡 Tip:
> Jab instructor lecture me queries run kare, aap simply **same file se copy-paste** karke parallel practice kar sakte ho.

---

### 2️⃣ truncates_select.sql (RESET & QUICK CHECK FILE)

👉 Ye file tab use hoti hai jab:
- Galti se wrong data load ho gaya ho
- Fresh start karna ho

Isme kya hai:
- 🔹 TRUNCATE statements (tables clean karne ke liye)
- 🔹 SELECT * queries (quick verification ke liye)

📌 **Usage:**
- Staging tables clean karna
- Dimension / Fact tables reset karna
- Pipeline testing ke baad fresh run

---

### 3️⃣ tests.sql (ETL Testing Queries – Future Use)

👉 Ye file **ETL Testing scenarios** ke liye use hogi.

Isme:
- ✔ Validation queries
- ✔ Row count checks
- ✔ Transformation verification queries

📌 Abhi poori tarah develop nahi hui hai
📌 Aane wali lectures me gradually build hogi

---

### 4️⃣ sales2.csv (External Data Source)

👉 Ye CSV file **Amazon / External system** ka data represent karti hai.

📌 Iska use:
- CSV → Staging load
- Database source ke saath data consolidate karna

---

## 🔁 How You Should Use These Files

✔ Sabse pehle `Source_StagingSetup.sql` run karo
✔ CSV file ko system me ready rakho
✔ Staging aur Warehouse tables **manually insert mat karo**
✔ Data flow sirf **ETL pipeline ke through** hona chahiye

---

## ⚠️ Important Note (ETL Code)

- Pentaho ETL pipeline code **abhi provide nahi kiya jayega**
- Jab poora pipeline complete ho jaayega:
  - ✔ Transformation files
  - ✔ Job files
  - ✔ Import steps

👉 Sab kuch ek lecture me clearly bataya jayega

---

## 🧠 Key Takeaway

> SQL files = **Foundation**
> ETL pipeline = **Automation layer**
> ETL testing = **Validation layer**

Agar foundation strong hai, to testing automatically easy ho jaati hai 💪

---

➡️ **Next Lecture:** Pentaho ETL Tool download & first pipeline creation