Bahut badhiya! Ab hum **Functional Dependency (FD)** - jo database normalization ki foundation hai - ko ek attractive aur easy-to-understand Markdown document mein convert karte hain.

---

# 🔗 Functional Dependency (FD) - Database Relationships की ABC

> **"Agar X ki value se Y ki value uniquely identify ho, to X → Y"** 🎯

---

## 📚 Functional Dependency क्या है?

```mermaid
mindmap
  root((Functional Dependency))
    Definition
      [Ek column ki value se<br/>doosre column ki value<br/>uniquely determine हो]
    
    Notation
      [X → Y<br/>X determines Y]
    
    Example
      [Aadhar Card → Name<br/>Aadhar pata hai →<br/>Name pata chal jayega]
    
    Importance
      [Normalization ka base<br/>Database design guide<br/>Remove redundancy]
```

---

## 🎯 Simple Example - Student Table

### Table Structure
```sql
CREATE TABLE students (
    student_id INT PRIMARY KEY,
    student_name TEXT,
    email TEXT
);
```

### Data Visualization
```mermaid
---
title: 📊 Students Table
---
block-beta
  columns 3
  student_id student_name email
  
  block:row1:3
    id1["1"] name1["Rahul"] email1["rahul@mail.com"]
  end
  
  block:row2:3
    id2["2"] name2["Aman"] email2["aman@mail.com"]
  end
  
  style id1 fill:#99ccff,stroke:#0066cc
  style id2 fill:#99ccff,stroke:#0066cc
```

### Functional Dependencies
```mermaid
graph LR
    subgraph "Functional Dependencies"
        A[student_id] --> B[student_name]
        A --> C[email]
    end
    
    style A fill:#99ccff,stroke:#0066cc
    style B fill:#99cc99
    style C fill:#99cc99
```

**📝 Meaning:** 
- `student_id → student_name` (ID pata hai to naam pata chal jayega)
- `student_id → email` (ID pata hai to email pata chal jayega)

---

## 🔍 Real Life Analogy

```mermaid
graph TD
    subgraph "Aadhar Card System"
        A[Aadhar Number] --> B[Name]
        A --> C[Address]
        A --> D[Date of Birth]
        A --> E[Photo]
    end
    
    style A fill:#99ccff,stroke:#0066cc
    style B fill:#99cc99
    style C fill:#99cc99
    style D fill:#99cc99
    style E fill:#99cc99
    
    note[🎯 Aadhar Number → {Name, Address, DOB, Photo}<br/>Ek number se sab kuch determine!]
```

---

## 🔢 Types of Functional Dependencies

### 1️⃣ Trivial FD
```mermaid
graph LR
    subgraph "Trivial - Always True"
        T1[A, B → A] --> Check1["✅ Right side left side ka subset"]
        T2[A, B → B] --> Check1
        T3[A → A] --> Check1
    end
    
    style T1 fill:#99cc99
    style T2 fill:#99cc99
    style T3 fill:#99cc99
```

**Example:** `(student_id, name) → student_id` (हमेशा सच)

### 2️⃣ Non-Trivial FD
```mermaid
graph LR
    subgraph "Non-Trivial - Important Ones!"
        N1[student_id → name] --> Check2["❌ Right side left side ka subset nahi"]
        N2[student_id → email] --> Check2
        N3[order_id, product_id → quantity] --> Check2
    end
    
    style N1 fill:#99ccff
    style N2 fill:#99ccff
    style N3 fill:#99ccff
```

**Example:** `student_id → name` (ये असली dependency है!)

---

## 🎮 Composite Functional Dependency

### Example: Order Items Table

```sql
CREATE TABLE order_items (
    order_id INT,
    product_id INT,
    quantity INT,
    PRIMARY KEY (order_id, product_id)
);
```

### Data Visualization
```mermaid
---
title: 📦 Order Items - Composite Key
---
block-beta
  columns 3
  order_id product_id quantity
  
  block:row1:3
    o1["101"] p1["P1"] q1["2"]
  end
  
  block:row2:3
    o2["101"] p2["P2"] q2["3"]
  end
  
  block:row3:3
    o3["102"] p3["P1"] q3["1"]
  end
  
  style o1 fill:#99ccff
  style o2 fill:#99ccff
  style o3 fill:#99ccff
  style p1 fill:#99ccff
  style p2 fill:#99ccff
  style p3 fill:#99ccff
```

### Functional Dependency
```mermaid
graph LR
    subgraph "Composite FD"
        A[order_id] + B[product_id] --> C[quantity]
    end
    
    style A fill:#99ccff
    style B fill:#99ccff
    style C fill:#99cc99
```

**📝 Meaning:**
- `(order_id, product_id) → quantity`
- Dono milke quantity determine karte hain
- सिर्फ order_id से quantity नहीं पता चल सकती
- सिर्फ product_id से भी quantity नहीं पता चल सकती

---

## 🔄 Transitive Dependency - The Sneaky One!

### Example: Employee Department Table

```sql
CREATE TABLE employees_bad (
    emp_id INT PRIMARY KEY,
    dept_id INT,
    dept_name TEXT
);
```

### Data Visualization
```mermaid
---
title: 👥 Employee Table with Transitive Dependency
---
block-beta
  columns 3
  emp_id dept_id dept_name
  
  block:row1:3
    e1["101"] d1["D1"] dn1["IT"]
  end
  
  block:row2:3
    e2["102"] d2["D1"] dn2["IT"]
  end
  
  block:row3:3
    e3["103"] d3["D2"] dn3["HR"]
  end
  
  style dept_name fill:#ff9999,stroke:#ff0000
```

