## 🎯 Project Goals

- Demonstrate relational database implementation in a mobile environment  
- Apply schema-level data validation  
- Improve query performance and data integrity  
- Strengthen database reliability and maintainability  
- Document improvements using professional technical documentation  

---

## 🛠 Tech Stack

- Java  
- Android SDK  
- SQLite  
- SQLiteOpenHelper  
- GridView  
- CursorAdapter  

---

## 🗂 Database Design

### Users Table

| Column   | Type    | Constraints                   |
|----------|---------|-------------------------------|
| id       | INTEGER | PRIMARY KEY AUTOINCREMENT     |
| username | TEXT    | UNIQUE, NOT NULL              |
| password | TEXT    | NOT NULL                      |

---

### Weights Table

| Column | Type    | Constraints               |
|--------|---------|---------------------------|
| id     | INTEGER | PRIMARY KEY AUTOINCREMENT |
| date   | TEXT    | NOT NULL                  |
| weight | REAL    | NOT NULL                  |

---

## 🚀 Enhancements Made

The original implementation included a functional but basic database. The following improvements were introduced:

### 1. Schema-Level Validation

- Strengthened validation for numeric weight input  
- Prevented invalid or negative values  
- Enforced non-empty date entries  
- Applied defensive programming practices  

**Impact:** Improved data integrity and reduced risk of corrupted entries.

---

### 2. Improved Query Efficiency

- Removed redundant database queries  
- Leveraged existing cursor instances instead of re-querying  
- Ensured sorting is handled directly within SQL  

**Impact:** Reduced unnecessary database calls and improved efficiency.

---

### 3. Defensive Programming Improvements

- Implemented safe numeric parsing with exception handling  
- Prevented crashes from invalid input  
- Improved overall application stability  

**Impact:** Increased reliability and improved user experience.

---

## 🧪 CRUD Functionality

Weight Buddy supports full CRUD operations:

- Create weight entries  
- Read and display weight history  
- Update selected entries  
- Delete selected entries  

All database interactions are handled through the `DatabaseHelper` class using parameterized queries.

---

## 🔐 Security Considerations

- Parameterized queries prevent SQL injection  
- Unique username enforcement  
- No raw SQL string concatenation  
- Input validation prior to insertion  

---
