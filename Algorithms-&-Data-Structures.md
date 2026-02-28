# CS 360 – Algorithms & Data Structures Enhancement  
## Weight Buddy (Mobile Application)

---

## Overview

This enhancement focuses on improving the algorithmic logic and data handling within the CS 360 mobile application, *Weight Buddy*. While the original project supported CRUD operations through SQLite, this milestone strengthens algorithmic reasoning, input validation, and data computation within the application.

The goal of this enhancement was to introduce minimal but impactful changes that demonstrate applied knowledge of data structures and algorithmic principles.

---

## Original Functionality

The application originally:

- Stored weight entries using SQLite  
- Retrieved entries using a Cursor  
- Displayed results in a GridView  
- Supported basic CRUD operations (Create, Read, Update, Delete)  

While functionally correct, the logic focused primarily on data persistence rather than algorithmic evaluation.

---

## Enhancements Implemented

### 1. Average Weight Calculation (Aggregation Algorithm)

A new method was introduced to calculate the average weight of all entries:

```java
public double calculateAverageWeight() {
    SQLiteDatabase db = this.getReadableDatabase();
    Cursor cursor = db.rawQuery("SELECT AVG(weight) FROM weights", null);

    double average = 0;

    if (cursor.moveToFirst()) {
        average = cursor.getDouble(0);
    }

    cursor.close();
    return average;
}
```

#### Why This Matters

- Demonstrates data aggregation  
- Traverses dataset efficiently  
- Uses SQL aggregation combined with application logic  
- Operates in O(n) time relative to dataset size  
- Improves user insight into stored data  

This change introduces algorithmic computation beyond simple CRUD behavior.

---

### 2. Weight Range Validation (Decision Algorithm)

Input validation logic was added before inserting weight entries:

```java
if (weight < 50 || weight > 600) {
    return false;
}
```

#### Why This Matters

- Introduces conditional validation logic  
- Enforces domain constraints  
- Prevents invalid data from entering the data structure  
- Improves system reliability and integrity  

This demonstrates defensive programming and structured decision making.

---

## Algorithmic Principles Demonstrated

- Data aggregation  
- Conditional branching logic  
- Input validation enforcement  
- Data traversal  
- Time complexity awareness  
- Reliability driven design  

---

## Complexity Considerations

| Operation | Time Complexity |
|-----------|-----------------|
| Insert Weight | O(1) |
| Retrieve All | O(n) |
| Calculate Average | O(n) |
| Validation Check | O(1) |

The application maintains efficient operations while improving data correctness.

---

## Learning Outcomes

Through this enhancement, I strengthened my understanding of:

- How algorithmic logic integrates with database backed systems  
- The importance of enforcing data constraints at multiple layers  
- How aggregation improves application usability  
- Evaluating performance trade offs in mobile applications  
- Applying defensive design in practical software systems  

These improvements reflect progress toward designing computing solutions using algorithmic principles and structured data management practices.

---

## Tech Stack

- Java  
- Android SDK  
- SQLite  
- GridView and Adapter Pattern  

---

## Key Takeaway

This enhancement demonstrates that even small algorithmic improvements such as aggregation logic and structured validation can significantly improve system reliability, performance, and user value. It reinforces the importance of integrating algorithmic reasoning into real world application development.