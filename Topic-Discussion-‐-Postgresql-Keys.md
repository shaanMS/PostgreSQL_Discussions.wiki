# 🔑 Database Keys - Natural vs Surrogate aur PostgreSQL Mein Saari Keys

> **"Har key ki apni kahani, par goal same - data ki pehchaan!"** 🎯

---

## 🎭 Keys Kya Hoti Hain?

```mermaid
mindmap
  root((Database Keys))
    (Primary Key)
      [Unique identifier<br/>NOT NULL<br/>Ek table mein ek hi]
    
    (Foreign Key)
      [Doosri table ka reference<br/>Relationships banata hai]
    
    (Unique Key)
      [Unique values<br/>NULL allowed<br/>Multiple ho sakte]
    
    (Composite Key)
      [Multiple columns milke<br/>Unique banate hain]
    
    (Natural Key)
      [Real world se aaya<br/>Aadhar, PAN, Email]
    
    (Surrogate Key)
      [System generated<br/>ID, UUID, Serial]
```

---

## 🌿 Natural Key - Duniya Wali Pehchaan

### Kya Hai Natural Key?
**Real world data se aaya unique identifier** jo naturally exist karta hai.

### Example - Aadhar Card
```mermaid
graph LR
    subgraph "Real World"
        A[Rahul] --> B[Aadhar: 1234-5678-9012]
    end
    
    subgraph "Database Table"
        C[aadhar_number: 1234-5678-9012]
        D[name: Rahul]
        C --> D
    end
    
    style B fill:#99ccff
    style C fill:#99ccff
```

### SQL Implementation
```sql
CREATE TABLE citizens (
    aadhar_number CHAR(12) PRIMARY KEY,  -- Natural Key
    name TEXT NOT NULL,
    phone TEXT,
    address TEXT
);

INSERT INTO citizens VALUES 
    ('123456789012', 'Rahul', '9999999999', 'Mumbai'),
    ('234567890123', 'Priya', '8888888888', 'Delhi');
```

---

## ⚠️ Natural Key Ki Problems

```mermaid
graph TD
    subgraph "Natural Key Issues"
        A[Natural Key] --> B[1. Change ho sakta hai]
        A --> C[2. Large size]
        A --> D[3. Privacy issue]
        A --> E[4. Performance slow]
    end
    
    B --> B1[❌ Email change:<br/>old@gmail → new@gmail]
    C --> C1[📏 Aadhar: 12 digits<br/>PAN: 10 chars<br/>Index mein slow]
    D --> D1[🔒 Aadhar number<br/>expose karna risky]
    E --> E1[🐢 String comparison<br/>Integer se slow]
    
    style A fill:#ff9999
    style B fill:#ffcc99
    style C fill:#ffcc99
    style D fill:#ffcc99
    style E fill:#ffcc99
```

---

## 🤖 Surrogate Key - System Ki Den

### Kya Hai Surrogate Key?
**Artificial key jo system generate karta hai** - koi real meaning nahi, sirf identification ke liye.

### Example - Auto-generated ID
```mermaid
graph LR
    subgraph "System Generated"
        A[PostgreSQL] --> B[user_id = 1]
        A --> C[user_id = 2]
        A --> D[user_id = 3]
    end
    
    subgraph "Users"
        B --> E[Rahul: rahul@mail.com]
        C --> F[Priya: priya@mail.com]
        D --> G[Aman: aman@mail.com]
    end
    
    style B fill:#99cc99
    style C fill:#99cc99
    style D fill:#99cc99
```

### SQL Implementation
```sql
CREATE TABLE users (
    user_id SERIAL PRIMARY KEY,  -- Surrogate Key
    email TEXT UNIQUE,            -- Natural Key (alternate)
    name TEXT,
    created_at TIMESTAMP DEFAULT NOW()
);

INSERT INTO users (email, name) VALUES 
    ('rahul@mail.com', 'Rahul'),
    ('priya@mail.com', 'Priya');

-- PostgreSQL automatically generates user_id: 1, 2, 3...
```

---

## 🎯 Surrogate Key Ke Fayde

