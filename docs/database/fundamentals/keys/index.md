---
sidebar_position: 5
title: 'Keys'
---

# Database Keys

Database key হলো table এর row গুলোকে uniquely identify করার mechanism এবং table গুলোর মধ্যে relationship establish করার fundamental component।

ডাটাবেস design এবং data integrity নিশ্চিত করার জন্য key অত্যন্ত গুরুত্বপূর্ণ।

## 6. What are keys in databases?

```mermaid
erDiagram
    CUSTOMERS ||--o{ ORDERS : customer_id
    ORDERS ||--|{ ORDER_ITEMS : order_id
    PRODUCTS ||--o{ ORDER_ITEMS : product_id
```

**Database Key** হলো একটি column বা column এর combination যা table এর প্রতিটি row কে uniquely identify করে এবং data integrity maintain করে।

#### Key এর মূল বৈশিষ্ট্য:

- **Uniqueness**: প্রতিটি key value unique হতে হবে
- **Non-null**: Key value NULL হতে পারে না (primary key এর ক্ষেত্রে)
- **Immutable**: Key value সাধারণত change করা উচিত নয়
- **Minimal**: Unnecessary column key তে include করা উচিত নয়

#### Key এর প্রকারভেদ:

#### 1. Primary Key:

Primary Key হলো table-এর main identifier। একটি table-এ শুধুমাত্র একটি primary key থাকতে পারে।

```sql
-- Single column primary key
CREATE TABLE users (
    user_id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(100),
    email VARCHAR(100)
);

-- Composite primary key
CREATE TABLE order_items (
    order_id INT,
    product_id INT,
    quantity INT,
    PRIMARY KEY (order_id, product_id)
);
```

#### 2. Foreign Key:

Foreign key একটি table-কে অন্য table-এর primary key (বা যেকোনো UNIQUE/candidate key)-এর সাথে connect করে।

```sql
CREATE TABLE orders (
    order_id INT PRIMARY KEY,
    user_id INT,
    order_date DATE,
    FOREIGN KEY (user_id) REFERENCES users(user_id)
);
```

#### 3. Unique Key:

Unique key duplicate value prevent করে, কিন্তু primary key-এর মতো main identifier নয়।

```sql
CREATE TABLE users (
    user_id INT PRIMARY KEY,
    username VARCHAR(50) UNIQUE,
    email VARCHAR(100) UNIQUE,
    phone VARCHAR(15)
);
```

#### 4. Candidate Key:

Table-এর যেকোনো minimal column বা column combination যা uniquely identify করতে পারে, সেটি candidate key।

```sql
-- Multiple columns can serve as candidate keys
CREATE TABLE employees (
    emp_id INT UNIQUE NOT NULL,           -- Candidate key 1
    email VARCHAR(100) UNIQUE NOT NULL,   -- Candidate key 2
    ssn VARCHAR(11) UNIQUE NOT NULL,      -- Candidate key 3
    name VARCHAR(100),
    department VARCHAR(50)
);
```

### Difference between primary key vs unique key?

Primary key এবং unique key দুটোই uniqueness ensure করে, কিন্তু তাদের মধ্যে গুরুত্বপূর্ণ পার্থক্য আছে:

| **বিষয়** | **Primary Key** | **Unique Key** |
|-----------|-----------------|----------------|
| **NULL Value** | NULL value allow করে না | NULL handling DBMS-ভেদে ভিন্ন; PostgreSQL/MySQL সাধারণত একাধিক NULL allow করে, SQL Server সাধারণ unique constraint সাধারণত একটি NULL allow করে |
| **Quantity per Table** | একটি table এ শুধুমাত্র একটি | একটি table এ multiple unique key থাকতে পারে |
| **Index Creation** | Supporting unique index সাধারণত তৈরি হয়; clustered হওয়া DBMS/storage engine-নির্ভর | Supporting unique index সাধারণত তৈরি হয়; index type DBMS-নির্ভর |
| **Purpose** | Table এর main identifier | Additional uniqueness constraint |
| **Modification** | Generally immutable | Can be modified |
| **Performance** | InnoDB-এর মতো clustered engine-এ PK lookup-এ extra lookup লাগে না | Secondary index; InnoDB-তে full row পেতে PK দিয়ে আরেকটি lookup লাগে |

