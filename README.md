# Entity Relationship Diagram (ERD)
## SQL Interview Database - Complete Schema Documentation

---

## Database Schema Overview

This database consists of **8 interconnected tables** designed to simulate a realistic business environment covering:

- **Human Resources Management** (Departments, Employees, Salary History)
- **Project Management** (Projects, Project Assignments)
- **Customer Relationship Management** (Customers, Orders, Order Details)

The schema supports complex SQL queries including joins, aggregations, subqueries, and window functions.

---

## Table Definitions

### 1. DEPARTMENTS

**Purpose:** Stores organizational department information

**Table Structure:**
```
┌─────────────────────────────────────┐
│           DEPARTMENTS               │
├─────────────────────────────────────┤
│ 🔑 dept_id      INTEGER (PK)        │
│    dept_name    VARCHAR(50)         │
│    location     VARCHAR(50)         │
│    budget       INTEGER             │
└─────────────────────────────────────┘
```

**Column Details:**
- **dept_id** (Primary Key): Unique identifier for each department
- **dept_name**: Name of the department (e.g., 'Engineering', 'Sales', 'Marketing')
- **location**: Physical office location (e.g., 'New York', 'San Francisco')
- **budget**: Annual budget allocated to the department in dollars


**Relationships:**
- Parent to EMPLOYEES (1:N)
- Parent to PROJECTS (1:N)

---

### 2. EMPLOYEES

**Purpose:** Central table storing all employee information and organizational hierarchy

**Table Structure:**
```
┌─────────────────────────────────────┐
│            EMPLOYEES                │
├─────────────────────────────────────┤
│ 🔑 emp_id       INTEGER (PK)        │
│    first_name   VARCHAR(50)         │
│    last_name    VARCHAR(50)         │
│    email        VARCHAR(100) UNIQUE │
│    phone        VARCHAR(20)         │
│    hire_date    DATE                │
│ 🔗 dept_id      INTEGER (FK)        │ ──→ DEPARTMENTS
│ 🔗 manager_id   INTEGER (FK)        │ ──→ EMPLOYEES (self-ref)
│    salary       INTEGER             │
│    job_title    VARCHAR(50)         │
└─────────────────────────────────────┘
```

**Column Details:**
- **emp_id** (Primary Key): Unique employee identifier
- **first_name**: Employee's first name
- **last_name**: Employee's last name
- **email**: Business email address (must be unique across all employees)
- **phone**: Contact phone number in format +1-555-XXX-XXXX
- **hire_date**: Date when employee was hired (format: YYYY-MM-DD)
- **dept_id** (Foreign Key): References the department the employee belongs to
- **manager_id** (Foreign Key): Self-referencing key pointing to the employee's manager (NULL for top executives)
- **salary**: Current annual salary in dollars
- **job_title**: Employee's current job position


**Relationships:**
- Child of DEPARTMENTS (N:1)
- Self-referencing for manager hierarchy (N:1)
- Parent to PROJECT_ASSIGNMENTS (1:N)
- Parent to SALARIES_HISTORY (1:N)
- Parent to ORDERS (1:N - as sales representative)

---

### 3. PROJECTS

**Purpose:** Tracks company projects and initiatives

**Table Structure:**
```
┌─────────────────────────────────────┐
│             PROJECTS                │
├─────────────────────────────────────┤
│ 🔑 project_id   INTEGER (PK)        │
│    project_name VARCHAR(100)        │
│ 🔗 dept_id      INTEGER (FK)        │ ──→ DEPARTMENTS
│    start_date   DATE                │
│    end_date     DATE                │
│    budget       INTEGER             │
│    status       VARCHAR(20)         │
└─────────────────────────────────────┘
```

**Column Details:**
- **project_id** (Primary Key): Unique project identifier
- **project_name**: Descriptive name of the project
- **dept_id** (Foreign Key): Department that owns/manages the project
- **start_date**: Project start date
- **end_date**: Planned or actual completion date
- **budget**: Total budget allocated for the project in dollars
- **status**: Current project status