```mermaid
graph LR
    subgraph "Benefits"
        A[Surrogate Key] --> B[🎯 Small size<br/>Integer/BigInt]
        A --> C[🔒 No privacy<br/>Sirf ID number]
        A --> D[⚡ Fast performance<br/>Integer comparison]
        A --> E[🔄 Never changes<br/>Stable forever]
    end
    
    style A fill:#99cc99
    style B fill:#99cc99
    style C fill:#99cc99
    style D fill:#99cc99
    style E fill:#99cc99
```

---

## 🏪 Real World Example - Amazon/Filpkart

```mermaid
graph TD
    subgraph "Amazon Database"
        P[Products] --> PID[product_id: 1001<br/>Surrogate Key]
        P --> PNAME[name: iPhone 15<br/>Natural Key? No - Duplicate possible!]
        
        U[Users] --> UID[user_id: 5001<br/>Surrogate Key]
        U --> UEMAIL[email: raj@mail.com<br/>Natural Key - Unique]
        
        O[Orders] --> OID[order_id: ORD-789<br/>Surrogate Key]
        O --> OUSER[user_id: 5001<br/>Foreign Key]
        O --> OPROD[product_id: 1001<br/>Foreign Key]
    end
    
    style PID fill:#99cc99
    style UID fill:#99cc99
    style OID fill:#99cc99
    style UEMAIL fill:#99ccff
```

---

## 📊 Natural vs Surrogate - Comparison

```mermaid
quadrantChart
    title Natural Key vs Surrogate Key
    x-axis Low Risk --> High Risk
    y-axis Low Performance --> High Performance
    quadrant-1 "Sweet Spot 💫"
    quadrant-2 "Consider Carefully 🤔"
    quadrant-3 "Simple Cases ✅"
    quadrant-4 "Avoid If Possible ⚠️"
    "Natural Key (Aadhar)": [0.8, 0.3]
    "Natural Key (Email)": [0.6, 0.5]
    "Surrogate Key (SERIAL)": [0.1, 0.9]
    "Surrogate Key (UUID)": [0.3, 0.7]
    "Composite Natural Key": [0.9, 0.2]
```

### Detailed Comparison Table

| Feature | Natural Key | Surrogate Key |
|---------|------------|---------------|
| **Source** | Real world data | System generated |
| **Example** | Aadhar, PAN, Email | ID, UUID, Serial |
| **Size** | Large (10-20 chars) | Small (4-8 bytes) |
| **Change Risk** | High - can change | Low - never changes |
| **Privacy** | Exposes real data | Just a number |
| **Performance** | Slower (string compare) | Faster (int compare) |
| **Readability** | Human readable | Meaningless |
| **Index Size** | Large | Small |
| **Use Case** | Lookup tables | Transaction tables |

---

## 🎭 PostgreSQL Mein Sabhi Keys

### 1️⃣ Primary Key
```sql
CREATE TABLE products (
    product_id SERIAL PRIMARY KEY,  -- Surrogate PK
    sku TEXT UNIQUE,                 -- Natural Key
    name TEXT NOT NULL
);
```

### 2️⃣ Foreign Key
```sql
CREATE TABLE orders (
    order_id SERIAL PRIMARY KEY,
    product_id INT REFERENCES products(product_id),  -- FK
    user_id INT REFERENCES users(user_id),           -- FK
    quantity INT
);
```

### 3️⃣ Unique Key
```sql
CREATE TABLE employees (
    emp_id SERIAL PRIMARY KEY,
    pan_number TEXT UNIQUE,        -- Natural Key with UNIQUE
    aadhar_number TEXT UNIQUE,      -- Another Natural Key
    email TEXT UNIQUE               -- Third Natural Key
);
```

### 4️⃣ Composite Key
```sql
CREATE TABLE order_items (
    order_id INT,
    product_id INT,
    quantity INT,
    PRIMARY KEY (order_id, product_id)  -- Composite PK
);
```