#### Practical Example:

```sql
CREATE TABLE customers (
    customer_id INT PRIMARY KEY AUTO_INCREMENT,  -- Primary key
    email VARCHAR(100) UNIQUE NOT NULL,          -- Unique key 1
    phone VARCHAR(15) UNIQUE,                    -- Unique key 2 (can be NULL)
    username VARCHAR(50) UNIQUE,                 -- Unique key 3
    name VARCHAR(100),
    address TEXT
);

-- Valid data insertion
INSERT INTO customers (email, phone, username, name)
VALUES ('john@example.com', '123-456-7890', 'johndoe', 'John Doe');

-- This will fail - email already exists
INSERT INTO customers (email, phone, username, name)
VALUES ('john@example.com', '098-765-4321', 'john_d', 'John Smith'); -- ERROR

-- This is valid - phone can be NULL for unique key
INSERT INTO customers (email, phone, username, name)
VALUES ('jane@example.com', NULL, 'janedoe', 'Jane Doe'); -- OK
```

#### Use Cases:

**Primary Key Use Cases**:
- Main record identifier
- Foreign key reference থেকে
- Clustering এবং indexing optimization
- Replication এবং synchronization

**Unique Key Use Cases**:
- Email address validation
- Username uniqueness
- Product code uniqueness
- Alternative identification method

### What is candidate key vs alternate key?

Database design এ key এর hierarchy বোঝা data modeling এর জন্য গুরুত্বপূর্ণ:

#### Candidate Key:

Table এর যেকোনো minimal column বা column combination যা uniquely identify করতে পারে, সেটি candidate key।

সব possible unique identifiers গুলো candidate key।

```sql
-- Example table with multiple candidate keys
CREATE TABLE employees (
    emp_id INT,           -- Candidate key 1
    email VARCHAR(100),   -- Candidate key 2
    ssn VARCHAR(11),      -- Candidate key 3
    passport VARCHAR(20), -- Candidate key 4
    name VARCHAR(100),
    department VARCHAR(50),
    salary DECIMAL(10,2)
);
```

#### Alternate Key:

Candidate key গুলোর মধ্যে যেটি primary key হিসেবে select করা হয়নি, বাকি গুলো alternate key।

```sql
-- If emp_id is chosen as primary key
ALTER TABLE employees ADD PRIMARY KEY (emp_id);

-- Then these become alternate keys:
ALTER TABLE employees ADD UNIQUE KEY uk_email (email);
ALTER TABLE employees ADD UNIQUE KEY uk_ssn (ssn);
ALTER TABLE employees ADD UNIQUE KEY uk_passport (passport);
```

#### Key Selection Process:

| Step | Action | Example |
|------|--------|---------|
| **1. Identify Candidate Keys** | Find all columns that can uniquely identify | emp_id, email, ssn, passport |
| **2. Select Primary Key** | Choose best candidate based on criteria | emp_id (simple, stable, meaningless) |
| **3. Implement Alternate Keys** | Add unique constraints to remaining candidates | UNIQUE constraint on email, ssn, passport |
| **4. Document Decision** | Record why specific key was chosen as primary | emp_id is sequential and never changes |

#### Primary Key Selection Criteria:

ভালো primary key-এর বৈশিষ্ট্য:

- Simple
- Short
- Stable
- Never changes
- Meaningless (business data নয়)

```sql
-- Good primary key characteristics
CREATE TABLE products (
    -- ✅ Good: Simple, stable, meaningless surrogate identifier
    product_id INT PRIMARY KEY AUTO_INCREMENT,

    -- Alternative candidates
    sku VARCHAR(20) UNIQUE,        -- Alternate key 1
    barcode VARCHAR(13) UNIQUE,    -- Alternate key 2

    name VARCHAR(200),
    price DECIMAL(10,2)
);

-- Poor primary key example
CREATE TABLE bad_example (
    -- ❌ Poor: Complex composite key
    PRIMARY KEY (customer_name, order_date, product_name),

    -- ✅ Better approach
    order_id INT AUTO_INCREMENT UNIQUE,   -- Simple surrogate key (AUTO_INCREMENT column-কে key হতে হয়; better: এটিকেই PRIMARY KEY বানান)
    customer_name VARCHAR(100),
    order_date DATE,
    product_name VARCHAR(200)
);
```