**Valid Status Values:**
- 'Completed' - Project has been finished
- 'In Progress' - Project is currently active
- 'Planning' - Project is in planning phase
- 'On Hold' - Project is temporarily paused

**Relationships:**
- Child of DEPARTMENTS (N:1)
- Parent to PROJECT_ASSIGNMENTS (1:N)

---

### 4. PROJECT_ASSIGNMENTS

**Purpose:** Junction table linking employees to projects (many-to-many relationship)

**Table Structure:**
```
┌─────────────────────────────────────┐
│       PROJECT_ASSIGNMENTS           │
├─────────────────────────────────────┤
│ 🔑 assignment_id   INTEGER (PK)     │
│ 🔗 project_id      INTEGER (FK)     │ ──→ PROJECTS
│ 🔗 emp_id          INTEGER (FK)     │ ──→ EMPLOYEES
│    role            VARCHAR(50)      │
│    hours_allocated INTEGER          │
│    hours_worked    INTEGER          │
└─────────────────────────────────────┘
```

**Column Details:**
- **assignment_id** (Primary Key): Unique assignment identifier
- **project_id** (Foreign Key): References the project
- **emp_id** (Foreign Key): References the assigned employee
- **role**: Employee's role on this specific project
- **hours_allocated**: Total hours planned for this assignment
- **hours_worked**: Actual hours the employee has worked so far

**Common Role Values:**
- 'Developer', 'Lead', 'Analyst', 'Designer', 'Tester', 'Manager', 'Consultant'

**Relationships:**
- Child of PROJECTS (N:1)
- Child of EMPLOYEES (N:1)

---

### 5. SALARIES_HISTORY

**Purpose:** Maintains historical record of salary changes for all employees

**Table Structure:**
```
┌─────────────────────────────────────┐
│         SALARIES_HISTORY            │
├─────────────────────────────────────┤
│ 🔑 history_id      INTEGER (PK)     │
│ 🔗 emp_id          INTEGER (FK)     │ ──→ EMPLOYEES
│    salary          INTEGER          │
│    effective_date  DATE             │
└─────────────────────────────────────┘
```

**Column Details:**
- **history_id** (Primary Key): Unique history record identifier
- **emp_id** (Foreign Key): References the employee
- **salary**: Salary amount at that point in time
- **effective_date**: Date when this salary became effective

**Use Cases:**
- Track salary progression over time
- Calculate salary growth percentage
- Identify employees with raises
- Analyze compensation trends


**Relationships:**
- Child of EMPLOYEES (N:1)

---

### 6. CUSTOMERS

**Purpose:** Stores customer/client company information

**Table Structure:**
```
┌─────────────────────────────────────┐
│            CUSTOMERS                │
├─────────────────────────────────────┤
│ 🔑 customer_id   INTEGER (PK)       │
│    company_name  VARCHAR(100)       │
│    contact_name  VARCHAR(100)       │
│    email         VARCHAR(100) UNIQUE│
│    phone         VARCHAR(20)        │
│    city          VARCHAR(50)        │
│    country       VARCHAR(50)        │
└─────────────────────────────────────┘
```

**Column Details:**
- **customer_id** (Primary Key): Unique customer identifier
- **company_name**: Name of the customer's company
- **contact_name**: Primary contact person at the company
- **email**: Contact email address (must be unique)
- **phone**: Contact phone number
- **city**: Customer's city location
- **country**: Customer's country

**Relationships:**
- Parent to ORDERS (1:N)

---

### 7. ORDERS

**Purpose:** Tracks customer orders and sales transactions