### 5️⃣ Candidate Key
```mermaid
graph TD
    subgraph "Candidate Keys - PK banne ke contenders"
        A[Employee Table] --> B[emp_id - Surrogate]
        A --> C[pan_number - Natural]
        A --> D[aadhar_number - Natural]
        A --> E[email - Natural]
    end
    
    B --> F[🎯 Chosen as Primary Key]
    C --> G[Alternate Keys - Unique constraints]
    D --> G
    E --> G
    
    style B fill:#99cc99
    style C fill:#99ccff
    style D fill:#99ccff
    style E fill:#99ccff
```

### 6️⃣ Alternate Key
Candidate keys jo primary key nahi bane, woh alternate keys hain.

### 7️⃣ Super Key
```sql
-- Super Key = Any combination that uniquely identifies a row
-- {emp_id}, {pan_number}, {aadhar_number}, {email}
-- {emp_id, name}, {pan_number, address} - sab super keys hain!
```

---

## 💡 Real Life Example - Complete E-commerce Schema

```mermaid
erDiagram
    USERS ||--o{ ORDERS : places
    PRODUCTS ||--o{ ORDER_ITEMS : includes
    ORDERS ||--o{ ORDER_ITEMS : contains
    
    USERS {
        int user_id PK "Surrogate - SERIAL"
        string email UK "Natural"
        string phone UK "Natural"
        string name
    }
    
    PRODUCTS {
        int product_id PK "Surrogate"
        string sku UK "Natural - Unique"
        string name
        decimal price
    }
    
    ORDERS {
        int order_id PK "Surrogate"
        int user_id FK
        timestamp order_date
        string status
    }
    
    ORDER_ITEMS {
        int order_id FK "Part of Composite PK"
        int product_id FK "Part of Composite PK"
        int quantity
        decimal price_at_time
    }
```

### SQL Implementation
```sql
-- Users table - Surrogate PK + Natural UK
CREATE TABLE users (
    user_id SERIAL PRIMARY KEY,
    email TEXT UNIQUE NOT NULL,        -- Natural Key
    phone TEXT UNIQUE,                  -- Natural Key
    name TEXT NOT NULL,
    created_at TIMESTAMP DEFAULT NOW()
);

-- Products table - Surrogate PK + Natural UK (SKU)
CREATE TABLE products (
    product_id SERIAL PRIMARY KEY,
    sku TEXT UNIQUE NOT NULL,           -- Natural Key (Stock Keeping Unit)
    name TEXT NOT NULL,
    description TEXT,
    price DECIMAL(10,2)
);

-- Orders table - Surrogate PK
CREATE TABLE orders (
    order_id SERIAL PRIMARY KEY,
    user_id INT REFERENCES users(user_id),
    order_date TIMESTAMP DEFAULT NOW(),
    status TEXT DEFAULT 'pending'
);

-- Order items - Composite PK (Natural combination)
CREATE TABLE order_items (
    order_id INT REFERENCES orders(order_id),
    product_id INT REFERENCES products(product_id),
    quantity INT NOT NULL,
    price_at_time DECIMAL(10,2),
    PRIMARY KEY (order_id, product_id)  -- Composite PK
);
```

---

## 🎯 Key Selection Guidelines

```mermaid
graph TD
    Start[Choose Key Type] --> Question{Natural Key Available?}
    
    Question -->|Yes| Check{Stable?<br/>Small?<br/>Private?}
    Check -->|Yes All| Use[✅ Use as PK]
    Check -->|No| Surrogate[🤖 Use Surrogate Key]
    
    Question -->|No| Surrogate
    
    Surrogate --> Options[Choose Type]
    Options --> Serial[🔢 SERIAL - Simple]
    Options --> BigSerial[📊 BIGSERIAL - Large data]
    Options --> UUID[🔑 UUID - Distributed systems]
    
    style Use fill:#99cc99
    style Surrogate fill:#99cc99
    style Serial fill:#99ccff
    style BigSerial fill:#99ccff
    style UUID fill:#99ccff
```

---

## 🏆 Best Practices

