I see the Mermaid syntax error. Let me fix that and provide you with a clean, corrected version of the normalization guide with properly formatted diagrams.

---

# 🗄️ PostgreSQL Normalization: Zero to Hero Guide
## (Database Design jo Production me kaam aaye)

> **"Normalization = Data ko ek hi jagah rakhna, baar-baar nahi likhna"**

Yeh guide aapko **RDBMS Designer** banayegi. Chahe aap interview de rahe ho ya koi real project (like e-commerce, banking) bana rahe ho, ye concepts aapki backbone banenge.

---

## 📚 Table of Contents
1. [Normalization kyun? (The Problem)](#1-normalization-kyun-the-problem)
2. [Functional Dependency (The Foundation)](#2-functional-dependency-the-foundation)
3. [First Normal Form (1NF)](#3-first-normal-form-1nf)
4. [Second Normal Form (2NF)](#4-second-normal-form-2nf)
5. [Third Normal Form (3NF)](#5-third-normal-form-3nf)
6. [Visual Summary with Diagrams](#6-visual-summary-with-diagrams)
7. [Production Queries](#7-production-queries)
8. [Normalization vs Denormalization](#8-normalization-vs-denormalization)
9. [Advanced Normal Forms](#9-advanced-normal-forms)
10. [Best Practices](#10-best-practices)

---

## 1. Normalization kyun? (The Problem)

Ek **book store** ka database bana rahe ho. Aapne ek hi table mein sab kuch daal diya:

```sql
CREATE TABLE bad_design (
    order_id INT,
    customer_name TEXT,
    customer_phone TEXT,
    customer_city TEXT,
    book_title TEXT,
    book_author TEXT,
    book_price INT,
    order_date DATE
);
```

Data kuch aisa dikhega:

| order_id | customer_name | phone | city | book_title | author | price |
|----------|---------------|-------|------|------------|--------|-------|
| 101 | Rahul | 99999 | Delhi | PostgreSQL 101 | R. Kumar | 500 |
| 101 | Rahul | 99999 | Delhi | SQL Mastery | A. Singh | 300 |
| 102 | Priya | 88888 | Mumbai | Python Guide | P. Gupta | 400 |

### 🔴 Teen Badi Problems

**1. Update Anomaly** - Ek hi customer ka phone 2 jagah hai. Change kiya to dono jagah change karna padega.
```sql
-- Galat: Sirf ek row update hogi
UPDATE bad_design SET customer_phone = '9999900000' 
WHERE customer_name = 'Rahul' AND book_title = 'PostgreSQL 101';
-- Doosri row purani rah jayegi!
```

**2. Insert Anomaly** - Naya customer register karna ho jisne order nahi kiya? Impossible. `order_id` NULL nahi ho sakta.

**3. Delete Anomaly** - Order delete kiya to customer ka data bhi delete ho gaya.

---

## 2. Functional Dependency (The Foundation)

**Simple Rule:** "Agar Column A pata hai to kya Column B uniquely pata hai?"

Is notation me likhte hain: **A → B** (A determines B)

### Examples:
- `customer_id → customer_name, customer_phone` (ID pata hai to naam aur phone pata hai)
- `product_id → product_price` (Product ID pata hai to price pata hai)
- `{order_id, product_id} → quantity` (Order ID + Product ID se quantity pata hai)

### Types of Dependencies:

| Dependency Type | Definition | Example |
|----------------|------------|---------|
| **Full Dependency** | Non-key column poore composite key par depend karta hai | `quantity` poore `{order_id, product_id}` par depend |
| **Partial Dependency** | Non-key column sirf composite key ke ek hisse par depend | `customer_name` sirf `order_id` par depend, `product_id` par nahi ❌ |
| **Transitive Dependency** | Non-key column kisi aur non-key column par depend | `pincode → city` (dono non-key hain) ❌ |

---

## 3. First Normal Form (1NF)

### Rules:
1. Har column mein **atomic** value (ek cell mein ek hi value)
2. Har column same type ki values rakhe
3. Har row unique ho (Primary Key)

### ❌ Before 1NF (Problem)

| order_id | book_title |
|----------|------------|
| 101 | PostgreSQL 101, SQL Mastery | ← Ek cell mein do values ❌

### ✅ After 1NF (Solution)

**Table 1: `orders_1nf`**
```sql
CREATE TABLE orders_1nf (
    order_id INT PRIMARY KEY,
    customer_name TEXT,
    customer_phone TEXT,
    customer_city TEXT,
    order_date DATE
);
```

| order_id | customer_name | customer_phone | customer_city | order_date |
|----------|---------------|----------------|---------------|------------|
| 101 | Rahul | 99999 | Delhi | 2024-01-01 |
| 102 | Priya | 88888 | Mumbai | 2024-01-02 |

**Table 2: `order_details_1nf`**
```sql
CREATE TABLE order_details_1nf (
    order_id INT,
    book_title TEXT,
    book_author TEXT,
    book_price INT,
    PRIMARY KEY (order_id, book_title)
);
```

| order_id | book_title | book_author | book_price |
|----------|------------|-------------|------------|
| 101 | PostgreSQL 101 | R. Kumar | 500 |
| 101 | SQL Mastery | A. Singh | 300 |
| 102 | Python Guide | P. Gupta | 400 |

✅ **1NF Done!** Ab har cell mein single value hai.

---

## 4. Second Normal Form (2NF)

### Rules:
1. Pehle 1NF mein ho
2. **No Partial Dependency** - Non-key columns poore composite key par depend karein

### ❌ Before 2NF (Partial Dependency)

`order_details_1nf` table mein:
- Primary Key = `(order_id, book_title)`
- `book_author` sirf `book_title` par depend karta hai ❌
- `book_price` sirf `book_title` par depend karta hai ❌

### ✅ After 2NF (Solution)

**Table 1: `orders_2nf`**
```sql
CREATE TABLE orders_2nf (
    order_id INT PRIMARY KEY,
    customer_name TEXT,
    customer_phone TEXT,
    customer_city TEXT,
    order_date DATE
);
```

**Table 2: `books_2nf`** (Naya table - book details alag)
```sql
CREATE TABLE books_2nf (
    book_title TEXT PRIMARY KEY,
    book_author TEXT,
    book_price INT
);
```

| book_title | book_author | book_price |
|------------|-------------|------------|
| PostgreSQL 101 | R. Kumar | 500 |
| SQL Mastery | A. Singh | 300 |
| Python Guide | P. Gupta | 400 |

**Table 3: `order_items_2nf`** (Linking table - sirf order_id aur book_title)
```sql
CREATE TABLE order_items_2nf (
    order_id INT,
    book_title TEXT,
    PRIMARY KEY (order_id, book_title)
);
```

| order_id | book_title |
|----------|------------|
| 101 | PostgreSQL 101 |
| 101 | SQL Mastery |
| 102 | Python Guide |

✅ **2NF Done!** Ab book ki details ek hi jagah stored hain.

---

## 5. Third Normal Form (3NF)

### Rules:
1. Pehle 2NF mein ho
2. **No Transitive Dependency** - Non-key columns ka kisi aur non-key column par dependency na ho

### ❌ Before 3NF (Transitive Dependency)

`orders_2nf` table mein:
- `customer_pincode → customer_city` (Dono non-key hain) ❌

### ✅ After 3NF (Solution)

**Table 1: `pincodes`** (Lookup table)
```sql
CREATE TABLE pincodes (
    pincode INT PRIMARY KEY,
    city TEXT NOT NULL,
    state TEXT
);

INSERT INTO pincodes VALUES
(110001, 'Delhi', 'Delhi'),
(400001, 'Mumbai', 'Maharashtra');
```

**Table 2: `customers`** (Customer details alag)
```sql
CREATE TABLE customers (
    customer_id SERIAL PRIMARY KEY,
    name TEXT NOT NULL,
    phone TEXT UNIQUE NOT NULL,
    pincode INT REFERENCES pincodes(pincode)
);

INSERT INTO customers (name, phone, pincode) VALUES
('Rahul', '9999900011', 110001),
('Priya', '8888800022', 400001);
```

**Table 3: `orders`** (Order details alag)
```sql
CREATE TABLE orders (
    order_id SERIAL PRIMARY KEY,
    customer_id INT REFERENCES customers(customer_id),
    order_date DATE NOT NULL
);

INSERT INTO orders (customer_id, order_date) VALUES
(1, '2024-01-01'),
(2, '2024-01-02');
```

**Table 4: `books`** (Book details)
```sql
CREATE TABLE books (
    book_id SERIAL PRIMARY KEY,
    title TEXT UNIQUE NOT NULL,
    author TEXT NOT NULL,
    price INT NOT NULL
);

INSERT INTO books (title, author, price) VALUES
('PostgreSQL 101', 'R. Kumar', 500),
('SQL Mastery', 'A. Singh', 300),
('Python Guide', 'P. Gupta', 400);
```

**Table 5: `order_items`** (Linking table with quantity)
```sql
CREATE TABLE order_items (
    order_id INT REFERENCES orders(order_id),
    book_id INT REFERENCES books(book_id),
    quantity INT DEFAULT 1,
    PRIMARY KEY (order_id, book_id)
);

INSERT INTO order_items VALUES
(1, 1, 1),  -- Order 1, Book 1, Quantity 1
(1, 2, 2),  -- Order 1, Book 2, Quantity 2
(2, 3, 1);  -- Order 2, Book 3, Quantity 1
```

✅ **3NF Done!** Ab schema **production-ready** hai.

---

## 6. Visual Summary with Diagrams

### Normalization Flow
```
📦 RAW DATA (Bad Design)
        ↓
[1NF] Atomic Values
        ↓
[2NF] No Partial Dependency (Books alag)
        ↓
[3NF] No Transitive Dependency (Customers + Pincodes alag)
        ↓
✅ Production-Ready Schema
```

### Final Schema Structure

```
┌─────────────────┐       ┌─────────────────┐
│   pincodes      │       │   customers     │
├─────────────────┤       ├─────────────────┤
│ pincode (PK)    │<──────│ pincode (FK)    │
│ city            │       │ customer_id (PK)│
│ state           │       │ name            │
└─────────────────┘       │ phone           │
                          └────────┬────────┘
                                   │
                          ┌────────▼────────┐
                          │    orders       │
                          ├─────────────────┤
                          │ order_id (PK)   │
                          │ customer_id (FK)│
                          │ order_date      │
                          └────────┬────────┘
                                   │
                          ┌────────▼────────┐
                    ┌─────┤  order_items    │
                    │     ├─────────────────┤
                    │     │ order_id (FK)   │
                    │     │ book_id (FK)    │
                    │     │ quantity        │
                    │     └────────┬────────┘
                    │              │
┌─────────────────┐ │              │
│    books        │ │              │
├─────────────────┤ │              │
│ book_id (PK)    ├─┘              │
│ title           │                │
│ author          │                │
│ price           │                │
└─────────────────┘                │
                                   │
                          ┌────────▼────────┐
                          │ Final Query     │
                          │ SELECT ...      │
                          │ JOIN 5 tables   │
                          └─────────────────┘
```

---

## 7. Production Queries

### Fetch Complete Order Invoice
```sql
-- Customer ka poora order history with details
SELECT 
    c.name AS customer_name,
    c.phone,
    p.city,
    o.order_id,
    o.order_date,
    b.title AS book_title,
    b.author,
    oi.quantity,
    b.price AS unit_price,
    (oi.quantity * b.price) AS line_total
FROM customers c
JOIN pincodes p ON c.pincode = p.pincode
JOIN orders o ON c.customer_id = o.customer_id
JOIN order_items oi ON o.order_id = oi.order_id
JOIN books b ON oi.book_id = b.book_id
WHERE c.customer_id = 1
ORDER BY o.order_date DESC;
```

**Output:**
| customer_name | phone | city | order_id | order_date | book_title | quantity | unit_price | line_total |
|--------------|-------|------|----------|------------|------------|----------|------------|------------|
| Rahul | 9999900011 | Delhi | 1 | 2024-01-01 | PostgreSQL 101 | 1 | 500 | 500 |
| Rahul | 9999900011 | Delhi | 1 | 2024-01-01 | SQL Mastery | 2 | 300 | 600 |

### Update Data - Sirf Ek Jagah
```sql
-- Book price change - sirf ek jagah update
UPDATE books SET price = 550 WHERE title = 'PostgreSQL 101';

-- Customer phone change - sirf ek jagah update
UPDATE customers SET phone = '9999900000' WHERE customer_id = 1;

-- Dono cases mein data consistent rahega!
```

### Report Query - Total Sales per City
```sql
SELECT 
    p.city,
    COUNT(DISTINCT o.order_id) AS total_orders,
    SUM(oi.quantity * b.price) AS total_revenue
FROM pincodes p
JOIN customers c ON p.pincode = c.pincode
JOIN orders o ON c.customer_id = o.customer_id
JOIN order_items oi ON o.order_id = oi.order_id
JOIN books b ON oi.book_id = b.book_id
GROUP BY p.city;
```

---

## 8. Normalization vs Denormalization

### Kab kya use karein?

| Scenario | Normalized (3NF) | Denormalized |
|----------|------------------|--------------|
| **Transaction System (OLTP)** | ✅ Best | ❌ Avoid |
| **Reporting/Analytics (OLAP)** | ❌ Slow | ✅ Best |
| **Frequent Writes/Updates** | ✅ Best | ❌ Avoid |
| **Frequent Reads/Queries** | ⚠️ Can be slow | ✅ Fast |
| **Storage Space** | ✅ Less | ❌ More |
| **Data Consistency** | ✅ High | ❌ Low |

### Denormalization Example (For Reports)

```sql
-- Fast reporting ke liye ek summary table
CREATE TABLE order_summary (
    summary_id SERIAL PRIMARY KEY,
    order_id INT,
    customer_name TEXT,
    customer_city TEXT,
    book_title TEXT,
    quantity INT,
    total_amount INT,
    order_date DATE
);

-- Data yaha pehle se calculate karke rakh do
INSERT INTO order_summary (order_id, customer_name, customer_city, book_title, quantity, total_amount, order_date)
SELECT 
    o.order_id,
    c.name,
    p.city,
    b.title,
    oi.quantity,
    oi.quantity * b.price,
    o.order_date
FROM orders o
JOIN customers c ON o.customer_id = c.customer_id
JOIN pincodes p ON c.pincode = p.pincode
JOIN order_items oi ON o.order_id = oi.order_id
JOIN books b ON oi.book_id = b.book_id;

-- Ab query super fast hogi
SELECT * FROM order_summary WHERE customer_city = 'Delhi';
```

---

## 9. Advanced Normal Forms

### Boyce-Codd Normal Form (BCNF)

3NF se bhi strict. Rule: **Har determinant (arrow ke left side wala) ek candidate key hona chahiye.**

**Example Problem:**
```sql
-- Table: student_subject_professor
-- Rules:
-- 1. Student + Subject → Professor (student ek subject mein ek professor se padhta hai)
-- 2. Professor → Subject (ek professor sirf ek subject padhata hai)

CREATE TABLE bad_bcnf (
    student TEXT,
    subject TEXT,
    professor TEXT,
    PRIMARY KEY (student, subject)
);

-- Data:
-- ('Rahul', 'Maths', 'Prof. Sharma')
-- ('Rahul', 'Science', 'Prof. Verma') 
-- ('Priya', 'Maths', 'Prof. Sharma')
-- ('Priya', 'Science', 'Prof. Verma')
```
Yahan `professor → subject` ek dependency hai, lekin professor key nahi hai. BCNF violate ho raha hai.

**Solution:**
```sql
-- Do tables mein tod do
CREATE TABLE student_professor (
    student TEXT,
    professor TEXT,
    PRIMARY KEY (student, professor)
);

CREATE TABLE professor_subject (
    professor TEXT PRIMARY KEY,
    subject TEXT
);
```

### Fourth Normal Form (4NF)

Multiple independent facts ko alag tables mein rakhna.

**Example Problem:**
```sql
-- Ek student ke multiple skills aur multiple languages
-- Isme bahut zyada redundancy aa jayegi
CREATE TABLE bad_4nf (
    student TEXT,
    skill TEXT,
    language TEXT,
    PRIMARY KEY (student, skill, language)
);
```

**Solution:**
```sql
-- Do alag tables
CREATE TABLE student_skills (
    student TEXT,
    skill TEXT,
    PRIMARY KEY (student, skill)
);

CREATE TABLE student_languages (
    student TEXT,
    language TEXT,
    PRIMARY KEY (student, language)
);
```

---

## 10. Best Practices (Production Level)

### 1️⃣ Always Start with 3NF
```sql
-- Har table ek entity represent kare
CREATE TABLE entity_name (
    id SERIAL PRIMARY KEY,  -- Surrogate key
    attribute1 TEXT NOT NULL,
    attribute2 INT,
    created_at TIMESTAMP DEFAULT NOW()
);
```

### 2️⃣ Naming Conventions
```sql
-- Tables: plural (customers, orders)
-- Columns: singular (customer_name, order_date)
-- Primary Key: tablename_id (customer_id)
-- Foreign Key: same as referenced column

CREATE TABLE customers (
    customer_id SERIAL PRIMARY KEY,  -- ✅ Good
    customer_name TEXT
);

CREATE TABLE orders (
    order_id SERIAL PRIMARY KEY,
    customer_id INT REFERENCES customers(customer_id)  -- ✅ Consistent
);
```

### 3️⃣ Always Use Foreign Keys
```sql
-- PostgreSQL automatically ensures data consistency
CREATE TABLE orders (
    order_id SERIAL PRIMARY KEY,
    customer_id INT NOT NULL,
    CONSTRAINT fk_customer 
        FOREIGN KEY (customer_id) 
        REFERENCES customers(customer_id)
        ON DELETE RESTRICT  -- Don't delete customers with orders
        ON UPDATE CASCADE   -- Update customer_id everywhere if it changes
);
```

### 4️⃣ Index Foreign Keys
```sql
-- Performance ke liye foreign keys par index banao
CREATE INDEX idx_orders_customer_id ON orders(customer_id);
CREATE INDEX idx_order_items_order_id ON order_items(order_id);
CREATE INDEX idx_order_items_book_id ON order_items(book_id);
```

### 5️⃣ Document Everything
```sql
-- PostgreSQL me comments add karo
COMMENT ON TABLE customers IS 'Stores all customer information';
COMMENT ON COLUMN customers.phone IS 'Mobile number, unique per customer';
COMMENT ON COLUMN customers.pincode IS 'References pincodes table for city/state';
```

---

## 🎯 Quick Reference Card

| Normal Form | Rule | Check |
|-------------|------|-------|
| **1NF** | Atomic values | Kya har cell mein ek hi value hai? |
| **2NF** | No partial dependency | Kya non-key columns poore key par depend karte hain? |
| **3NF** | No transitive dependency | Kya non-key columns sirf key par depend karte hain? |
| **BCNF** | Every determinant is a key | Kya har arrow ke left side wala key hai? |
| **4NF** | No multi-valued dependency | Kya independent facts alag tables mein hain? |

### Golden Rule
> **"Data ko wahi rakhho jahan uska maalik ho. Baaki tables sirf ID se refer karein."**

- Customer ka data → `customers` table
- Book ka data → `books` table
- Order ka data → `orders` table
- Order items → linking table sirf IDs ke saath

---

## 🚀 Final Production Schema (Copy-Paste Ready)

```sql
-- =============================================
-- PRODUCTION-READY E-COMMERCE SCHEMA (3NF)
-- =============================================

-- 1. Lookup tables (pincodes, categories, etc)
CREATE TABLE pincodes (
    pincode INT PRIMARY KEY,
    city TEXT NOT NULL,
    state TEXT NOT NULL,
    created_at TIMESTAMP DEFAULT NOW()
);

-- 2. Core entity tables
CREATE TABLE customers (
    customer_id SERIAL PRIMARY KEY,
    name TEXT NOT NULL,
    email TEXT UNIQUE NOT NULL,
    phone TEXT UNIQUE,
    pincode INT REFERENCES pincodes(pincode),
    created_at TIMESTAMP DEFAULT NOW()
);

CREATE TABLE books (
    book_id SERIAL PRIMARY KEY,
    title TEXT NOT NULL,
    author TEXT NOT NULL,
    price INT NOT NULL CHECK (price > 0),
    stock_quantity INT DEFAULT 0,
    created_at TIMESTAMP DEFAULT NOW()
);

CREATE TABLE orders (
    order_id SERIAL PRIMARY KEY,
    customer_id INT NOT NULL REFERENCES customers(customer_id),
    order_date TIMESTAMP DEFAULT NOW(),
    status TEXT DEFAULT 'pending' CHECK (status IN ('pending', 'paid', 'shipped', 'delivered'))
);

-- 3. Transaction/Linking tables
CREATE TABLE order_items (
    order_id INT REFERENCES orders(order_id) ON DELETE CASCADE,
    book_id INT REFERENCES books(book_id),
    quantity INT NOT NULL CHECK (quantity > 0),
    price_at_time INT NOT NULL, -- Snapshot of price at order time
    PRIMARY KEY (order_id, book_id)
);

-- 4. Indexes for performance
CREATE INDEX idx_customers_email ON customers(email);
CREATE INDEX idx_orders_customer_id ON orders(customer_id);
CREATE INDEX idx_orders_status ON orders(status);
CREATE INDEX idx_order_items_book_id ON order_items(book_id);

-- 5. Comments
COMMENT ON TABLE customers IS 'Main customer directory';
COMMENT ON COLUMN order_items.price_at_time IS 'Price when order was placed (historical record)';
```

---

## 📝 Interview Questions Practice

**Q: 3NF kya hai? Example do.**
A: 3NF means no transitive dependency. For example, agar table mein pincode hai to city alag lookup table mein honi chahiye. Pincode se city determine hoti hai, lekin city koi key nahi hai.

**Q: Denormalization kab karte ho?**
A: Jab performance issue ho aur read queries slow ho rahi hon. Reporting tables mein data pehle se calculate karke rakh dete hain.

**Q: Composite primary key vs surrogate key?**
A: Surrogate key (SERIAL) better hai. Natural keys change ho sakti hain. Linking tables mein composite key use karo.

---

## 🏁 Conclusion

Normalization sirf ek **systematic way** hai ye sochne ka:
1. **1NF:** Ek cell mein ek value
2. **2NF:** Book ki details alag table mein (partial dependency hatayo)
3. **3NF:** Customer ki details alag table mein (transitive dependency hatayo)

**Yaad rakhne ka simple formula:**
> **"Jo baar-baar likh rahe ho, usko alag table bana do."**

Happy Designing! 🚀