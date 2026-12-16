---
sidebar_position: 6
title: 'Redundancy'
---

# Data Redundancy

**Data Redundancy** হলো database-এ একই তথ্য multiple জায়গায় unnecessarily store করা, যা:

- Storage waste করে
- Data inconsistency তৈরি করে
- Maintenance কঠিন করে তোলে

Proper database design না হলে redundancy সহজেই তৈরি হয়।

## 7. What is data redundancy?

```mermaid
flowchart LR
    Duplicate[Repeated customer data] --> Anomaly[Update anomaly]
    Duplicate --> Waste[Extra storage]
    Normalize[Normalize shared facts] --> Reference[Store customer_id]
```

Database-এ একই data যদি একাধিক table বা row-এ store করা হয় এবং সেটা technically দরকার না হয়, তখন তাকে **data redundancy** বলা হয়।

#### Redundancy এর ধরন:

#### 1. Unnecessary Duplication (Bad Design)

```sql
CREATE TABLE orders_bad (
    order_id INT PRIMARY KEY,
    customer_name VARCHAR(100),
    customer_email VARCHAR(100),
    customer_phone VARCHAR(15),
    customer_address TEXT,
    product_name VARCHAR(200),
    product_price DECIMAL(10,2),
    quantity INT,
    order_date DATE
);
```

এখানে:

- Customer info বারবার repeat হবে
- Product info বারবার repeat হবে
- Data change হলে multiple row update করতে হবে

#### Normalized Approach (Better Design)

```sql
CREATE TABLE customers (
    customer_id INT PRIMARY KEY,
    name VARCHAR(100),
    email VARCHAR(100),
    phone VARCHAR(15),
    address TEXT
);

CREATE TABLE products (
    product_id INT PRIMARY KEY,
    name VARCHAR(200),
    price DECIMAL(10,2)
);

CREATE TABLE orders (
    order_id INT PRIMARY KEY,
    customer_id INT,
    order_date DATE,
    total_amount DECIMAL(10,2),
    FOREIGN KEY (customer_id) REFERENCES customers(customer_id)
);

CREATE TABLE order_items (
    order_item_id INT PRIMARY KEY,
    order_id INT,
    product_id INT,
    quantity INT,
    price_at_time DECIMAL(10,2),
    FOREIGN KEY (order_id) REFERENCES orders(order_id),
    FOREIGN KEY (product_id) REFERENCES products(product_id)
);
```

এখন:

- Customer info একবারই store হচ্ছে
- Product info একবারই store হচ্ছে
- Relationship foreign key দিয়ে maintain হচ্ছে

#### Redundancy-এর ধরন

| Type                  | Description                 | Example                                   |
| --------------------- | --------------------------- | ----------------------------------------- |
| Structural Redundancy | Same field multiple table-এ | Customer name in orders & payments        |
| Tuple Redundancy      | Same row duplicate          | Same order inserted twice                 |
| Attribute Redundancy  | Calculated field store করা  | total_amount stored instead of calculated |
| Functional Redundancy | Same info different format  | birth_date & age দুটোই store              |

### Why is redundancy bad?

Data redundancy database system এ multiple serious problem create করে:

#### 1. Storage Wastage:

```sql
-- Example: 1 million orders with redundant customer data
-- Instead of storing customer info once, it's stored 1 million times

-- Redundant approach storage calculation:
-- Customer info per order: ~500 bytes
-- Total customer data storage: 1,000,000 × 500 = 500 MB (এর মধ্যে 450 MB extra)

-- Normalized approach:
-- Customer info stored once: 100,000 customers × 500 bytes = 50 MB
-- Storage saved: 450 MB (90% reduction)
```

#### 2. Data Inconsistency:

```sql
-- ❌ Problem: Customer phone number needs to be updated
UPDATE orders_bad SET customer_phone = '123-456-7890'
WHERE customer_name = 'John Doe';

-- Risk: What if some records are missed?
-- Some orders might still have old phone number
-- Data becomes inconsistent across the system
```

#### 3. Update Anomalies:

```sql
-- ❌ Update anomaly example
-- Customer changes address - must update in multiple places
UPDATE orders_bad SET customer_address = 'New Address'
WHERE customer_name = 'John Doe';

UPDATE payments_bad SET customer_address = 'New Address'
WHERE customer_name = 'John Doe';

UPDATE shipping_bad SET customer_address = 'New Address'
WHERE customer_name = 'John Doe';

-- If any update fails, data becomes inconsistent
```

#### 4. Insert Anomalies:

```sql
-- ❌ Cannot add new customer without placing an order
-- In redundant design, customer data is in orders table
-- So customer can only exist if they have an order

-- Example: Want to add potential customer for marketing
-- But can't do it because orders table requires order data
```

#### 5. Delete Anomalies:

```sql
-- ❌ Deleting last order of a customer removes customer info
DELETE FROM orders_bad WHERE order_id = 1001;

-- If this was the only order for customer 'John Doe',
-- All information about John Doe is lost from the system
-- No way to contact him for future marketing
```

#### 6. Maintenance Overhead:

```sql
-- ❌ Complex maintenance queries
-- To update customer email everywhere it appears:

UPDATE orders_bad SET customer_email = 'new@email.com'
WHERE customer_email = 'old@email.com';

UPDATE payments_bad SET customer_email = 'new@email.com'
WHERE customer_email = 'old@email.com';

UPDATE reviews_bad SET customer_email = 'new@email.com'
WHERE customer_email = 'old@email.com';

-- Multiple queries needed, high chance of errors
```

#### Real-world Impact Examples:

| Problem | Business Impact | Example Scenario |
|---------|----------------|------------------|
| **Inconsistent Customer Data** | Customer service confusion | Different phone numbers in different systems |
| **Storage Costs** | Increased infrastructure cost | 10x more storage needed for redundant data |
| **Slow Performance** | Poor user experience | Queries take longer due to unnecessary data |
| **Data Quality Issues** | Business decision problems | Reports show conflicting information |

### How can redundancy be reduced?

Database normalization এবং proper design techniques দিয়ে redundancy significantly reduce করা যায়:

#### 1. Database Normalization:

#### First Normal Form (1NF):

```sql
-- ❌ Not in 1NF (repeating groups)
CREATE TABLE orders_unnormalized (
    order_id INT,
    customer_name VARCHAR(100),
    product1 VARCHAR(100),
    product2 VARCHAR(100),
    product3 VARCHAR(100),
    quantity1 INT,
    quantity2 INT,
    quantity3 INT
);

-- ✅ 1NF compliant
CREATE TABLE orders_1nf (
    order_id INT,
    customer_name VARCHAR(100),
    product_name VARCHAR(100),
    quantity INT
);
```

#### Second Normal Form (2NF):

```sql
-- ❌ Not in 2NF (partial dependency)
CREATE TABLE order_items_bad (
    order_id INT,
    product_id INT,
    customer_name VARCHAR(100),    -- Depends only on order_id
    product_name VARCHAR(100),     -- Depends only on product_id
    quantity INT,
    PRIMARY KEY (order_id, product_id)
);

-- ✅ 2NF compliant
CREATE TABLE orders (
    order_id INT PRIMARY KEY,
    customer_name VARCHAR(100)
);

CREATE TABLE products (
    product_id INT PRIMARY KEY,
    product_name VARCHAR(100)
);

CREATE TABLE order_items (
    order_id INT,
    product_id INT,
    quantity INT,
    PRIMARY KEY (order_id, product_id),
    FOREIGN KEY (order_id) REFERENCES orders(order_id),
    FOREIGN KEY (product_id) REFERENCES products(product_id)
);
```

#### Third Normal Form (3NF):

```sql
-- ❌ Not in 3NF (transitive dependency)
CREATE TABLE employees_bad (
    emp_id INT PRIMARY KEY,
    name VARCHAR(100),
    department_id INT,
    department_name VARCHAR(100),    -- Transitively dependent
    department_head VARCHAR(100)     -- Transitively dependent
);

-- ✅ 3NF compliant
CREATE TABLE departments (
    department_id INT PRIMARY KEY,
    department_name VARCHAR(100),
    department_head VARCHAR(100)
);

CREATE TABLE employees (
    emp_id INT PRIMARY KEY,
    name VARCHAR(100),
    department_id INT,
    FOREIGN KEY (department_id) REFERENCES departments(department_id)
);
```

#### 2. Proper Table Design:

#### Entity Separation:

```sql
-- ✅ Separate entities for separate concerns
CREATE TABLE users (
    user_id INT PRIMARY KEY,
    username VARCHAR(50) UNIQUE,
    email VARCHAR(100) UNIQUE,
    created_at TIMESTAMP
);

CREATE TABLE user_profiles (
    profile_id INT PRIMARY KEY,
    user_id INT UNIQUE,
    first_name VARCHAR(50),
    last_name VARCHAR(50),
    bio TEXT,
    FOREIGN KEY (user_id) REFERENCES users(user_id)
);

CREATE TABLE user_preferences (
    preference_id INT PRIMARY KEY,
    user_id INT,
    preference_key VARCHAR(50),
    preference_value TEXT,
    UNIQUE KEY (user_id, preference_key),
    FOREIGN KEY (user_id) REFERENCES users(user_id)
);
```

#### 3. Reference Tables:

```sql
-- ✅ Use reference tables for common data
CREATE TABLE countries (
    country_id INT PRIMARY KEY,
    country_code CHAR(3) UNIQUE,
    country_name VARCHAR(100)
);

CREATE TABLE cities (
    city_id INT PRIMARY KEY,
    city_name VARCHAR(100),
    country_id INT,
    FOREIGN KEY (country_id) REFERENCES countries(country_id)
);

CREATE TABLE addresses (
    address_id INT PRIMARY KEY,
    street_address VARCHAR(200),
    city_id INT,
    postal_code VARCHAR(20),
    FOREIGN KEY (city_id) REFERENCES cities(city_id)
);
```

#### 4. Views for Complex Queries:

```sql
-- ✅ Create views to simplify complex joins
CREATE VIEW customer_order_summary AS
SELECT
    c.customer_id,
    c.name AS customer_name,
    c.email,
    o.order_id,
    o.order_date,
    oi.product_id,
    p.name AS product_name,
    oi.quantity,
    oi.price_at_time
FROM customers c
JOIN orders o ON c.customer_id = o.customer_id
JOIN order_items oi ON o.order_id = oi.order_id
JOIN products p ON oi.product_id = p.product_id;

-- Usage
SELECT * FROM customer_order_summary WHERE customer_name = 'John Doe';
```

### When might controlled redundancy be beneficial?

কিছু specific scenario তে controlled redundancy performance এবং usability improve করতে পারে:

#### 1. Performance Optimization:

#### Denormalization for Read Performance:

```sql
-- ✅ Controlled redundancy for reporting
CREATE TABLE order_summary (
    order_id INT PRIMARY KEY,
    customer_id INT,
    customer_name VARCHAR(100),      -- Redundant but improves query speed
    customer_email VARCHAR(100),     -- Redundant but improves query speed
    order_date DATE,
    total_amount DECIMAL(10,2),      -- Calculated and stored
    item_count INT,                  -- Calculated and stored
    status VARCHAR(20),
    INDEX idx_customer_name (customer_name),
    INDEX idx_order_date (order_date)
);

-- This eliminates need for complex joins in reporting queries
```

#### 2. Data Warehousing:

```sql
-- ✅ Star schema with controlled redundancy
CREATE TABLE fact_sales (
    sale_id INT PRIMARY KEY,
    product_id INT,
    customer_id INT,
    date_id INT,
    store_id INT,
    quantity INT,
    unit_price DECIMAL(10,2),
    total_amount DECIMAL(10,2),
    -- Redundant dimensions for fast querying
    product_name VARCHAR(200),
    product_category VARCHAR(100),
    customer_segment VARCHAR(50),
    store_region VARCHAR(100)
);
```

#### 3. Caching Strategy:

```sql
-- ✅ Cache frequently accessed computed data
CREATE TABLE user_statistics (
    user_id INT PRIMARY KEY,
    total_orders INT,                -- Redundant (can be calculated)
    total_spent DECIMAL(10,2),       -- Redundant (can be calculated)
    last_order_date DATE,            -- Redundant (can be calculated)
    favorite_category VARCHAR(100),  -- Redundant (can be calculated)
    last_updated TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);

-- Update trigger to maintain consistency
DELIMITER //
CREATE TRIGGER update_user_stats
AFTER INSERT ON orders
FOR EACH ROW
BEGIN
    INSERT INTO user_statistics (user_id, total_orders, total_spent, last_order_date)
    VALUES (NEW.customer_id, 1, NEW.total_amount, NEW.order_date)
    ON DUPLICATE KEY UPDATE
        total_orders = total_orders + 1,
        total_spent = total_spent + NEW.total_amount,
        last_order_date = NEW.order_date;
END //
DELIMITER ;
```

#### 4. Snapshot Tables:

```sql
-- ✅ Historical data snapshots
CREATE TABLE monthly_sales_snapshot (
    snapshot_id INT PRIMARY KEY,
    `year_month` VARCHAR(7),         -- e.g., '2024-01' (YEAR_MONTH MySQL reserved word, তাই backtick)
    product_id INT,
    product_name VARCHAR(200),       -- Redundant but preserves historical name
    category VARCHAR(100),           -- Redundant but preserves historical category
    total_quantity INT,
    total_revenue DECIMAL(12,2),
    snapshot_date DATE
);

-- This preserves data even if product names/categories change
```

#### 5. Microservices Architecture:

```sql
-- ✅ Service-specific data duplication
-- User Service Database
CREATE TABLE users (
    user_id INT PRIMARY KEY,
    username VARCHAR(50),
    email VARCHAR(100),
    status VARCHAR(20)
);

-- Order Service Database
CREATE TABLE orders (
    order_id INT PRIMARY KEY,
    user_id INT,
    username VARCHAR(50),            -- Redundant but avoids service calls
    user_email VARCHAR(100),         -- Redundant but avoids service calls
    order_date DATE,
    status VARCHAR(20)
);
```

#### Controlled Redundancy Best Practices:

| Practice | Description | Example |
|----------|-------------|---------|
| **Document Decision** | Clear justification কেন redundancy রাখা হয়েছে | Performance requirement documentation |
| **Maintain Consistency** | Automatic synchronization mechanism | Trigger, stored procedure, application logic |
| **Monitor Performance** | Redundancy থেকে actual benefit পাওয়া যাচ্ছে কিনা | Query performance metrics |
| **Regular Review** | Periodic review যে redundancy এখনো necessary কিনা | Quarterly architecture review |
| **Clear Ownership** | কে responsible redundant data maintain করার জন্য | Team assignment and responsibility matrix |

#### Guidelines for Controlled Redundancy:

1. **Justify the need** - Clear performance বা business requirement
2. **Implement safeguards** - Consistency maintenance mechanism
3. **Monitor impact** - Regular performance এবং data quality check
4. **Plan for maintenance** - Update এবং synchronization strategy
5. **Document thoroughly** - Future developers যেন understand করতে পারে