### Can a primary key be NULL? Can it be changed?

#### Primary Key এবং NULL Value:

**Answer: না, primary key কখনো NULL হতে পারে না।**

```sql
-- Table তৈরি হবে; নিচের NULL insert fail করবে
CREATE TABLE users (
    user_id INT PRIMARY KEY,
    name VARCHAR(100)
);

INSERT INTO users (user_id, name) VALUES (NULL, 'John'); -- ERROR!
-- ERROR: Column 'user_id' cannot be null

-- Correct approach
INSERT INTO users (user_id, name) VALUES (1, 'John'); -- OK
```

#### Why Primary Key Cannot be NULL:

- **Unique Identification**: NULL value দিয়ে record uniquely identify করা impossible
- **Entity Integrity Rule**: Relational model অনুযায়ী primary key-এর কোনো attribute NULL (unknown) হতে পারে না
- **Referential Integrity**: Foreign key একটি নির্দিষ্ট (known) primary key value-কে reference করে; NULL কোনো row-কে নির্দিষ্ট করে না
- **SQL Standard**: PRIMARY KEY = UNIQUE + NOT NULL, তাই DBMS PK column-এ implicit NOT NULL বসায়

#### Primary Key Modification:

**Answer: Technically possible কিন্তু strongly discouraged।**

```sql
-- Example of primary key modification (NOT RECOMMENDED)
CREATE TABLE orders (
    order_id INT PRIMARY KEY,
    customer_id INT,
    order_date DATE
);

INSERT INTO orders VALUES (1001, 500, '2024-01-15');

-- This is possible but risky
UPDATE orders SET order_id = 2001 WHERE order_id = 1001;
```

#### Primary Key Modification এর সমস্যা:

#### 1. Referential Integrity Issues:

```sql
-- Parent table
CREATE TABLE customers (
    customer_id INT PRIMARY KEY,
    name VARCHAR(100)
);

-- Child table with foreign key
CREATE TABLE orders (
    order_id INT PRIMARY KEY,
    customer_id INT,
    FOREIGN KEY (customer_id) REFERENCES customers(customer_id)
);

-- If we change primary key in customers table
UPDATE customers SET customer_id = 999 WHERE customer_id = 1;
-- orders-এ reference থাকলে FK constraint এই update reject করবে (ON UPDATE CASCADE না থাকলে)
```

#### 2. Application Logic Issues:

```js
// Application code might cache primary key values
// JavaScript example
const userId = 1001;
localStorage.setItem('currentUser', userId);

// If primary key changes, cached references become invalid
// Application logic might fail
```

#### 3. Performance Impact:

```sql
-- Primary key change-এ সব index entry update হয় (InnoDB-তে row move + সব secondary index entry update)
-- On large tables, this can be very slow
UPDATE large_table SET id = new_value WHERE id = old_value;
-- This might lock table and affect performance
```

#### Best Practices for Primary Key Management:

#### 1. Use Immutable Primary Keys:

```sql
-- ✅ Good: Auto-increment ID (never changes)
CREATE TABLE users (
    user_id INT PRIMARY KEY AUTO_INCREMENT,
    username VARCHAR(50) UNIQUE,
    email VARCHAR(100) UNIQUE
);

-- ❌ Avoid: Using changeable business data as primary key
CREATE TABLE bad_users (
    email VARCHAR(100) PRIMARY KEY,  -- Email might change!
    name VARCHAR(100)
);
```

#### 2. Surrogate vs Natural Keys:

```sql
-- ✅ Surrogate key (recommended)
CREATE TABLE products (
    product_id INT PRIMARY KEY AUTO_INCREMENT,  -- Surrogate key
    sku VARCHAR(20) UNIQUE,                     -- Natural key as alternate
    name VARCHAR(200)
);

-- ⚠️ Natural key (use carefully)
CREATE TABLE countries (
    country_code CHAR(3) PRIMARY KEY,  -- ISO country code (stable)
    country_name VARCHAR(100)
);
```

#### 3. UUID as Primary Key:

```sql
-- For distributed systems
CREATE TABLE distributed_users (
    user_id VARCHAR(36) PRIMARY KEY,  -- UUID format
    name VARCHAR(100),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Example UUID insertion
INSERT INTO distributed_users (user_id, name)
VALUES ('550e8400-e29b-41d4-a716-446655440000', 'John Doe');
```

