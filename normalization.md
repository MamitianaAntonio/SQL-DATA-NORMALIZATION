📘 SQL Data Normalization

📌 What is Data Normalization?

Data normalization is a method used to organize a database efficiently in order to:

- avoid data duplication
- prevent inconsistencies
- improve data integrity
- make the database easier to maintain

In short: clean structure = healthy database 🧠

---

🔹 **First Normal Form (1NF)**

**Rules:**

- Each column must contain atomic values
- No multiple values in a single field
- Each record must be unique

❌ **Bad example:**

| id | name | languages |
|----|------|-----------|
| 1 | Alex | PHP, JS |

✅ **Good example:**

**Users**

| id | name |
|----|------|
| 1 | Alex |

**Languages**

| user_id | language |
|---------|----------|
| 1 | PHP |
| 1 | JS |

👉 One value per cell. Always.

---

🔹 **Second Normal Form (2NF)**

**Rules:**

- Must already be in 1NF
- All non-key columns must depend on the **entire** primary key

❌ **Problem:**
| order_id | product_id | product_name |
`product_name` depends on `product_id`, not on the whole key.

✅ **Solution:**

**Orders**
| order_id | product_id |

**Products**
| product_id | product_name |

---

🔹 **Third Normal Form (3NF)**

**Rules:**

- Must be in 2NF
- No transitive dependency

❌ **Bad example:**
| user_id | city | postal_code |
Postal code depends on city, not on user.

✅ **Good design:**

**Users**
| user_id | city |

**Cities**
| city | postal_code |

---

🧠 **Quick Summary**

| Form | Purpose                |
| ---- | ---------------------- |
| 1NF  | No multiple values     |
| 2NF  | No partial dependency  |
| 3NF  | No indirect dependency |

---

🧪 **Example (Before / After)**

❌ **Not normalized**
Client(id, name, Products)

✅ **Normalized**
Client(id, name)
Products(id, name)
Order(client_id, product_id)

---

💡 **Why Normalization Matters**
✔ Cleaner database
✔ Less redundancy
✔ Easier updates
✔ Better performance
✔ More professional database design

---

📝 **Personal Note**
Normalization helps structure a database correctly by separating concerns and avoiding duplicated data. It improves consistency and long-term maintainability.
