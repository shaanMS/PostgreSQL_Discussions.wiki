# Multi-Tenant Architecture - Complete Guide 🏢

## 📋 Table of Contents
1. [What is a Tenant?](#1-what-is-a-tenant)
2. [Multi-Tenant Architecture](#2-multi-tenant-architecture)
3. [Real World Example](#3-real-world-example)
4. [Implementation Approaches](#4-implementation-approaches-in-postgresql)
5. [Production Level Design](#5-production-level-design-postgresql-advanced)
6. [Company Comparison](#6-real-company-comparison)
7. [Interview Questions](#7-interview-questions)

---

## 1️⃣ What is a Tenant?

**Tenant** = A distinct customer/organization using your system.

### Visual Representation

```mermaid
graph TD
    A[SaaS Application] --> B[Tenant 1: Sharma Furniture]
    A --> C[Tenant 2: Gupta Electronics]
    A --> D[Tenant 3: Verma Traders]
    
    B --> B1[Their Users]
    B --> B2[Their Data]
    
    C --> C1[Their Users]
    C --> C2[Their Data]
    
    D --> D1[Their Users]
    D --> D2[Their Data]
    
    style B fill:#f9f,stroke:#333
    style C fill:#bbf,stroke:#333
    style D fill:#bfb,stroke:#333
```

---

## 2️⃣ Multi-Tenant Architecture

**Definition**: Single application instance serving multiple tenants with **data isolation**.

### High Level Architecture

```mermaid
graph TB
    subgraph "Clients"
        T1[Tenant 1 Users]
        T2[Tenant 2 Users]
        T3[Tenant 3 Users]
    end
    
    subgraph "Application Layer"
        LB[Load Balancer]
        APP[Application Instance]
        MID[Tenant Middleware]
    end
    
    subgraph "Data Layer"
        DB[(Database)]
        subgraph "Isolation Logic"
            RLS[Row Level Security]
            SCHEMA[Schema Manager]
        end
    end
    
    T1 & T2 & T3 --> LB
    LB --> APP
    APP --> MID
    MID --> DB
    DB --> RLS
    DB --> SCHEMA
    
    style APP fill:#f96,stroke:#333
    style MID fill:#ff9,stroke:#333
    style DB fill:#9cf,stroke:#333
```

---

## 3️⃣ Real World Example

### Google Docs Multi-Tenant Scenario

```mermaid
graph LR
    subgraph "Google Docs Service"
        APP[Single Application Instance]
    end
    
    subgraph "Tenant A: TCS"
        A1[Document 1]
        A2[Document 2]
    end
    
    subgraph "Tenant B: Infosys"
        B1[Document 1]
        B2[Document 2]
    end
    
    subgraph "Tenant C: Wipro"
        C1[Document 1]
        C2[Document 2]
    end
    
    APP --> A1 & A2
    APP --> B1 & B2
    APP --> C1 & C2
    
    style APP fill:#f96,stroke:#333,stroke-width:2px
    style A1 fill:#f9f
    style B1 fill:#bbf
    style C1 fill:#bfb
```

---

## 4️⃣ Implementation Approaches in PostgreSQL

### Approach 1: Shared Table (Most Common)

```mermaid
erDiagram
    USERS {
        int id PK
        int tenant_id FK
        string name
        string email
        timestamp created_at
    }
    
    ORDERS {
        int id PK
        int tenant_id FK
        int user_id FK
        decimal amount
        timestamp order_date
    }
    
    TENANTS {
        int id PK
        string name
        string plan
    }
    
    TENANTS ||--o{ USERS : has
    TENANTS ||--o{ ORDERS : has
    USERS ||--o{ ORDERS : places
```

#### Database Schema
```sql
-- Shared table approach
CREATE TABLE tenants (
    id SERIAL PRIMARY KEY,
    name VARCHAR(255),
    plan VARCHAR(50)
);

CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    tenant_id INTEGER REFERENCES tenants(id),
    name VARCHAR(255),
    email VARCHAR(255)
);

CREATE INDEX idx_users_tenant ON users(tenant_id);

-- Query pattern
SELECT * FROM users WHERE tenant_id = 1;
```

### Approach 2: Separate Schema

```mermaid
graph TB
    subgraph "Public Schema"
        P_META[tenants_metadata]
    end
    
    subgraph "Tenant 1 Schema"
        T1_USERS[users]
        T1_ORDERS[orders]
        T1_PROD[products]
    end
    
    subgraph "Tenant 2 Schema"
        T2_USERS[users]
        T2_ORDERS[orders]
        T2_PROD[products]
    end
    
    subgraph "Tenant 3 Schema"
        T3_USERS[users]
        T3_ORDERS[orders]
        T3_PROD[products]
    end
    
    P_META --> T1_USERS
    P_META --> T2_USERS
    P_META --> T3_USERS
```

#### Implementation
```sql
-- Create schema for each tenant
CREATE SCHEMA tenant_1;
CREATE SCHEMA tenant_2;

-- Create same tables in each schema
CREATE TABLE tenant_1.users (id SERIAL, name TEXT);
CREATE TABLE tenant_2.users (id SERIAL, name TEXT);

-- Switch schema based on tenant
SET search_path TO tenant_1;
```

### Approach 3: Separate Database

```mermaid
graph TB
    subgraph "Application Server"
        APP[Application]
        ROUTER[Tenant Router]
    end
    
    subgraph "Database Cluster"
        DB1[(Database: tenant_1)]
        DB2[(Database: tenant_2)]
        DB3[(Database: tenant_3)]
    end
    
    APP --> ROUTER
    ROUTER --> DB1
    ROUTER --> DB2
    ROUTER --> DB3
```

---

## 5️⃣ Production Level Design (PostgreSQL Advanced)

### Complete Multi-Tenant Architecture

```mermaid
graph TB
    subgraph "Client Layer"
        C1[Tenant 1 Request]
        C2[Tenant 2 Request]
        C3[Tenant 3 Request]
    end
    
    subgraph "API Gateway"
        LB[Load Balancer]
        AUTH[Authentication]
        TID[Tenant ID Extractor]
    end
    
    subgraph "Application Layer"
        API[API Server]
        MID[Tenant Middleware]
        CACHE[(Redis Cache)]
    end
    
    subgraph "Database Layer"
        PG[(PostgreSQL)]
        subgraph "Security"
            RLS[Row Level Security]
            POL[Policies]
        end
    end
    
    C1 & C2 & C3 --> LB
    LB --> AUTH
    AUTH --> TID
    TID --> API
    API --> MID
    MID --> CACHE
    MID --> PG
    PG --> RLS
    PG --> POL
    
    style MID fill:#f9f,stroke:#333,stroke-width:2px
    style RLS fill:#bbf,stroke:#333
    style POL fill:#bfb,stroke:#333
```

### Implementation with Row Level Security (RLS)

```sql
-- 1. Create tenants table
CREATE TABLE tenants (
    id BIGSERIAL PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    domain VARCHAR(255) UNIQUE,
    plan_type VARCHAR(50),
    created_at TIMESTAMP DEFAULT NOW()
);

-- 2. Main table with tenant isolation
CREATE TABLE orders (
    id BIGSERIAL PRIMARY KEY,
    tenant_id BIGINT NOT NULL REFERENCES tenants(id),
    order_number VARCHAR(50),
    customer_name VARCHAR(255),
    amount DECIMAL(10,2),
    created_at TIMESTAMP DEFAULT NOW(),
    created_by VARCHAR(255)
);

-- 3. Enable Row Level Security
ALTER TABLE orders ENABLE ROW LEVEL SECURITY;

-- 4. Create RLS policy
CREATE POLICY tenant_isolation_policy ON orders
    USING (tenant_id = current_setting('app.current_tenant')::BIGINT);

-- 5. Create indexes for performance
CREATE INDEX idx_orders_tenant_created ON orders(tenant_id, created_at);
CREATE INDEX idx_orders_tenant_customer ON orders(tenant_id, customer_name);
```

### Application Middleware (Node.js Example)

```javascript
// Tenant Middleware
app.use(async (req, res, next) => {
    // Extract tenant from subdomain, header, or JWT
    const tenantId = req.headers['x-tenant-id'] || 
                     req.subdomain || 
                     extractFromJWT(req);
    
    // Set tenant context for database
    await db.query(`SET app.current_tenant = $1`, [tenantId]);
    
    // Cache tenant config
    const tenantConfig = await redis.get(`tenant:${tenantId}`);
    req.tenant = tenantConfig;
    
    next();
});

// Query example with automatic tenant isolation
app.get('/api/orders', async (req, res) => {
    // No need to filter by tenant_id - RLS handles it
    const orders = await db.query(`
        SELECT * FROM orders 
        WHERE created_at > NOW() - INTERVAL '30 days'
    `);
    
    res.json(orders);
});
```

### Performance Optimizations

```mermaid
graph LR
    subgraph "Query Optimization"
        Q[Query] --> P[Parser]
        P --> O[Optimizer]
        O --> I1[Index: tenant_id + date]
        O --> I2[Index: tenant_id + customer]
        I1 & I2 --> E[Execute]
    end
    
    subgraph "Caching Strategy"
        C1[Tenant Config Cache]
        C2[Frequent Queries Cache]
        C3[Partial Results Cache]
    end
    
    E --> C1
    E --> C2
    E --> C3
```

---

## 6️⃣ Real Company Comparison

| Company | Approach | Scale | Key Feature |
|---------|----------|-------|-------------|
| **Shopify** | Shared Table | 1M+ tenants | tenant_id on every table |
| **Slack** | Hybrid | 500k+ tenants | Schema per workspace |
| **Salesforce** | Advanced Multi-tenant | 150k+ tenants | Metadata-driven |
| **Atlassian** | Separate DB | 200k+ tenants | Per-customer database |

---

## 7️⃣ Interview Questions

### Basic Level
**Q:** What is multi-tenant architecture?
**A:** Single application instance serving multiple customers with data isolation.

### Intermediate Level
**Q:** How do you implement tenant isolation in PostgreSQL?
**A:** Three approaches:
1. Shared table with tenant_id
2. Separate schemas
3. Separate databases
Plus RLS for security.

### Advanced Level
**Q:** Design a multi-tenant system for 10,000 tenants with 99.99% uptime.

```mermaid
graph TB
    subgraph "High Availability Design"
        DNS[Route 53] --> LB1[Load Balancer]
        DNS --> LB2[Load Balancer Backup]
        
        LB1 & LB2 --> ASG[Auto Scaling Group]
        
        subgraph "Application Servers"
            A1[App Server 1]
            A2[App Server 2]
            A3[App Server N]
        end
        
        ASG --> A1 & A2 & A3
        
        A1 & A2 & A3 --> R[(Read Replica)]
        A1 & A2 & A3 --> RW[(Primary DB)]
        
        RW --> R
    end
```

### Key Points for Resume
✅ Implemented multi-tenant architecture with **tenant isolation**
✅ Used **Row Level Security** for data protection
✅ Designed **scalable SaaS database schema**
✅ Built **tenant-aware middleware** for request routing

---

## 🎯 Summary

**Multi-tenant architecture** is essential for SaaS applications. Choose your approach based on:
- **Security needs** 🔒
- **Scale requirements** 📈
- **Cost constraints** 💰
- **Maintenance overhead** 🔧

Remember: Always prioritize **data isolation** while maintaining **performance**!