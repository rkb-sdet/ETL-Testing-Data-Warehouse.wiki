# Data Warehouse Data Models – Star Schema (Lecture 7)

## 1. Data Warehouse = Database with a Purpose
- Data Warehouse technically **database hi hota hai**
- Difference yeh hai ki iska **purpose sirf data store karna nahi**, balki **analysis & reporting** hota hai
- Isliye data ko sirf dump nahi karte, **properly organize** karte hain

---

## 2. Why Do We Need Data Models in Data Warehouse?

### Simple Socho 👕 (Closet Example)
- Sab kapde, shoes, gadgets ek jagah dump → **messy closet** ❌
- Shirts alag, pants alag, shoes alag → **organized closet** ✅

➡️ Same logic Data Warehouse mein apply hota hai

### Key Reason
- **Business log data ko business-friendly way mein dekhna chahte hain**
- Computer ko farak nahi padta, but **humko padta hai** 😄

Isliye hum **Data Models** use karte hain

---

## 3. Popular Data Warehouse Data Models

- ⭐ **Star Schema** (Most popular)
- ❄️ Snowflake Schema (Next lecture)

👉 Is lecture mein hum **Star Schema** samajh rahe hain

---

## 4. What is Star Schema?

Star Schema mein:
- **1 Fact Table (Center mein)**
- **Multiple Dimension Tables (Side mein)**

Diagram conceptually:

```
        Customer Dimension
              |
Product ---- Fact (Sales) ---- Date
              |
         Other Dimensions
```

---

## 5. Fact Table – Business Measurements

### Fact Table kya hota hai?
- Sirf **numbers / measurements** store karta hai

### Examples:
- Sales Amount
- Quantity
- Revenue
- Discount

### QA Example 🧪
Jaise aap test report bhejte ho:
- Total test cases
- Passed / Failed count

➡️ Sab **numbers**

Waise hi **Fact Table = numbers table**

---

## 6. Dimension Tables – Descriptive Information

Dimension tables **metadata / descriptive data** rakhte hain

### Examples:

#### Customer Dimension
- Customer Name
- City
- Email
- Pin Code

#### Product Dimension
- Product Name
- Category

#### Date Dimension
- Date
- Month
- Quarter
- Weekend / Holiday flag

---

## 7. Keys Concept (Very Important 🔑)

### Primary Key
- Har Dimension table ka ek **unique key** hota hai
- Example:
  - Customer_Key
  - Product_Key
  - Date_Key

### Foreign Key
- Fact table mein yeh keys **foreign key** ban jaati hain

➡️ Fact table sirf keys + numbers rakhta hai

---

## 8. Source Data vs Data Warehouse Data

### Source / Staging Data (Raw & Messy)
- Sab kuch ek hi table mein
- Customer + Product + Date + Amount
- Inconsistencies hoti hain:
  - New York vs NY
  - Invalid emails

### Transformations Applied
- City normalization (NY → New York)
- Email validation
- Missing values handling

---

## 9. Loading into Star Schema

### Fact Table (Sales)
| Customer_Key | Product_Key | Date_Key | Quantity | Amount |
|-------------|-------------|----------|----------|--------|
| 2 | 2 | 101 | 2 | 1600 |

### Customer Dimension
| Customer_Key | Name | City | Email |
|--------------|------|------|-------|
| 2 | Sarah Johnson | Chicago | sj@email.com |

### Product Dimension
| Product_Key | Product | Category |
|-------------|---------|----------|
| 2 | Smartphone | Electronics |

---

## 10. Why Star Schema is Powerful?

### ✅ Advantages
- Easy to understand
- Business-friendly
- Faster queries
- Better performance
- Clean separation of **numbers vs details**

### ❌ Without Star Schema
- Single huge table
- Slow queries
- Difficult reporting

---

## 11. QA Perspective – Why This Matters?

As an ETL Tester:
- Aap **Data Warehouse ko query karoge**
- Agar data model nahi samjha → galat queries

### QA Must Know:
- Kaunsa data **Fact table mein hona chahiye**
- Kaunsa data **Dimension table mein hona chahiye**
- Keys correctly mapped hain ya nahi

---

## 12. What’s Next?

Next lecture mein:
- ⭐ Star Schema ke **performance benefits**
- ❄️ Snowflake Schema
- Comparison & QA impact

---

### ✅ Summary
- Data Warehouse = organized database
- Star Schema = most popular data model
- Fact = numbers
- Dimension = descriptive data
- ETL Testing strongly depends on data model understanding

🚀 Ab hum **practical-ready foundation** bana chuke hain