#### 4. Composite Primary Key Considerations:

```sql
-- When composite key is necessary
CREATE TABLE enrollment (
    student_id INT,
    course_id INT,
    semester VARCHAR(20),
    grade CHAR(2),
    PRIMARY KEY (student_id, course_id, semester),
    FOREIGN KEY (student_id) REFERENCES students(student_id),
    FOREIGN KEY (course_id) REFERENCES courses(course_id)
);

-- Alternative with surrogate key
CREATE TABLE enrollment_v2 (
    enrollment_id INT PRIMARY KEY AUTO_INCREMENT,  -- Surrogate key
    student_id INT,
    course_id INT,
    semester VARCHAR(20),
    grade CHAR(2),
    UNIQUE KEY uk_enrollment (student_id, course_id, semester),
    FOREIGN KEY (student_id) REFERENCES students(student_id),
    FOREIGN KEY (course_id) REFERENCES courses(course_id)
);
```

#### Summary:

- Primary key **never NULL** - database design এর fundamental rule
- Primary key modification **technically possible but avoid করুন**
- **Surrogate key** use করুন business data এর পরিবর্তে
- **Immutable value** primary key হিসেবে choose করুন
- **Application design** এ primary key dependency minimize করুন

### Super key vs candidate key vs primary key vs prime attribute

উদাহরণ relation: `Student(RollNo, Email, Name, Phone)`—RollNo ও Email প্রত্যেকে unique; Name ও Phone duplicate হতে পারে (একই পরিবারের দুজন একই Phone দিতে পারেন)।

| Term | সংজ্ঞা | এই উদাহরণে |
|------|--------|------------|
| Super key | যে attribute set প্রতিটি row uniquely identify করে (অতিরিক্ত attribute থাকলেও চলে) | `RollNo`, `(RollNo, Name)`, `(Email, Phone)`, `(RollNo, Email, Name, Phone)` ... |
| Candidate key | Minimal super key—কোনো attribute সরালে আর unique থাকে না | `RollNo`, `Email` |
| Primary key | Candidate key-গুলোর মধ্যে designer যেটি বেছে নেন (NOT NULL + unique) | `RollNo` |
| Alternate key | বেছে না নেওয়া candidate key | `Email` |
| Prime attribute | যেকোনো candidate key-র অংশ | `RollNo`, `Email` |
| Non-prime attribute | কোনো candidate key-র অংশ নয় | `Name`, `Phone` |

**Minimality rule:** Super key K candidate key হবে কেবল যদি K-এর কোনো proper subset super key না হয়। `(RollNo, Name)` super key, কিন্তু candidate নয়—কারণ শুধু `RollNo`-ই যথেষ্ট। তাই সম্পর্কটি: every candidate key is a super key, কিন্তু উল্টোটা সত্য নয়; primary key ⊆ candidate keys ⊆ super keys।

**Super key গণনা:** n attribute-এর relation-এ যদি একটিমাত্র candidate key থাকে যার attribute সংখ্যা k, তাহলে super key-তে ওই k attribute থাকতেই হবে, আর বাকি (n − k) attribute প্রতিটি থাকতে বা না থাকতে পারে—তাই

```text
Super keys = 2^(n − k)

উদাহরণ 1: R(A,B,C,D,E), candidate key = AD   → n = 5, k = 2 → 2^3 = 8
উদাহরণ 2: Student-এ যদি শুধু RollNo candidate key হতো → n = 4, k = 1 → 2^3 = 8
```

**দুটি candidate key থাকলে (inclusion–exclusion):** Student-এ RollNo ও Email দুটোই key।

```text
RollNo আছে এমন set        = 2^3 = 8
Email আছে এমন set         = 2^3 = 8
দুটোই আছে (দুবার গোনা)     = 2^2 = 4
মোট super key             = 8 + 8 − 4 = 12
```

**Exam trap:** দুই key থাকলে 2^(n−1) + 2^(n−1) = 16 লিখবেন না—যেসব set-এ দুটো key-ই আছে সেগুলো দুবার গোনা হয়, তাই 4 বাদ দিয়ে উত্তর 12।