**Table Structure:**
```
┌─────────────────────────────────────┐
│              ORDERS                 │
├─────────────────────────────────────┤
│ 🔑 order_id      INTEGER (PK)       │
│ 🔗 customer_id   INTEGER (FK)       │ ──→ CUSTOMERS
│ 🔗 emp_id        INTEGER (FK)       │ ──→ EMPLOYEES
│    order_date    DATE               │
│    ship_date     DATE               │
│    total_amount  DECIMAL(10,2)      │
│    status        VARCHAR(20)        │
└─────────────────────────────────────┘
```

**Column Details:**
- **order_id** (Primary Key): Unique order identifier
- **customer_id** (Foreign Key): References the customer who placed the order
- **emp_id** (Foreign Key): References the employee (sales rep) who processed the order
- **order_date**: Date when the order was placed
- **ship_date**: Date when the order was shipped
- **total_amount**: Total order value in dollars (sum of all order details)
- **status**: Current order status

**Valid Status Values:**
- 'Completed' - Order delivered and closed
- 'Processing' - Order is being prepared
- 'Shipped' - Order has been shipped
- 'Cancelled' - Order was cancelled
- 'Pending' - Order received but not yet processed


**Relationships:**
- Child of CUSTOMERS (N:1)
- Child of EMPLOYEES (N:1)
- Parent to ORDER_DETAILS (1:N)

---

### 8. ORDER_DETAILS

**Purpose:** Stores individual line items for each order

**Table Structure:**
```
┌─────────────────────────────────────┐
│          ORDER_DETAILS              │
├─────────────────────────────────────┤
│ 🔑 detail_id     INTEGER (PK)       │
│ 🔗 order_id      INTEGER (FK)       │ ──→ ORDERS
│    product_name  VARCHAR(100)       │
│    quantity      INTEGER            │
│    unit_price    DECIMAL(10,2)      │
│    discount      DECIMAL(3,2)       │
└─────────────────────────────────────┘
```

**Column Details:**
- **detail_id** (Primary Key): Unique detail line identifier
- **order_id** (Foreign Key): References the parent order
- **product_name**: Name of the product ordered
- **quantity**: Number of units ordered
- **unit_price**: Price per unit in dollars
- **discount**: Discount percentage (0.00 to 1.00, where 0.15 = 15% discount)

**Sample Products:**
- Laptop, Desktop, Monitor, Keyboard, Mouse, Printer, Scanner
- Tablet, Phone, Headphones, Webcam, Speaker, Router, Switch
- Cable, Adapter, Charger, Battery, Software License, Support Package

**Calculation:**
- Line total = quantity × unit_price × (1 - discount)
- Order total = SUM of all line totals for that order


**Relationships:**
- Child of ORDERS (N:1)

---

## Relationships Summary

### Complete Relationship Matrix

| Parent Table         | Cardinality | Relationship Type | Child Table           | Description                                    |
|---------------------|-------------|-------------------|-----------------------|------------------------------------------------|
| DEPARTMENTS         | 1:N         | has               | EMPLOYEES             | Each department has multiple employees           |
| DEPARTMENTS         | 1:N         | has               | PROJECTS              | Each department owns multiple projects          |
| EMPLOYEES           | 1:N         | manages           | EMPLOYEES             | Each manager oversees multiple employees        |
| EMPLOYEES           | 1:N         | assigned to       | PROJECT_ASSIGNMENTS   | Each employee can work on multiple projects     |
| EMPLOYEES           | 1:N         | has               | SALARIES_HISTORY      | Each employee has salary change history         |
| EMPLOYEES           | 1:N         | processes         | ORDERS                | Each sales rep handles multiple orders          |
| PROJECTS            | 1:N         | has               | PROJECT_ASSIGNMENTS   | Each project has multiple team members          |
| CUSTOMERS           | 1:N         | places            | ORDERS                | Each customer can place multiple orders         |
| ORDERS              | 1:N         | contains          | ORDER_DETAILS         | Each order contains multiple line items         |

### Relationship Diagram Legend
```
→   Indicates a one-to-many relationship
🔑  Primary Key constraint
🔗  Foreign Key constraint
```

---