### Dependency Chain
```mermaid
graph LR
    subgraph "Transitive Dependency Chain"
        A[emp_id] -->|determines| B[dept_id]
        B -->|determines| C[dept_name]
        
        D[❌ Therefore: emp_id → dept_name<br/>Indirectly!]
    end
    
    style A fill:#99ccff
    style B fill:#99cc99
    style C fill:#ff9999
```

### Dependencies Explained
```mermaid
graph TD
    subgraph "Dependencies"
        FD1["emp_id → dept_id<br/>✅ Direct FD"]
        FD2["dept_id → dept_name<br/>✅ Direct FD"]
        FD3["emp_id → dept_name<br/>❌ Transitive FD"]
    end
    
    style FD1 fill:#99cc99
    style FD2 fill:#99cc99
    style FD3 fill:#ff9999
```

---

## 🎯 Why FD Matters - Normalization Connection

```mermaid
graph TD
    subgraph "FD to Normal Forms"
        FD[Functional Dependencies<br/>Identify karo] --> NF1[1NF: Atomic values]
        FD --> NF2[2NF: Remove Partial Dependency]
        FD --> NF3[3NF: Remove Transitive Dependency]
        FD --> BCNF[BCNF: Every determinant is candidate key]
    end
    
    style FD fill:#99ccff
    style NF1 fill:#99cc99
    style NF2 fill:#99cc99
    style NF3 fill:#99cc99
    style BCNF fill:#99cc99
```

---

## 💻 PostgreSQL Queries - Finding FDs

### Check if FD holds
```sql
-- Check if student_id → email holds
SELECT student_id, COUNT(DISTINCT email) as email_count
FROM students
GROUP BY student_id
HAVING COUNT(DISTINCT email) > 1;
-- Agar koi row aaye to FD violate ho rahi hai!

-- Check composite FD: (order_id, product_id) → quantity
SELECT order_id, product_id, COUNT(DISTINCT quantity) as qty_count
FROM order_items
GROUP BY order_id, product_id
HAVING COUNT(DISTINCT quantity) > 1;
-- Agar koi row aaye to same combination ke different quantities!
```

### Armstrong's Axioms - FD Rules
```sql
-- Reflexivity: Agar Y subset of X, to X → Y
-- Example: (id, name) → id (Always true)

-- Augmentation: Agar X → Y, to XZ → YZ
-- Example: id → name implies (id, dept) → (name, dept)

-- Transitivity: Agar X → Y and Y → Z, to X → Z
-- Example: emp_id → dept_id and dept_id → dept_name implies emp_id → dept_name
```

---

## 🎮 Real World Examples

```mermaid
quadrantChart
    title Real World Functional Dependencies
    x-axis Simple --> Complex
    y-axis Low Impact --> High Impact
    quadrant-1 "Critical ⚠️"
    quadrant-2 "Common 💡"
    quadrant-3 "Basic ✅"
    quadrant-4 "Complex 🏗️"
    "Aadhar → Name": [0.2, 0.9]
    "PAN → Tax Info": [0.3, 0.8]
    "Order + Product → Quantity": [0.6, 0.7]
    "Zip Code → City, State": [0.4, 0.6]
    "Course + Semester → Room": [0.7, 0.5]
```

---

## 📝 Common FD Examples in Daily Life

| Scenario | Functional Dependency | Type |
|----------|----------------------|------|
| 🆔 Aadhar Card | Aadhar_No → Name, DOB, Address | Simple |
| 📦 Amazon Order | Order_ID → Customer, Date, Total | Simple |
| 🏦 Bank Account | Account_No → Balance, Branch | Simple |
| 🎓 University | Roll_No → Name, Course, Year | Simple |
| 🛒 Shopping Cart | (Order_ID, Product_ID) → Quantity | Composite |
| 🏢 Company | Employee_ID → Dept_ID, Dept_Name → Manager | Transitive |

---

## 🏆 Key Takeaway

```mermaid
timeline
    title Functional Dependency Summary
    section Definition
        X → Y means
        : X uniquely determines Y
    section Types
        Trivial: X,Y → X
        : Non-Trivial: ID → Name
        Composite: (A,B) → C
        Transitive: A → C via B
    section Importance
        Normalization ka base
        : Database design guide
        : Remove redundancy
    section Remember
        Identify FDs first
        : Then normalize
        : Better database design
```

> **मंत्र याद रखें:** "Functional Dependency समझ लिया, तो Normalization आधा समझ लिया!" 🎯

---

## 🔜 Next Up: Normal Forms in Detail

अब FD समझ आ गई, तो अगला step है:
- **1NF** - Atomic values
- **2NF** - Remove partial dependencies
- **3NF** - Remove transitive dependencies
- **BCNF** - Every determinant is candidate key

---

## 📚 Quick Reference Card

```mermaid
graph LR
    subgraph "FD Cheat Sheet"
        A[Notation: X → Y] --> B[Types]
        B --> C[Trivial: Right ⊆ Left]
        B --> D[Non-Trivial: Right ⊈ Left]
        B --> E[Composite: Multiple on Left]
        B --> F[Transitive: Indirect chain]
    end
    
    style A fill:#99ccff,stroke:#0066cc
```

---
