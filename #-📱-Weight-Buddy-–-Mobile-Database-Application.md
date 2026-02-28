# 📱 Weight Buddy – Mobile Database Application

## Overview

**Weight Buddy** is an Android application built using Java and SQLite that allows users to log, store, and manage personal weight entries. The application provides full CRUD functionality and displays historical weight data in a structured grid interface.

Originally developed for a mobile architecture course, the application was later enhanced as part of a capstone database improvement initiative focused on improving data integrity, stability, and performance.

---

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

## ▶ How to Run the Application

### Requirements

- Android Studio  
- Android SDK  
- Java 8 or higher  

---

### Steps

CL: git clone https://github.com/YOUR_USERNAME/WeightBuddy.git
- 1: Open the project in Android Studio
- 2: Allow Gradle to sync
- 3: Run on an emulator 

---

## Future Improvements
Implement foreign key relationship between users and weight logs

Add indexing for large dataset performance

Add date format validation

Add graphical weight trend visualization

Add unit tests for database layer

---