```mermaid
mindmap
  root((Key Selection Tips))
    (Do Use Surrogate For)
      [Primary Key always]
      [Transaction tables]
      [Large tables]
      [Distributed systems]
    
    (Do Use Natural For)
      [Lookup tables]
      [Country codes]
      [PIN codes]
      [Unique business keys<br/>with UNIQUE constraint]
    
    (Avoid)
      [Mutable natural keys as PK]
      [Very long strings as PK]
      [Personal data as PK]
```

---

## 💻 PostgreSQL Key Types - Code Examples

```sql
-- 1. SERIAL - Auto-incrementing integer
CREATE TABLE table1 (
    id SERIAL PRIMARY KEY,        -- 1, 2, 3, 4...
    name TEXT
);

-- 2. BIGSERIAL - For large data
CREATE TABLE table2 (
    id BIGSERIAL PRIMARY KEY,      -- 1 to 9 quintillion
    data TEXT
);

-- 3. UUID - Universally Unique Identifier
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";

CREATE TABLE table3 (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),  -- Random UUID
    name TEXT
);

-- 4. Composite Key
CREATE TABLE table4 (
    student_id INT,
    course_id INT,
    grade TEXT,
    PRIMARY KEY (student_id, course_id)
);

-- 5. Natural Key as PK (only if stable!)
CREATE TABLE countries (
    country_code CHAR(2) PRIMARY KEY,  -- 'IN', 'US', 'UK'
    country_name TEXT
);

-- 6. Multiple Unique Keys
CREATE TABLE table5 (
    id SERIAL PRIMARY KEY,
    email TEXT UNIQUE,                  -- Unique constraint
    pan_number TEXT UNIQUE,              -- Another unique
    aadhar_number TEXT UNIQUE,           -- Third unique
    CONSTRAINT valid_email CHECK (email ~* '^[A-Za-z0-9._%-]+@[A-Za-z0-9.-]+[.][A-Za-z]+$')
);
```

---

## 📊 Performance Comparison

```sql
-- Natural Key (Slow) - String comparison
CREATE TABLE orders_natural (
    order_uuid VARCHAR(36) PRIMARY KEY,  -- 'abc123...' - 36 chars
    data TEXT
);

-- Surrogate Key (Fast) - Integer comparison
CREATE TABLE orders_surrogate (
    order_id BIGSERIAL PRIMARY KEY,       -- 8 bytes
    order_uuid VARCHAR(36) UNIQUE,         -- Natural as alternate
    data TEXT
);

-- Index size comparison
SELECT pg_size_pretty(pg_relation_size('orders_natural_pkey')) as natural_index,
       pg_size_pretty(pg_relation_size('orders_surrogate_pkey')) as surrogate_index;

-- Result: Surrogate index will be much smaller!
```

---

## 🎮 Real Decision Making

```mermaid
graph LR
    subgraph "When to Use What"
        A[Transaction Table<br/>Orders, Logs] --> Surrogate[🤖 Surrogate Key]
        B[Lookup Table<br/>Country, Status] --> Natural[🌿 Natural Key]
        C[Junction Table<br/>Order_Items] --> Composite[🔗 Composite Key]
        D[User Table] --> Hybrid[🔄 Surrogate PK +<br/>Natural Unique]
    end
    
    style Surrogate fill:#99cc99
    style Natural fill:#99ccff
    style Composite fill:#99cc99
    style Hybrid fill:#99ccff
```

---

## 🏁 Conclusion

```mermaid
timeline
    title Key Takeaways
    section Natural Key
        Real world data
        : Aadhar, PAN, Email
        : Use with UNIQUE
        : Avoid as PK if possible
    section Surrogate Key
        System generated
        : SERIAL, BIGSERIAL, UUID
        : Best for Primary Key
        : Fast & stable
    section Rule of Thumb
        PK = Surrogate
        : Business keys = UNIQUE
        : Relationships = FK
        : Combinations = Composite
```

> **गोल्डन रूल:** Primary Key हमेशा Surrogate rakho, Natural Keys ko UNIQUE constraints se enforce karo! 🏆

---

## 🔜 Next Up: Indexing aur Performance Optimization

अब keys समझ आ गईं, अगला step है **Indexing** - kaise fast karein queries ko! 🚀

---

*क्या आपको Indexing के बारे में detail में जानना है?* 😊