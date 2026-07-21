# 🎓 Student Data Collection System

A simple console-based Python application to **add, view, update, and delete** student records using an in-memory list of dictionaries.

---

## 📌 Objective

The goal of this project is to build a menu-driven Python program that allows a user to manage basic student records (name, age, grade, birth date, subjects, and ID) without using a database — storing everything in memory using Python's core data structures (`list`, `dict`, `set`, `tuple`).

It is designed as a beginner/intermediate project to practice:
- Loops (`while`) and structured control flow (`match-case`)
- Nested menus and input handling
- CRUD operations (Create, Read, Update, Delete) on a collection of records
- Working with mixed data types (`dict` inside `list`, `set` for subjects, `tuple` for grouping)

---

## 🔁 Program Flow

```
START
  │
  ▼
Display Welcome Banner
  │
  ▼
┌────────────────────────────┐
│         MAIN MENU          │
│ 1. Add Student              │
│ 2. Display All Students     │
│ 3. Update Student Info       │
│ 4. Delete Student            │
│ 5. Display Subjects Offered  │
│ 6. Exit                      │
└──────────────┬───────────────┘
               ▼
        User enters choice
               │
   ┌───────────┼─────────────────────────────┐
   ▼           ▼            ▼           ▼     ▼
 [1] Add    [2] Display   [3] Update  [4] Delete  [others]
   │            │             │            │         │
   ▼            ▼             ▼            ▼         ▼
Collect      Loop through   Search by   Search by   Show
name, age,   students[]     student_id  student_id  "invalid
grade, ID,   list & print   → sub-menu  → remove     choice"
birth date,  each record    (name/      matching     message
subjects                    grade/      record
   │                        subject)
   ▼
Append new
dict to
students[]
   │
   └──────────────► back to MAIN MENU (loops until Exit)
                          │
                          ▼
                   Print "Thank You"
                          │
                          ▼
                        END
```

**Data model** — each student is stored as a dictionary:
```python
{
    "student_id": 112,
    "Birth_Date": "09/08/2008",
    "name": "riya",
    "age": 18,
    "grade": "A+",
    "subjects": ["hindi"]
}
```
All student dictionaries are collected inside a single list: `students = []`.

---

## ⚠️ Problem Statements / Known Issues

While reviewing the code and test output (see screenshots below), the following issues were identified:

| # | Issue | Where | Impact |
|---|-------|-------|--------|
| 1 | **Menu/Exit mismatch** — menu shows `6. exit`, but the code checks `case 0` to break the loop | Main loop `match choice` | Choosing `6` never exits; it falls into `case _: invalid choice` instead |
| 2 | **Option 5 not implemented** — "Display Subjects Offered" is listed in the menu but has no `case 5` block | Main loop | Selecting `5` triggers "invalid choice" |
| 3 | **`found` flag initialized incorrectly** in Update (`found = True` before the search even starts) | `case 3` | The "no record found" message can never actually trigger, even for invalid IDs |
| 4 | **Inconsistent dictionary key** — subject update sets `s["subject"]` instead of `s["subjects"]`, creating a stray key rather than updating the real one | `case 3 → n == 3` | Subject updates don't actually reflect in the `subjects` list; a duplicate `subject` key is created instead |
| 5 | **No input validation** — `int(input(...))` for choice/age/ID will crash the program (`ValueError`) on any non-numeric input | Throughout | Program is not crash-resistant to bad input |
| 6 | **No duplicate `student_id` check** when adding a new student | `case 1` | Two students could end up sharing the same ID, breaking update/delete lookups |
| 7 | **Inconsistent update loop break** — the `break` in the update sub-menu only exits the inner `while`, relying on the outer `for` loop naturally ending; harmless here but fragile if extended | `case 3` | Works currently, but easy to break with future changes |

*(These are worth fixing in a v2 — happy to patch the script if you'd like!)*

---

## 👤 Author

Project author details from the uploaded file were not specified in code comments — add your name here, e.g.:

> **Author:** _[Your Name]_
> **Course/Assignment:** Student Data Collection – Python Mini Project
> **Environment:** IDLE, Python 3.14.5

---

## 🖥️ Sample Output

Below is the program running in IDLE — adding two students, displaying them, and attempting an update.

### 1. Adding students & displaying records
![Output 1 - Adding and displaying students](screenshots/output_1.png)

### 2. Updating student information
![Output 2 - Updating student info](screenshots/output_2.png)

### 3. Updating grade, deleting a student, and re-displaying
![Output 3 - Delete and final display](screenshots/output_3.png)

---

## ▶️ How to Run

```bash
python "project -3 (1) (2).py"
```

Follow the on-screen menu prompts (`1`–`6`) to add, view, update, or delete student records. Note: due to the bug listed above, use `Ctrl+C` or close the shell to stop the program, since option `6` currently does not exit as intended.
